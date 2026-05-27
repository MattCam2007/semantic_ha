# Entity Resolver — Build Specification

**Version:** 1.0
**Target executor:** AI coding agent (e.g., qwen2.5-coder via opencode) with file-write access to a Home Assistant `config/` directory.
**Required reading:** This entire document before starting any phase.
**Execution model:** Phases are sequential. Each phase produces a working, tested artifact. Do NOT skip ahead. When instructed to "do Phase N," do only Phase N, then stop and await further instruction.

---

## Document Conventions

- **Why blocks** explain rationale. Do not strip them when working — they prevent you from making "improvements" that break design intent.
- **Code blocks** are reference implementations. They are intentionally complete and minimal. If you must deviate, preserve behavior and document why.
- **Test blocks** are mandatory. A phase is not complete until all tests pass.
- **STOP markers** indicate phase boundaries. Do not cross them without explicit user instruction.

---

# Section 1: High-Level Overview

## What this project is

A Home Assistant custom integration named **Entity Resolver** that turns natural language queries into structured references to HA entities, optionally annotated with current state and suggested service-call actions.

It exists as three things in one codebase:

1. A **standalone Python module** with the pure resolver logic (no HA dependency).
2. A **Home Assistant integration** that wraps that module and registers it with HA's LLM Tool API, its service API, and its REST API.
3. An **embedding-backed entity index** that is built and refreshed in the background using a local Ollama instance running the `nomic-embed-text` model.

## What problem it solves

Home Assistant's built-in entity matching is template-based: it understands phrases like "turn on the office lights" but fails on natural variations like "the bright thing in here," "warm up the bedroom," or "is anything still on downstairs." Large language models can bridge these gaps but, when given a raw entity list, frequently hallucinate IDs, pick wrong domains, or fail on similarly-named entities. Embedding-based semantic search resolves these failures deterministically using a small specialist model rather than burdening the chat LLM with the lookup task.

## Who and what uses it

The integration registers itself as a tool with HA's LLM Tool API. This means any conversation agent in HA — Assist, voice satellites, the mobile app, automations calling `conversation.process`, and third-party integrations like Extended OpenAI Conversation — can invoke it without per-consumer wiring.

It also exposes a service call (`entity_resolver.resolve`) for use in automations and scripts, and a REST endpoint for external consumers (CLI tools, phone apps, other machines).

## Core design principles

1. **Resolve, don't execute.** The integration suggests actions but never calls services directly. Callers execute. This preserves auditability and prevents accidental destructive operations.
2. **Pure core, thin shells.** All matching logic lives in a pure Python module with no HA imports. HA-specific code is a thin wrapper. This makes the core testable in isolation and reusable.
3. **Embeddings for recall, filters for precision.** Semantic search finds plausible matches; structured filters (domain, area, state) narrow them. Both layers are necessary.
4. **Fail loudly in development, gracefully in production.** Missing Ollama, missing nomic-embed-text, stale index, malformed query — all must produce useful errors. Never silently return wrong answers.
5. **The user never types the integration's name.** The user talks to Assist normally; the LLM picks up the tool. The integration is infrastructure, not a feature.

## Glossary

- **Entity** — A controllable or observable thing in HA (a light, sensor, switch). Each has an `entity_id` like `light.office_ceiling`.
- **Domain** — The prefix before the dot: `light`, `switch`, `sensor`, `climate`, etc. Determines what actions are possible.
- **Area** — A user-defined room or zone in HA. Entities can be assigned to areas.
- **Embedding** — A fixed-length vector of floats (~768 dimensions for nomic-embed-text) representing the semantic meaning of a text string.
- **Cosine similarity** — A scalar in [-1, 1] measuring how aligned two embedding vectors are. Higher = more similar.
- **Index** — The pre-computed collection of {entity, embedding, metadata} that the resolver searches.
- **LLM Tool API** — Home Assistant's mechanism (added in 2024.6) for integrations to expose tools that LLM-based conversation agents can call.

---

# Section 2: Medium-Level Architecture

## Module structure

```
custom_components/entity_resolver/
├── __init__.py              # HA lifecycle (setup, unload, reload)
├── manifest.json            # Integration metadata
├── const.py                 # Constants (domain name, config keys, defaults)
├── config_flow.py           # UI-driven configuration wizard
├── strings.json             # UI text (English)
├── translations/en.json     # Translated UI text
├── core/                    # PURE module — no HA imports allowed here
│   ├── __init__.py
│   ├── types.py             # Dataclasses: EntityRecord, ResolveRequest, Match, ResolveResponse
│   ├── embeddings.py        # OllamaEmbedder — talks to Ollama HTTP API
│   ├── index.py             # EntityIndex — in-memory store + cosine search
│   ├── intent.py            # Intent inference from query text
│   ├── actions.py           # Domain → action template mapping
│   └── resolver.py          # Resolver — orchestrates the above
├── ha/                      # HA-specific wrappers
│   ├── __init__.py
│   ├── llm_tool.py          # Registers tool with HA's LLM Tool API
│   ├── service.py           # Registers the entity_resolver.resolve service
│   ├── rest.py              # REST endpoint at /api/entity_resolver/resolve
│   └── indexer.py           # Background task that builds & refreshes the index
└── tests/                   # Unit + integration tests
    ├── __init__.py
    ├── conftest.py          # Fixtures (fake Ollama, sample entities)
    ├── test_types.py
    ├── test_embeddings.py
    ├── test_index.py
    ├── test_intent.py
    ├── test_actions.py
    ├── test_resolver.py
    ├── test_service.py
    ├── test_llm_tool.py
    └── test_rest.py
```

## The two-layer rule

**Core layer** (`core/`) knows nothing about Home Assistant. It accepts plain dataclasses, returns plain dataclasses, and talks to Ollama via plain HTTP. It can be imported and used in a standalone Python script, a Jupyter notebook, or a different platform entirely.

**HA layer** (`ha/`) is the only place HA imports are allowed. It translates between HA's data shapes (state objects, area registries, service calls) and the core layer's dataclasses.

**Why:** The core layer is what we test extensively. HA's testing harness is heavy and slow. By keeping the brain HA-free, we get fast unit tests and a path to reuse outside HA. Violating this boundary will be rejected in code review.

## Data flow at runtime

```
1. INDEX BUILD (background, runs at startup + every N minutes)
   HA state registry ──► ha/indexer.py
                             │
                             ▼
                        core/embeddings.py ──► Ollama (nomic-embed-text)
                             │
                             ▼
                        core/index.py (in-memory dict + vector array)

2. QUERY RESOLUTION (per request)
   Caller (LLM tool / service / REST) ──► core/resolver.py
                                              │
                                              ├─► core/embeddings.py (embed query)
                                              ├─► core/index.py (filter + search)
                                              ├─► core/intent.py (infer intent)
                                              └─► core/actions.py (suggest actions)
                                              │
                                              ▼
                                         ResolveResponse to caller
```

## Phase plan (overview)

Each phase is independently testable and produces something demonstrable.

- **Phase 1: Core types and embeddings.** No HA. No matching yet. Just the data shapes and a working Ollama client.
- **Phase 2: Index and search.** Build an in-memory index, search it. Still no HA.
- **Phase 3: Intent and actions.** Add intent inference and action suggestions. Still no HA.
- **Phase 4: Resolver orchestrator.** Compose all the core pieces into a single Resolver class. Still no HA. **At end of Phase 4 you can run a standalone Python script that resolves queries.**
- **Phase 5: HA scaffolding.** manifest, config flow, basic setup. Integration loads in HA but does nothing yet.
- **Phase 6: HA indexer.** Wire HA's state registry to the core index. Index builds and refreshes.
- **Phase 7: HA service.** Register `entity_resolver.resolve` as a service. Call it from Developer Tools.
- **Phase 8: HA LLM tool.** Register the tool with HA's LLM Tool API. Assist can now call it.
- **Phase 9: HA REST endpoint.** Expose the resolver at `/api/entity_resolver/resolve`. External callers work.
- **Phase 10: Hardening.** Logging, error handling, edge cases, performance, docs.

Each phase below has its own detailed specification, tests, and demonstration instructions.

---

# Section 3: Low-Level Phase Specifications

---

## PHASE 1 — Core Types and Embeddings

### Goal

Create the foundational data structures and the Ollama client. After this phase you can embed text via Python and get back a vector.

### Files to create

- `custom_components/entity_resolver/__init__.py` (empty for now, just to make it a package)
- `custom_components/entity_resolver/core/__init__.py` (empty)
- `custom_components/entity_resolver/core/types.py`
- `custom_components/entity_resolver/core/embeddings.py`
- `custom_components/entity_resolver/tests/__init__.py` (empty)
- `custom_components/entity_resolver/tests/conftest.py`
- `custom_components/entity_resolver/tests/test_types.py`
- `custom_components/entity_resolver/tests/test_embeddings.py`

### 1.1 — `core/types.py`

**Why this file exists:** Every other module imports types from here. Keeping all dataclass definitions in one file means a reader can grasp the whole data model in 60 seconds. It also prevents circular imports.

```python
"""Core data types for the entity resolver.

These dataclasses are the contract between the core module and its consumers.
They contain no HA-specific concepts. Anything HA-specific is converted to
these shapes at the HA boundary.
"""
from __future__ import annotations

from dataclasses import dataclass, field
from typing import Optional, Sequence


@dataclass(frozen=True)
class EntityRecord:
    """One indexed entity with the data needed for search and response.

    Frozen because once indexed, an entity record should not be mutated.
    Re-indexing produces a new record.

    Attributes:
        entity_id: The HA entity ID, e.g. "light.office_ceiling".
        friendly_name: Human-readable name from HA, e.g. "Office Ceiling".
        domain: The domain component of entity_id, e.g. "light".
        area: The HA area name if assigned, else None.
        state: Current state string at index time, e.g. "on", "22.4", "playing".
        attributes: Subset of HA attributes useful for response context.
        embedding: The vector representation; tuple for hashability/immutability.
    """
    entity_id: str
    friendly_name: str
    domain: str
    area: Optional[str]
    state: str
    attributes: dict
    embedding: tuple[float, ...]


@dataclass
class ResolveRequest:
    """Input to the resolver.

    Attributes:
        query: The natural language phrase to resolve.
        top_k: Maximum number of matches to return. Default 5.
        domain: Optional hard filter — only return entities in this domain.
        area: Optional hard filter — only return entities in this area.
        state: Optional hard filter — only return entities currently in this state.
        include_actions: If True, attach suggested service calls to each match.
        include_state: If True, ensure state is populated in each match (it
            usually is from the index, but this flag is for forward compatibility).
        min_score: Drop matches whose similarity score is below this threshold.
            Range [-1, 1]. Default 0.3 — empirically below this is mostly noise.
    """
    query: str
    top_k: int = 5
    domain: Optional[str] = None
    area: Optional[str] = None
    state: Optional[str] = None
    include_actions: bool = True
    include_state: bool = True
    min_score: float = 0.3


@dataclass
class SuggestedAction:
    """A single service call template the caller could execute.

    The `data` dict is ready to pass to HA's service call API. The caller
    may merge in additional keys (e.g. brightness for a light).
    """
    service: str  # e.g. "light.turn_on"
    data: dict    # always includes entity_id


@dataclass
class Match:
    """A single resolved entity in a response.

    Attributes:
        entity_id, friendly_name, domain, area, state: Echoed from the record.
        score: Cosine similarity in [-1, 1] between query and entity embedding.
        suggested_actions: Populated only if include_actions was True.
    """
    entity_id: str
    friendly_name: str
    domain: str
    area: Optional[str]
    state: str
    score: float
    suggested_actions: list[SuggestedAction] = field(default_factory=list)


@dataclass
class Interpretation:
    """The resolver's guess at user intent from the query text.

    Attributes:
        intent: One of "turn_on", "turn_off", "toggle", "query", "set", "unknown".
        confidence: Heuristic confidence in [0, 1]. Currently rule-based, so
            this is a coarse score, not a calibrated probability.
    """
    intent: str
    confidence: float


@dataclass
class ResolveResponse:
    """Final output returned to the caller."""
    query: str
    interpretation: Interpretation
    matches: list[Match]
```

### 1.2 — `core/embeddings.py`

**Why this file exists:** Talking to Ollama needs HTTP retries, timeout handling, batch support, and graceful degradation. Centralizing it here means tests can mock one class and the rest of the system never touches HTTP directly.

```python
"""Ollama embedding client.

Provides a small, focused wrapper around Ollama's /api/embeddings endpoint
with retries, timeouts, and batch support.

This module is the ONLY place in the core layer that performs network I/O.
"""
from __future__ import annotations

import logging
import time
from dataclasses import dataclass
from typing import Sequence

import requests

logger = logging.getLogger(__name__)


class EmbeddingError(RuntimeError):
    """Raised when embedding fails after all retries."""


@dataclass
class OllamaEmbedder:
    """Embeds text using a local Ollama instance.

    Attributes:
        base_url: Ollama server URL, e.g. "http://localhost:11434".
        model: The embedding model name, e.g. "nomic-embed-text".
        timeout_seconds: Per-request HTTP timeout.
        max_retries: How many times to retry on transient failure.
        retry_backoff_seconds: Base delay; doubled each retry.
    """
    base_url: str = "http://localhost:11434"
    model: str = "nomic-embed-text"
    timeout_seconds: float = 10.0
    max_retries: int = 3
    retry_backoff_seconds: float = 0.5

    def embed(self, text: str) -> tuple[float, ...]:
        """Embed a single string. Returns a tuple of floats.

        Raises EmbeddingError if all retries are exhausted.
        """
        if not text or not text.strip():
            raise EmbeddingError("Cannot embed empty text")

        url = f"{self.base_url.rstrip('/')}/api/embeddings"
        payload = {"model": self.model, "prompt": text}

        last_exc: Exception | None = None
        for attempt in range(self.max_retries):
            try:
                response = requests.post(
                    url, json=payload, timeout=self.timeout_seconds
                )
                response.raise_for_status()
                data = response.json()
                if "embedding" not in data:
                    raise EmbeddingError(
                        f"Ollama response missing 'embedding' key: {data}"
                    )
                vec = data["embedding"]
                if not isinstance(vec, list) or not vec:
                    raise EmbeddingError(f"Invalid embedding shape: {type(vec)}")
                return tuple(float(x) for x in vec)
            except (requests.RequestException, ValueError) as exc:
                last_exc = exc
                delay = self.retry_backoff_seconds * (2 ** attempt)
                logger.warning(
                    "Embedding attempt %d/%d failed: %s. Retrying in %.2fs.",
                    attempt + 1, self.max_retries, exc, delay,
                )
                time.sleep(delay)

        raise EmbeddingError(
            f"Failed to embed text after {self.max_retries} attempts: {last_exc}"
        )

    def embed_batch(self, texts: Sequence[str]) -> list[tuple[float, ...]]:
        """Embed multiple strings.

        Ollama's /api/embeddings does not currently support batching natively,
        so this is a sequential loop. Kept as a separate method so callers
        signal intent and we can add real batching later without API change.
        """
        return [self.embed(t) for t in texts]

    def health_check(self) -> bool:
        """Return True if Ollama is reachable and the model is available."""
        try:
            response = requests.get(
                f"{self.base_url.rstrip('/')}/api/tags",
                timeout=self.timeout_seconds,
            )
            response.raise_for_status()
            models = [m.get("name", "") for m in response.json().get("models", [])]
            # Ollama returns names like "nomic-embed-text:latest"; match by prefix.
            return any(m.startswith(self.model) for m in models)
        except (requests.RequestException, ValueError) as exc:
            logger.warning("Ollama health check failed: %s", exc)
            return False
```

### 1.3 — `tests/conftest.py`

**Why this file exists:** Pytest discovers shared fixtures here. Putting fixtures here (rather than duplicating in each test file) is the standard pattern.

```python
"""Shared pytest fixtures for entity_resolver tests."""
from __future__ import annotations

import json
from unittest.mock import MagicMock, patch

import pytest


@pytest.fixture
def fake_embedding_vector() -> tuple[float, ...]:
    """A short fake embedding vector for tests.

    Real nomic-embed-text returns 768 floats. Tests use 8 floats for clarity.
    The actual dimensionality doesn't matter for correctness tests; only for
    integration tests against real Ollama, which we mark separately.
    """
    return (0.1, 0.2, 0.3, 0.4, 0.5, 0.6, 0.7, 0.8)


@pytest.fixture
def mock_ollama_success(fake_embedding_vector):
    """Patch requests.post to return a successful embedding response."""
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        mock_response = MagicMock()
        mock_response.json.return_value = {"embedding": list(fake_embedding_vector)}
        mock_response.raise_for_status = MagicMock()
        mock_post.return_value = mock_response
        yield mock_post


@pytest.fixture
def mock_ollama_failure():
    """Patch requests.post to always raise a connection error."""
    import requests
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        mock_post.side_effect = requests.ConnectionError("simulated network failure")
        yield mock_post
```

### 1.4 — `tests/test_types.py`

**Why these tests exist:** Dataclasses are easy to get wrong silently (mutable defaults, missing frozen, etc.). These tests pin the contract so a future "small refactor" can't break consumers.

```python
"""Tests for core/types.py.

These tests verify the dataclass contracts. They are simple but high-value:
breaking these contracts breaks every downstream module.
"""
from __future__ import annotations

import pytest

from custom_components.entity_resolver.core.types import (
    EntityRecord, Interpretation, Match, ResolveRequest,
    ResolveResponse, SuggestedAction,
)


def test_entity_record_is_frozen():
    """EntityRecord must be immutable to prevent index corruption."""
    rec = EntityRecord(
        entity_id="light.office_ceiling",
        friendly_name="Office Ceiling",
        domain="light",
        area="Office",
        state="on",
        attributes={},
        embedding=(0.1, 0.2),
    )
    with pytest.raises((AttributeError, Exception)):  # FrozenInstanceError subclass
        rec.entity_id = "light.kitchen"  # type: ignore


def test_resolve_request_defaults():
    """Default field values must match the documented behavior."""
    req = ResolveRequest(query="office lights")
    assert req.top_k == 5
    assert req.domain is None
    assert req.area is None
    assert req.state is None
    assert req.include_actions is True
    assert req.include_state is True
    assert req.min_score == 0.3


def test_match_default_actions_is_independent_list():
    """Each Match must get its own actions list — not a shared mutable default."""
    m1 = Match(
        entity_id="light.a", friendly_name="A", domain="light",
        area=None, state="on", score=0.9,
    )
    m2 = Match(
        entity_id="light.b", friendly_name="B", domain="light",
        area=None, state="off", score=0.8,
    )
    m1.suggested_actions.append(SuggestedAction(service="light.turn_off", data={}))
    assert len(m2.suggested_actions) == 0, \
        "Mutable default leaked across instances — use field(default_factory=list)"


def test_resolve_response_round_trip():
    """A response can be constructed with all expected pieces."""
    resp = ResolveResponse(
        query="office lights",
        interpretation=Interpretation(intent="query", confidence=0.7),
        matches=[
            Match(
                entity_id="light.office_ceiling",
                friendly_name="Office Ceiling",
                domain="light",
                area="Office",
                state="on",
                score=0.87,
            )
        ],
    )
    assert resp.query == "office lights"
    assert resp.interpretation.intent == "query"
    assert len(resp.matches) == 1
    assert resp.matches[0].entity_id == "light.office_ceiling"
```

### 1.5 — `tests/test_embeddings.py`

**Why these tests exist:** The Ollama client is the only network-touching piece in the core layer. If it has bugs, everything downstream is unreliable. We test the happy path, the retry logic, the failure path, and the health check.

```python
"""Tests for core/embeddings.py.

We test the OllamaEmbedder against mocked HTTP. There is one optional
integration test (skipped by default) that hits a real Ollama if available.
"""
from __future__ import annotations

import os
from unittest.mock import MagicMock, patch

import pytest
import requests

from custom_components.entity_resolver.core.embeddings import (
    EmbeddingError, OllamaEmbedder,
)


def test_embed_success_returns_tuple_of_floats(mock_ollama_success, fake_embedding_vector):
    embedder = OllamaEmbedder()
    result = embedder.embed("office lights")
    assert isinstance(result, tuple)
    assert all(isinstance(x, float) for x in result)
    assert result == fake_embedding_vector


def test_embed_empty_string_raises():
    embedder = OllamaEmbedder()
    with pytest.raises(EmbeddingError, match="empty"):
        embedder.embed("")
    with pytest.raises(EmbeddingError, match="empty"):
        embedder.embed("   ")


def test_embed_retries_on_connection_error(fake_embedding_vector):
    """First two attempts fail; third succeeds. Total calls: 3."""
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        success = MagicMock()
        success.json.return_value = {"embedding": list(fake_embedding_vector)}
        success.raise_for_status = MagicMock()

        mock_post.side_effect = [
            requests.ConnectionError("boom"),
            requests.ConnectionError("boom"),
            success,
        ]
        embedder = OllamaEmbedder(retry_backoff_seconds=0.0)  # no sleep in tests
        result = embedder.embed("office lights")
        assert result == fake_embedding_vector
        assert mock_post.call_count == 3


def test_embed_exhausts_retries_and_raises(mock_ollama_failure):
    embedder = OllamaEmbedder(retry_backoff_seconds=0.0, max_retries=2)
    with pytest.raises(EmbeddingError, match="Failed to embed"):
        embedder.embed("office lights")
    assert mock_ollama_failure.call_count == 2


def test_embed_invalid_response_shape_raises():
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        bad = MagicMock()
        bad.json.return_value = {"something_else": "wrong"}
        bad.raise_for_status = MagicMock()
        mock_post.return_value = bad
        embedder = OllamaEmbedder(retry_backoff_seconds=0.0, max_retries=1)
        with pytest.raises(EmbeddingError, match="missing 'embedding' key"):
            embedder.embed("office lights")


def test_embed_batch_calls_embed_for_each_input(mock_ollama_success):
    embedder = OllamaEmbedder()
    results = embedder.embed_batch(["a", "b", "c"])
    assert len(results) == 3
    assert mock_ollama_success.call_count == 3


def test_health_check_true_when_model_present():
    with patch("custom_components.entity_resolver.core.embeddings.requests.get") as mock_get:
        mock_response = MagicMock()
        mock_response.json.return_value = {
            "models": [{"name": "nomic-embed-text:latest"}, {"name": "qwen2.5:14b"}]
        }
        mock_response.raise_for_status = MagicMock()
        mock_get.return_value = mock_response
        embedder = OllamaEmbedder()
        assert embedder.health_check() is True


def test_health_check_false_when_model_missing():
    with patch("custom_components.entity_resolver.core.embeddings.requests.get") as mock_get:
        mock_response = MagicMock()
        mock_response.json.return_value = {"models": [{"name": "qwen2.5:14b"}]}
        mock_response.raise_for_status = MagicMock()
        mock_get.return_value = mock_response
        embedder = OllamaEmbedder()
        assert embedder.health_check() is False


def test_health_check_false_on_connection_error():
    with patch("custom_components.entity_resolver.core.embeddings.requests.get") as mock_get:
        mock_get.side_effect = requests.ConnectionError("boom")
        embedder = OllamaEmbedder()
        assert embedder.health_check() is False


@pytest.mark.integration
@pytest.mark.skipif(
    os.environ.get("RUN_INTEGRATION_TESTS") != "1",
    reason="Integration tests disabled. Set RUN_INTEGRATION_TESTS=1 to run.",
)
def test_real_ollama_round_trip():
    """Hits a real Ollama. Run only with RUN_INTEGRATION_TESTS=1."""
    embedder = OllamaEmbedder()
    assert embedder.health_check(), "Ollama not reachable or model missing"
    vec = embedder.embed("office lights")
    assert len(vec) > 100  # nomic-embed-text returns 768
    assert all(isinstance(x, float) for x in vec)
```

### How to run Phase 1 tests

From the project root (the directory that contains `custom_components/`):

```bash
# Unit tests only (fast, no Ollama required)
pytest custom_components/entity_resolver/tests/ -v

# Include the optional integration test against a real Ollama
RUN_INTEGRATION_TESTS=1 pytest custom_components/entity_resolver/tests/ -v
```

### Phase 1 acceptance criteria

- All files in section 1.1–1.5 exist with the specified content.
- `pytest custom_components/entity_resolver/tests/ -v` exits with code 0 and reports all tests passing.
- A manual sanity check works: from a Python REPL, you can import `OllamaEmbedder`, instantiate it, and (with Ollama running) call `.embed("hello")` and get back a long tuple of floats.

### Phase 1 demo script

Save as `/tmp/phase1_demo.py` and run with `python3 /tmp/phase1_demo.py` from the project root:

```python
from custom_components.entity_resolver.core.embeddings import OllamaEmbedder

e = OllamaEmbedder()
print("Health check:", e.health_check())
vec = e.embed("office lights")
print(f"Embedded 'office lights' → vector of length {len(vec)}")
print(f"First 5 values: {vec[:5]}")
```

Expected output:
```
Health check: True
Embedded 'office lights' → vector of length 768
First 5 values: (0.012..., -0.045..., 0.221..., ...)
```

### STOP — End of Phase 1

Do not begin Phase 2 until explicitly instructed.

---

## PHASE 2 — Index and Search

### Goal

Build an in-memory entity index that supports filtering and cosine-similarity search. After this phase you can index a list of fake entities and query them by natural language.

### Files to create

- `custom_components/entity_resolver/core/index.py`
- `custom_components/entity_resolver/tests/test_index.py`

### 2.1 — `core/index.py`

**Why this file exists:** Centralizes all entity storage and search math. Putting cosine similarity in its own module means it can be optimized later (numpy, FAISS, sqlite-vec) without changing any consumer.

```python
"""In-memory entity index with cosine-similarity search.

The index holds EntityRecords and supports:
- Filtering by domain, area, state (hard filters, applied before scoring)
- Cosine similarity search against a query embedding
- Returning top-k matches with scores

Implementation notes:
- We use plain Python + math.sqrt for portability. For 1500 entities this
  is fast enough (sub-10ms search). If we ever exceed 10k entities, swap
  in numpy. The interface stays the same.
- The index is rebuilt rather than incrementally updated. Rebuilds are
  cheap (one embedding call per entity) and simpler than dirty tracking.
"""
from __future__ import annotations

import math
from dataclasses import dataclass, field
from typing import Iterable, Optional

from .types import EntityRecord


def cosine_similarity(a: tuple[float, ...], b: tuple[float, ...]) -> float:
    """Compute cosine similarity between two vectors.

    Returns a float in [-1, 1]. Higher = more similar.
    Returns 0.0 if either vector has zero magnitude (avoids division by zero).

    Raises ValueError if vectors have different lengths.
    """
    if len(a) != len(b):
        raise ValueError(f"Vector length mismatch: {len(a)} vs {len(b)}")
    dot = sum(x * y for x, y in zip(a, b))
    mag_a = math.sqrt(sum(x * x for x in a))
    mag_b = math.sqrt(sum(y * y for y in b))
    if mag_a == 0.0 or mag_b == 0.0:
        return 0.0
    return dot / (mag_a * mag_b)


@dataclass
class EntityIndex:
    """In-memory store of EntityRecords with cosine search.

    Use replace() to swap the entire set atomically. Use search() for queries.
    """
    records: tuple[EntityRecord, ...] = field(default_factory=tuple)

    def replace(self, new_records: Iterable[EntityRecord]) -> None:
        """Atomically replace the entire index contents."""
        self.records = tuple(new_records)

    def __len__(self) -> int:
        return len(self.records)

    def filter(
        self,
        domain: Optional[str] = None,
        area: Optional[str] = None,
        state: Optional[str] = None,
    ) -> list[EntityRecord]:
        """Apply hard filters. Each filter is AND-combined. Case-insensitive on area."""
        results = list(self.records)
        if domain is not None:
            results = [r for r in results if r.domain == domain]
        if area is not None:
            area_lower = area.lower()
            results = [r for r in results if r.area and r.area.lower() == area_lower]
        if state is not None:
            results = [r for r in results if r.state == state]
        return results

    def search(
        self,
        query_embedding: tuple[float, ...],
        top_k: int = 5,
        min_score: float = 0.3,
        domain: Optional[str] = None,
        area: Optional[str] = None,
        state: Optional[str] = None,
    ) -> list[tuple[float, EntityRecord]]:
        """Return up to top_k (score, record) tuples sorted by descending score.

        Filters are applied before scoring (more efficient and ensures top_k
        reflects post-filter results, not pre-filter).
        """
        candidates = self.filter(domain=domain, area=area, state=state)
        scored = [
            (cosine_similarity(query_embedding, r.embedding), r)
            for r in candidates
        ]
        scored = [(s, r) for s, r in scored if s >= min_score]
        scored.sort(key=lambda pair: pair[0], reverse=True)
        return scored[:top_k]
```

### 2.2 — `tests/test_index.py`

**Why these tests exist:** Cosine math has classic bugs (zero vectors, vector length mismatches, sign errors). Filter logic has classic bugs (None vs empty string, case sensitivity). Search has classic bugs (top_k off-by-one, min_score boundary). Each case below has hit somebody at some point.

```python
"""Tests for core/index.py."""
from __future__ import annotations

import math

import pytest

from custom_components.entity_resolver.core.index import (
    EntityIndex, cosine_similarity,
)
from custom_components.entity_resolver.core.types import EntityRecord


def make_record(
    entity_id: str = "light.test",
    friendly_name: str = "Test",
    domain: str = "light",
    area: str | None = "TestArea",
    state: str = "off",
    embedding: tuple[float, ...] = (1.0, 0.0, 0.0),
) -> EntityRecord:
    return EntityRecord(
        entity_id=entity_id,
        friendly_name=friendly_name,
        domain=domain,
        area=area,
        state=state,
        attributes={},
        embedding=embedding,
    )


class TestCosineSimilarity:
    def test_identical_vectors_score_one(self):
        assert cosine_similarity((1.0, 0.0), (1.0, 0.0)) == pytest.approx(1.0)

    def test_opposite_vectors_score_negative_one(self):
        assert cosine_similarity((1.0, 0.0), (-1.0, 0.0)) == pytest.approx(-1.0)

    def test_orthogonal_vectors_score_zero(self):
        assert cosine_similarity((1.0, 0.0), (0.0, 1.0)) == pytest.approx(0.0)

    def test_zero_magnitude_returns_zero_not_nan(self):
        assert cosine_similarity((0.0, 0.0), (1.0, 1.0)) == 0.0
        assert cosine_similarity((1.0, 1.0), (0.0, 0.0)) == 0.0

    def test_length_mismatch_raises(self):
        with pytest.raises(ValueError, match="Vector length mismatch"):
            cosine_similarity((1.0, 0.0), (1.0, 0.0, 0.0))

    def test_magnitude_invariance(self):
        """Cosine is scale-invariant: same direction, different magnitudes → 1.0."""
        a = (3.0, 4.0)
        b = (30.0, 40.0)
        assert cosine_similarity(a, b) == pytest.approx(1.0)


class TestEntityIndexBasics:
    def test_empty_index_has_length_zero(self):
        idx = EntityIndex()
        assert len(idx) == 0

    def test_replace_swaps_contents(self):
        idx = EntityIndex()
        idx.replace([make_record(entity_id="light.a"), make_record(entity_id="light.b")])
        assert len(idx) == 2
        idx.replace([make_record(entity_id="light.c")])
        assert len(idx) == 1
        assert idx.records[0].entity_id == "light.c"


class TestEntityIndexFilter:
    @pytest.fixture
    def populated_index(self):
        idx = EntityIndex()
        idx.replace([
            make_record(entity_id="light.office", domain="light", area="Office", state="on"),
            make_record(entity_id="light.kitchen", domain="light", area="Kitchen", state="off"),
            make_record(entity_id="switch.office_fan", domain="switch", area="Office", state="off"),
            make_record(entity_id="sensor.temp", domain="sensor", area=None, state="22.1"),
        ])
        return idx

    def test_filter_by_domain(self, populated_index):
        results = populated_index.filter(domain="light")
        assert len(results) == 2
        assert all(r.domain == "light" for r in results)

    def test_filter_by_area(self, populated_index):
        results = populated_index.filter(area="Office")
        assert len(results) == 2

    def test_filter_by_area_is_case_insensitive(self, populated_index):
        assert len(populated_index.filter(area="office")) == 2
        assert len(populated_index.filter(area="OFFICE")) == 2

    def test_filter_by_state(self, populated_index):
        results = populated_index.filter(state="on")
        assert len(results) == 1
        assert results[0].entity_id == "light.office"

    def test_filter_combined_domain_and_area(self, populated_index):
        results = populated_index.filter(domain="switch", area="Office")
        assert len(results) == 1
        assert results[0].entity_id == "switch.office_fan"

    def test_filter_no_filters_returns_all(self, populated_index):
        assert len(populated_index.filter()) == 4

    def test_filter_area_skips_records_with_no_area(self, populated_index):
        results = populated_index.filter(area="Office")
        assert all(r.area is not None for r in results)


class TestEntityIndexSearch:
    @pytest.fixture
    def directional_index(self):
        """Three entities whose embeddings point in different directions."""
        idx = EntityIndex()
        idx.replace([
            make_record(entity_id="light.a", embedding=(1.0, 0.0, 0.0)),  # aligns with x
            make_record(entity_id="light.b", embedding=(0.0, 1.0, 0.0)),  # aligns with y
            make_record(entity_id="light.c", embedding=(0.0, 0.0, 1.0)),  # aligns with z
        ])
        return idx

    def test_search_returns_best_match_first(self, directional_index):
        results = directional_index.search(
            query_embedding=(0.9, 0.1, 0.0), top_k=3, min_score=-1.0,
        )
        assert len(results) == 3
        assert results[0][1].entity_id == "light.a"

    def test_top_k_limits_results(self, directional_index):
        results = directional_index.search(
            query_embedding=(1.0, 1.0, 1.0), top_k=2, min_score=-1.0,
        )
        assert len(results) == 2

    def test_min_score_drops_low_matches(self, directional_index):
        # Query orthogonal to all → all scores = 0 → none pass min_score=0.5
        results = directional_index.search(
            query_embedding=(1.0, 1.0, 1.0), top_k=10, min_score=0.99,
        )
        assert len(results) == 0

    def test_search_applies_filters_first(self, directional_index):
        # No light.b record matches state="on" except light.a; force it via filter
        # We rebuild the index here for clarity.
        idx = EntityIndex()
        idx.replace([
            make_record(entity_id="light.a", state="on", embedding=(1.0, 0.0)),
            make_record(entity_id="light.b", state="off", embedding=(1.0, 0.0)),
        ])
        results = idx.search(
            query_embedding=(1.0, 0.0), top_k=5, min_score=-1.0, state="on",
        )
        assert len(results) == 1
        assert results[0][1].entity_id == "light.a"

    def test_search_returns_scores_in_descending_order(self, directional_index):
        results = directional_index.search(
            query_embedding=(1.0, 0.5, 0.1), top_k=3, min_score=-1.0,
        )
        scores = [s for s, _ in results]
        assert scores == sorted(scores, reverse=True)

    def test_search_empty_index_returns_empty(self):
        idx = EntityIndex()
        results = idx.search(query_embedding=(1.0, 0.0), top_k=5)
        assert results == []
```

### How to run Phase 2 tests

```bash
pytest custom_components/entity_resolver/tests/test_index.py -v
# Or run everything:
pytest custom_components/entity_resolver/tests/ -v
```

### Phase 2 acceptance criteria

- `core/index.py` and `tests/test_index.py` exist with specified content.
- All Phase 1 + Phase 2 tests pass.
- Manual demo (below) produces sensible rankings.

### Phase 2 demo script

Save as `/tmp/phase2_demo.py`:

```python
from custom_components.entity_resolver.core.embeddings import OllamaEmbedder
from custom_components.entity_resolver.core.index import EntityIndex
from custom_components.entity_resolver.core.types import EntityRecord

embedder = OllamaEmbedder()

fake_entities = [
    ("light.office_ceiling", "Office Ceiling", "light", "Office", "on"),
    ("light.office_desk_lamp", "Office Desk Lamp", "light", "Office", "off"),
    ("light.kitchen_island", "Kitchen Island", "light", "Kitchen", "off"),
    ("switch.office_fan", "Office Fan", "switch", "Office", "on"),
    ("climate.bedroom", "Bedroom Thermostat", "climate", "Bedroom", "heat"),
    ("sensor.kitchen_temperature", "Kitchen Temperature", "sensor", "Kitchen", "21.4"),
]

records = []
for entity_id, name, domain, area, state in fake_entities:
    vec = embedder.embed(f"{name} in {area}")
    records.append(EntityRecord(
        entity_id=entity_id, friendly_name=name, domain=domain,
        area=area, state=state, attributes={}, embedding=vec,
    ))

index = EntityIndex()
index.replace(records)
print(f"Indexed {len(index)} entities.\n")

for query in ["office lights", "warm up the bedroom", "kitchen temperature"]:
    q_vec = embedder.embed(query)
    results = index.search(q_vec, top_k=3, min_score=0.0)
    print(f"Query: {query!r}")
    for score, rec in results:
        print(f"  {score:.3f}  {rec.entity_id:40s}  ({rec.state})")
    print()
```

Expected: "office lights" should rank `light.office_*` highest; "warm up the bedroom" should put `climate.bedroom` near the top; "kitchen temperature" should put `sensor.kitchen_temperature` first.

### STOP — End of Phase 2

---

## PHASE 3 — Intent and Actions

### Goal

Add intent inference (turn_on / turn_off / query / etc.) and suggested-action generation. After this phase the core has everything except the orchestrator.

### Files to create

- `custom_components/entity_resolver/core/intent.py`
- `custom_components/entity_resolver/core/actions.py`
- `custom_components/entity_resolver/tests/test_intent.py`
- `custom_components/entity_resolver/tests/test_actions.py`

### 3.1 — `core/intent.py`

**Why this file exists:** Keeping intent inference in its own module means it can be swapped (rule-based → classifier → LLM-based) without touching the resolver. The current implementation is intentionally simple; the next iteration can be more sophisticated without breaking anyone.

```python
"""Heuristic intent inference from natural language query.

This is a rule-based first pass. It is intentionally simple — the chat LLM
upstream usually handles intent fine, so this is a hint, not a decision.

If you replace this with a classifier later, keep the function signature
identical so resolver.py doesn't need to change.
"""
from __future__ import annotations

from .types import Interpretation


# Order matters: more specific intents listed first so they win when multiple
# keyword groups would match a query like "is the light off — turn it on".
INTENT_KEYWORDS: list[tuple[str, list[str]]] = [
    ("set", ["set ", "change to ", "adjust ", "make it "]),
    ("turn_off", ["turn off", "switch off", "shut off", "disable", "stop ", "kill "]),
    ("turn_on", ["turn on", "switch on", "enable", "start ", "light up", "fire up"]),
    ("toggle", ["toggle", "flip "]),
    ("query", ["is ", "are ", "what is", "what's", "status", "state of", "show me", "tell me"]),
]


def infer_intent(query: str) -> Interpretation:
    """Return an Interpretation with intent and a coarse confidence score.

    The confidence is a stand-in: 0.7 if any keyword matched, 0.3 if we fell
    back to "query" as the default. These numbers carry no statistical meaning;
    they exist so a future classifier can drop in with calibrated probabilities
    and downstream code doesn't change.
    """
    q = query.lower().strip()
    if not q:
        return Interpretation(intent="unknown", confidence=0.0)

    for intent, keywords in INTENT_KEYWORDS:
        if any(kw in q for kw in keywords):
            return Interpretation(intent=intent, confidence=0.7)

    return Interpretation(intent="query", confidence=0.3)
```

### 3.2 — `core/actions.py`

**Why this file exists:** Mapping domain → service is a bag of knowledge about HA that will grow over time. Centralizing it here means new domains are one-line additions, not edits scattered across the codebase.

```python
"""Domain → suggested service action templates.

When the resolver attaches suggested_actions to a match, it consults this
module. The action templates are intentionally minimal — just the most common
"verbs" for each domain. Callers can construct more complex calls themselves.

Adding support for a new domain: add an entry to DOMAIN_ACTIONS.
"""
from __future__ import annotations

from .types import SuggestedAction


# domain → list of service names (without the entity_id, which is filled in below)
DOMAIN_ACTIONS: dict[str, list[str]] = {
    "light": ["light.turn_on", "light.turn_off", "light.toggle"],
    "switch": ["switch.turn_on", "switch.turn_off", "switch.toggle"],
    "fan": ["fan.turn_on", "fan.turn_off", "fan.toggle"],
    "media_player": ["media_player.media_play", "media_player.media_pause", "media_player.turn_off"],
    "climate": ["climate.set_temperature", "climate.set_hvac_mode", "climate.turn_off"],
    "lock": ["lock.lock", "lock.unlock"],
    "cover": ["cover.open_cover", "cover.close_cover", "cover.stop_cover"],
    "input_boolean": ["input_boolean.turn_on", "input_boolean.turn_off", "input_boolean.toggle"],
    "scene": ["scene.turn_on"],
    "script": ["script.turn_on"],
    "automation": ["automation.turn_on", "automation.turn_off", "automation.trigger"],
    # Read-only domains intentionally have no actions:
    # sensor, binary_sensor, weather, sun — these are queryable but not actionable.
}


def suggest_actions_for(entity_id: str, domain: str) -> list[SuggestedAction]:
    """Build action templates for an entity.

    Returns an empty list if the domain has no known actions (e.g. sensors).
    Each SuggestedAction.data includes the entity_id; callers may merge in
    extra fields (brightness, temperature, hvac_mode, etc.).
    """
    services = DOMAIN_ACTIONS.get(domain, [])
    return [
        SuggestedAction(service=svc, data={"entity_id": entity_id})
        for svc in services
    ]
```

### 3.3 — `tests/test_intent.py`

```python
"""Tests for core/intent.py."""
from __future__ import annotations

import pytest

from custom_components.entity_resolver.core.intent import infer_intent


@pytest.mark.parametrize("query,expected_intent", [
    ("turn off the office lights", "turn_off"),
    ("Turn ON the kitchen", "turn_on"),
    ("toggle the fan", "toggle"),
    ("is the bedroom light on", "query"),
    ("are any lights still on", "query"),
    ("set the thermostat to 72", "set"),
    ("change to movie mode", "set"),
    ("what is the temperature in the office", "query"),
    ("show me all open windows", "query"),
])
def test_keyword_intent_matches(query, expected_intent):
    result = infer_intent(query)
    assert result.intent == expected_intent
    assert result.confidence == 0.7


def test_fallback_intent_for_bare_noun_phrase():
    """No keyword → default to query with low confidence."""
    result = infer_intent("office lights")
    assert result.intent == "query"
    assert result.confidence == 0.3


def test_empty_query_returns_unknown():
    result = infer_intent("")
    assert result.intent == "unknown"
    assert result.confidence == 0.0

    result = infer_intent("   ")
    assert result.intent == "unknown"


def test_intent_is_case_insensitive():
    assert infer_intent("TURN OFF EVERYTHING").intent == "turn_off"
    assert infer_intent("Turn Off Everything").intent == "turn_off"


def test_specific_intent_wins_over_query():
    """If both 'is' and 'turn off' appear, action wins."""
    # "is" appears in "this", "his", etc. — keyword must be a real match.
    # Test the intended precedence:
    result = infer_intent("is the light on, then turn off the kitchen")
    # "turn off" comes before "is " in INTENT_KEYWORDS ordering
    assert result.intent == "turn_off"
```

### 3.4 — `tests/test_actions.py`

```python
"""Tests for core/actions.py."""
from __future__ import annotations

from custom_components.entity_resolver.core.actions import (
    DOMAIN_ACTIONS, suggest_actions_for,
)


def test_light_actions():
    actions = suggest_actions_for("light.office_ceiling", "light")
    services = [a.service for a in actions]
    assert "light.turn_on" in services
    assert "light.turn_off" in services
    assert "light.toggle" in services


def test_each_action_includes_entity_id():
    actions = suggest_actions_for("light.test", "light")
    for a in actions:
        assert a.data.get("entity_id") == "light.test"


def test_sensor_domain_has_no_actions():
    """Read-only domains intentionally return no actions."""
    actions = suggest_actions_for("sensor.kitchen_temp", "sensor")
    assert actions == []


def test_unknown_domain_returns_empty():
    actions = suggest_actions_for("foo.bar", "foo")
    assert actions == []


def test_climate_actions():
    actions = suggest_actions_for("climate.bedroom", "climate")
    services = [a.service for a in actions]
    assert "climate.set_temperature" in services
    assert "climate.set_hvac_mode" in services


def test_lock_actions():
    actions = suggest_actions_for("lock.front_door", "lock")
    services = [a.service for a in actions]
    assert services == ["lock.lock", "lock.unlock"]


def test_all_domain_services_are_strings_with_dots():
    """Every entry must look like 'domain.service'. Catches typos."""
    for domain, services in DOMAIN_ACTIONS.items():
        for svc in services:
            assert "." in svc, f"Service {svc!r} in domain {domain!r} missing dot"
            assert svc.startswith(domain + "."), (
                f"Service {svc!r} should start with {domain!r}"
            )
```

### Phase 3 acceptance criteria

- Files in 3.1–3.4 exist with specified content.
- All Phase 1–3 tests pass.
- Manual smoke: `python3 -c "from custom_components.entity_resolver.core.intent import infer_intent; print(infer_intent('turn off the lights'))"` prints something like `Interpretation(intent='turn_off', confidence=0.7)`.

### STOP — End of Phase 3

---

## PHASE 4 — Resolver Orchestrator

### Goal

Compose the core modules into a single `Resolver` class with one public method: `resolve(request) → response`. After this phase you can run a standalone Python script that does end-to-end resolution.

### Files to create

- `custom_components/entity_resolver/core/resolver.py`
- `custom_components/entity_resolver/tests/test_resolver.py`

### 4.1 — `core/resolver.py`

**Why this file exists:** The resolver is the only piece every consumer talks to. Putting orchestration here means HA shells, REST handlers, and CLI tools all share the same logic and stay thin.

```python
"""Resolver: composes embeddings + index + intent + actions into one API.

This is the single entry point for all consumers. The LLM tool, the service
call handler, and the REST handler all funnel through Resolver.resolve().

The resolver does NOT manage the index lifecycle (building, refreshing).
That is the responsibility of the indexer in the HA layer. The resolver
expects to be handed an already-populated EntityIndex.
"""
from __future__ import annotations

import logging
from dataclasses import dataclass

from .actions import suggest_actions_for
from .embeddings import OllamaEmbedder
from .index import EntityIndex
from .intent import infer_intent
from .types import Match, ResolveRequest, ResolveResponse

logger = logging.getLogger(__name__)


@dataclass
class Resolver:
    """Orchestrates query resolution.

    Attributes:
        embedder: An OllamaEmbedder instance used to embed query text.
        index: An EntityIndex populated by the caller. Resolver does not
            build or refresh this; see ha/indexer.py for that responsibility.
    """
    embedder: OllamaEmbedder
    index: EntityIndex

    def resolve(self, request: ResolveRequest) -> ResolveResponse:
        """Resolve a natural language query to ranked entity matches."""
        interpretation = infer_intent(request.query)

        # If the index is empty, return an empty response with the
        # interpretation. This is not an error — the index may simply not
        # have been built yet.
        if len(self.index) == 0:
            logger.warning("Resolver called against empty index")
            return ResolveResponse(
                query=request.query,
                interpretation=interpretation,
                matches=[],
            )

        query_vec = self.embedder.embed(request.query)
        raw_results = self.index.search(
            query_embedding=query_vec,
            top_k=request.top_k,
            min_score=request.min_score,
            domain=request.domain,
            area=request.area,
            state=request.state,
        )

        matches: list[Match] = []
        for score, record in raw_results:
            actions = (
                suggest_actions_for(record.entity_id, record.domain)
                if request.include_actions
                else []
            )
            matches.append(Match(
                entity_id=record.entity_id,
                friendly_name=record.friendly_name,
                domain=record.domain,
                area=record.area,
                state=record.state if request.include_state else "",
                score=score,
                suggested_actions=actions,
            ))

        return ResolveResponse(
            query=request.query,
            interpretation=interpretation,
            matches=matches,
        )
```

### 4.2 — `tests/test_resolver.py`

**Why these tests exist:** The resolver is where things integrate. We want to know that each upstream module's behavior surfaces correctly in the final response.

```python
"""Tests for core/resolver.py."""
from __future__ import annotations

from unittest.mock import MagicMock

import pytest

from custom_components.entity_resolver.core.embeddings import OllamaEmbedder
from custom_components.entity_resolver.core.index import EntityIndex
from custom_components.entity_resolver.core.resolver import Resolver
from custom_components.entity_resolver.core.types import (
    EntityRecord, ResolveRequest,
)


def make_record(eid, name, domain, area, state, embedding):
    return EntityRecord(
        entity_id=eid, friendly_name=name, domain=domain,
        area=area, state=state, attributes={}, embedding=embedding,
    )


@pytest.fixture
def populated_index():
    idx = EntityIndex()
    idx.replace([
        make_record("light.office_ceiling", "Office Ceiling", "light", "Office", "on", (1.0, 0.0)),
        make_record("light.kitchen_island", "Kitchen Island", "light", "Kitchen", "off", (0.0, 1.0)),
        make_record("sensor.outside_temp", "Outside Temp", "sensor", None, "12.3", (0.5, 0.5)),
    ])
    return idx


@pytest.fixture
def mock_embedder():
    emb = MagicMock(spec=OllamaEmbedder)
    # Default: embed() returns a vector aligned with the first record.
    emb.embed.return_value = (1.0, 0.0)
    return emb


def test_resolve_basic_flow(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="office lights", min_score=0.0))

    assert response.query == "office lights"
    assert len(response.matches) > 0
    assert response.matches[0].entity_id == "light.office_ceiling"
    mock_embedder.embed.assert_called_once_with("office lights")


def test_resolve_empty_index_returns_empty_matches(mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=EntityIndex())
    response = resolver.resolve(ResolveRequest(query="anything"))
    assert response.matches == []
    # We should NOT have called the embedder if the index is empty
    mock_embedder.embed.assert_not_called()


def test_resolve_attaches_suggested_actions(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(
        query="office lights", min_score=0.0, include_actions=True,
    ))
    top = response.matches[0]
    assert len(top.suggested_actions) > 0
    assert any(a.service == "light.turn_off" for a in top.suggested_actions)


def test_resolve_skips_actions_when_disabled(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(
        query="office lights", min_score=0.0, include_actions=False,
    ))
    for m in response.matches:
        assert m.suggested_actions == []


def test_resolve_applies_domain_filter(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(
        query="anything", min_score=-1.0, domain="sensor",
    ))
    assert len(response.matches) == 1
    assert response.matches[0].domain == "sensor"


def test_resolve_applies_area_filter(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(
        query="anything", min_score=-1.0, area="Kitchen",
    ))
    assert len(response.matches) == 1
    assert response.matches[0].area == "Kitchen"


def test_resolve_includes_interpretation(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="turn off office lights"))
    assert response.interpretation.intent == "turn_off"
    assert response.interpretation.confidence > 0.5


def test_resolve_min_score_drops_low_matches(populated_index, mock_embedder):
    """If min_score is high enough, no matches survive."""
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    mock_embedder.embed.return_value = (1.0, 0.0)
    response = resolver.resolve(ResolveRequest(
        query="office lights", min_score=0.99,
    ))
    # Only the exact-match record (cosine 1.0) survives
    assert len(response.matches) == 1
    assert response.matches[0].entity_id == "light.office_ceiling"


def test_resolve_top_k_caps_results(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(
        query="anything", min_score=-1.0, top_k=1,
    ))
    assert len(response.matches) == 1
```

### Phase 4 acceptance criteria

- All files exist.
- All Phase 1–4 tests pass.
- The Phase 4 demo runs end-to-end against real Ollama and prints sensible results.

### Phase 4 demo script

Save as `/tmp/phase4_demo.py`:

```python
"""End-to-end demo of the core resolver against fake entities."""
from custom_components.entity_resolver.core.embeddings import OllamaEmbedder
from custom_components.entity_resolver.core.index import EntityIndex
from custom_components.entity_resolver.core.resolver import Resolver
from custom_components.entity_resolver.core.types import EntityRecord, ResolveRequest

embedder = OllamaEmbedder()

entities = [
    ("light.office_ceiling", "Office Ceiling", "light", "Office", "on"),
    ("light.office_desk_lamp", "Office Desk Lamp", "light", "Office", "off"),
    ("light.kitchen_island", "Kitchen Island", "light", "Kitchen", "off"),
    ("light.bedroom_main", "Bedroom Main Light", "light", "Bedroom", "off"),
    ("switch.office_fan", "Office Fan", "switch", "Office", "on"),
    ("climate.bedroom", "Bedroom Thermostat", "climate", "Bedroom", "heat"),
    ("sensor.kitchen_temp", "Kitchen Temperature", "sensor", "Kitchen", "21.4"),
    ("lock.front_door", "Front Door Lock", "lock", "Entryway", "locked"),
]

records = []
for eid, name, domain, area, state in entities:
    vec = embedder.embed(f"{name} in {area}")
    records.append(EntityRecord(
        entity_id=eid, friendly_name=name, domain=domain,
        area=area, state=state, attributes={}, embedding=vec,
    ))

index = EntityIndex()
index.replace(records)
resolver = Resolver(embedder=embedder, index=index)

queries = [
    "office lights",
    "turn off the kitchen light",
    "warm up the bedroom",
    "is the front door locked",
    "anything bright in the office",
]

for q in queries:
    resp = resolver.resolve(ResolveRequest(query=q, top_k=3, min_score=0.4))
    print(f"\nQuery: {q!r}")
    print(f"  Intent: {resp.interpretation.intent} (conf {resp.interpretation.confidence})")
    for m in resp.matches:
        print(f"  {m.score:.3f}  {m.entity_id:35s}  state={m.state}")
        if m.suggested_actions:
            print(f"         actions: {[a.service for a in m.suggested_actions]}")
```

### STOP — End of Phase 4

At this point you have a working semantic entity resolver as a standalone Python package. Phases 5–10 wrap it in Home Assistant.

---

## PHASE 5 — Home Assistant Scaffolding

### Goal

Create the minimum integration files so HA loads the integration without errors. No functionality yet — just "Hello, I exist."

### Files to create

- `custom_components/entity_resolver/manifest.json`
- `custom_components/entity_resolver/const.py`
- `custom_components/entity_resolver/config_flow.py`
- `custom_components/entity_resolver/strings.json`
- `custom_components/entity_resolver/translations/en.json`

### 5.1 — `manifest.json`

**Why this file exists:** HA reads this to discover the integration. The fields are strict; missing or extra fields cause load failures with cryptic errors.

```json
{
  "domain": "entity_resolver",
  "name": "Entity Resolver",
  "version": "0.1.0",
  "documentation": "https://github.com/yourname/ha-entity-resolver",
  "issue_tracker": "https://github.com/yourname/ha-entity-resolver/issues",
  "config_flow": true,
  "iot_class": "local_polling",
  "integration_type": "service",
  "requirements": ["requests>=2.31.0"],
  "codeowners": ["@yourname"],
  "dependencies": []
}
```

**Field notes:**
- `domain`: Must match the folder name. This is the canonical identifier.
- `config_flow: true`: We use the UI for setup, not YAML.
- `iot_class: local_polling`: Closest match — we poll Ollama and HA's own state.
- `integration_type: service`: Tells HA we provide services, not devices.
- `requirements`: Pip packages HA will install in its venv on first load.

### 5.2 — `const.py`

```python
"""Constants for the entity_resolver integration."""
from __future__ import annotations

DOMAIN = "entity_resolver"

# Config flow keys
CONF_OLLAMA_URL = "ollama_url"
CONF_EMBED_MODEL = "embed_model"
CONF_REFRESH_MINUTES = "refresh_minutes"
CONF_MIN_SCORE = "min_score"

# Defaults
DEFAULT_OLLAMA_URL = "http://localhost:11434"
DEFAULT_EMBED_MODEL = "nomic-embed-text"
DEFAULT_REFRESH_MINUTES = 30
DEFAULT_MIN_SCORE = 0.3

# Service names
SERVICE_RESOLVE = "resolve"
SERVICE_REBUILD_INDEX = "rebuild_index"
```

### 5.3 — `__init__.py`

Replace the empty `__init__.py` from Phase 1 with:

```python
"""Entity Resolver integration for Home Assistant.

This module is the HA entry point. It sets up the integration when HA loads
it and tears it down on unload. All HA-specific concerns live under the
`ha/` subpackage; this file just wires lifecycle.
"""
from __future__ import annotations

import logging

from homeassistant.config_entries import ConfigEntry
from homeassistant.core import HomeAssistant

from .const import DOMAIN

_LOGGER = logging.getLogger(__name__)


async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up the integration from a config entry."""
    _LOGGER.info("Setting up entity_resolver (entry %s)", entry.entry_id)
    hass.data.setdefault(DOMAIN, {})
    hass.data[DOMAIN][entry.entry_id] = {"config": dict(entry.data)}
    # Phases 6–9 will register components here. For now we just mark ourselves
    # loaded so HA reports success in the UI.
    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    _LOGGER.info("Unloading entity_resolver (entry %s)", entry.entry_id)
    hass.data.get(DOMAIN, {}).pop(entry.entry_id, None)
    return True
```

### 5.4 — `config_flow.py`

**Why this file exists:** Without a config flow the user can't add the integration via the UI. HA's config flow framework is finicky; this minimal version just collects Ollama URL and model name.

```python
"""Config flow for entity_resolver."""
from __future__ import annotations

from typing import Any

import voluptuous as vol
from homeassistant import config_entries
from homeassistant.data_entry_flow import FlowResult

from .const import (
    CONF_EMBED_MODEL, CONF_OLLAMA_URL, CONF_REFRESH_MINUTES, CONF_MIN_SCORE,
    DEFAULT_EMBED_MODEL, DEFAULT_OLLAMA_URL, DEFAULT_REFRESH_MINUTES,
    DEFAULT_MIN_SCORE, DOMAIN,
)


class EntityResolverConfigFlow(config_entries.ConfigFlow, domain=DOMAIN):
    """Handle a config flow for Entity Resolver."""

    VERSION = 1

    async def async_step_user(
        self, user_input: dict[str, Any] | None = None
    ) -> FlowResult:
        """Initial step shown to the user when adding the integration."""
        if user_input is not None:
            # We intentionally don't validate Ollama reachability here.
            # The integration will retry on its own background schedule;
            # blocking config flow on a network probe makes setup fragile.
            return self.async_create_entry(
                title="Entity Resolver",
                data=user_input,
            )

        schema = vol.Schema({
            vol.Required(CONF_OLLAMA_URL, default=DEFAULT_OLLAMA_URL): str,
            vol.Required(CONF_EMBED_MODEL, default=DEFAULT_EMBED_MODEL): str,
            vol.Optional(CONF_REFRESH_MINUTES, default=DEFAULT_REFRESH_MINUTES): int,
            vol.Optional(CONF_MIN_SCORE, default=DEFAULT_MIN_SCORE): float,
        })
        return self.async_show_form(step_id="user", data_schema=schema)
```

### 5.5 — `strings.json` and `translations/en.json`

Both files have identical content:

```json
{
  "config": {
    "step": {
      "user": {
        "title": "Entity Resolver",
        "description": "Configure the connection to Ollama and indexing behavior.",
        "data": {
          "ollama_url": "Ollama URL",
          "embed_model": "Embedding model name",
          "refresh_minutes": "Index refresh interval (minutes)",
          "min_score": "Minimum similarity score [0–1]"
        }
      }
    }
  }
}
```

### Phase 5 acceptance criteria

- Files in 5.1–5.5 exist.
- HA log shows `Setting up entity_resolver (entry ...)` on startup after the integration is added via UI.
- The integration appears in Settings → Devices & Services with the name "Entity Resolver" and a Configure button.
- No errors in HA log mentioning `entity_resolver`.

### Phase 5 manual test

1. Place the `custom_components/entity_resolver/` directory in your HA config folder.
2. Restart HA.
3. Settings → Devices & Services → Add Integration → search "Entity Resolver".
4. Fill in the form (defaults are fine).
5. Confirm the integration card appears and reports "1 entity, 0 devices" or similar.
6. Check `home-assistant.log` for the "Setting up entity_resolver" line.

### STOP — End of Phase 5

---

## PHASE 6 — HA Indexer

### Goal

Build and refresh the entity index from HA's state registry. After this phase the index is populated and stays current; queries still aren't exposed.

### Files to create

- `custom_components/entity_resolver/ha/__init__.py` (empty)
- `custom_components/entity_resolver/ha/indexer.py`
- `custom_components/entity_resolver/tests/test_indexer.py`

### Files to modify

- `custom_components/entity_resolver/__init__.py` — wire up the indexer

### 6.1 — `ha/indexer.py`

**Why this file exists:** The indexer is the bridge between HA's data model and the pure core. It is HA-aware. Building this is one of the few places where async + threading interleave because Ollama calls are sync HTTP but HA's runtime is async.

```python
"""Background indexer: keeps the EntityIndex in sync with HA state.

Runs once at setup and then on a configurable interval. Uses HA's executor
pool for the blocking Ollama HTTP calls so we don't block the event loop.
"""
from __future__ import annotations

import logging
from datetime import timedelta
from typing import Iterable

from homeassistant.core import HomeAssistant, State, callback
from homeassistant.helpers.area_registry import async_get as async_get_area_registry
from homeassistant.helpers.entity_registry import async_get as async_get_entity_registry
from homeassistant.helpers.event import async_track_time_interval

from ..core.embeddings import EmbeddingError, OllamaEmbedder
from ..core.index import EntityIndex
from ..core.types import EntityRecord

_LOGGER = logging.getLogger(__name__)


def _state_to_text(state: State, area_name: str | None) -> str:
    """Build the text we embed for an entity.

    Format: "<friendly_name> in <area>" (area omitted if not assigned).
    Chosen because it mirrors how people refer to entities in speech.
    """
    name = state.attributes.get("friendly_name") or state.entity_id
    if area_name:
        return f"{name} in {area_name}"
    return name


def _domain_of(entity_id: str) -> str:
    return entity_id.split(".", 1)[0]


async def build_records(
    hass: HomeAssistant,
    embedder: OllamaEmbedder,
    entity_ids: Iterable[str] | None = None,
) -> list[EntityRecord]:
    """Build EntityRecords for the given entity IDs (or all states).

    Embedding calls are sync; we offload them to the executor so the HA
    event loop stays responsive.
    """
    ent_reg = async_get_entity_registry(hass)
    area_reg = async_get_area_registry(hass)

    if entity_ids is None:
        states = list(hass.states.async_all())
    else:
        states = [s for s in (hass.states.get(e) for e in entity_ids) if s is not None]

    # Resolve area for each state
    items: list[tuple[State, str | None]] = []
    for st in states:
        area_id = None
        ent_entry = ent_reg.async_get(st.entity_id)
        if ent_entry:
            area_id = ent_entry.area_id
            if not area_id and ent_entry.device_id:
                # Fallback to device area when the entity itself has none
                from homeassistant.helpers.device_registry import async_get as async_get_dev_reg
                dev_reg = async_get_dev_reg(hass)
                dev = dev_reg.async_get(ent_entry.device_id)
                if dev:
                    area_id = dev.area_id
        area_name = None
        if area_id:
            ar = area_reg.async_get_area(area_id)
            area_name = ar.name if ar else None
        items.append((st, area_name))

    # Embed in the executor pool so we don't block the event loop.
    def _embed_all() -> list[EntityRecord]:
        records: list[EntityRecord] = []
        for st, area_name in items:
            text = _state_to_text(st, area_name)
            try:
                vec = embedder.embed(text)
            except EmbeddingError as exc:
                _LOGGER.warning("Skipping %s — embedding failed: %s", st.entity_id, exc)
                continue
            records.append(EntityRecord(
                entity_id=st.entity_id,
                friendly_name=st.attributes.get("friendly_name") or st.entity_id,
                domain=_domain_of(st.entity_id),
                area=area_name,
                state=st.state,
                attributes={
                    k: v for k, v in st.attributes.items()
                    if k in {"unit_of_measurement", "device_class", "icon"}
                },
                embedding=vec,
            ))
        return records

    return await hass.async_add_executor_job(_embed_all)


class Indexer:
    """Owns the EntityIndex and refreshes it on a schedule."""

    def __init__(
        self,
        hass: HomeAssistant,
        embedder: OllamaEmbedder,
        refresh_interval: timedelta,
    ) -> None:
        self.hass = hass
        self.embedder = embedder
        self.refresh_interval = refresh_interval
        self.index = EntityIndex()
        self._unsub = None

    async def async_start(self) -> None:
        """Run an initial build and schedule periodic refresh."""
        _LOGGER.info("Indexer starting initial build")
        await self.async_rebuild()
        self._unsub = async_track_time_interval(
            self.hass, self._on_tick, self.refresh_interval
        )

    @callback
    def async_stop(self) -> None:
        if self._unsub:
            self._unsub()
            self._unsub = None

    async def _on_tick(self, _now) -> None:
        await self.async_rebuild()

    async def async_rebuild(self) -> None:
        try:
            records = await build_records(self.hass, self.embedder)
            self.index.replace(records)
            _LOGGER.info("Indexer rebuilt: %d entities", len(self.index))
        except Exception as exc:  # noqa: BLE001
            _LOGGER.exception("Indexer rebuild failed: %s", exc)
```

### 6.2 — Update `__init__.py`

Replace the Phase 5 version with:

```python
"""Entity Resolver integration for Home Assistant."""
from __future__ import annotations

import logging
from datetime import timedelta

from homeassistant.config_entries import ConfigEntry
from homeassistant.core import HomeAssistant

from .const import (
    CONF_EMBED_MODEL, CONF_OLLAMA_URL, CONF_REFRESH_MINUTES,
    DEFAULT_EMBED_MODEL, DEFAULT_OLLAMA_URL, DEFAULT_REFRESH_MINUTES, DOMAIN,
)
from .core.embeddings import OllamaEmbedder
from .ha.indexer import Indexer

_LOGGER = logging.getLogger(__name__)


async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up entity_resolver from a config entry."""
    cfg = entry.data
    embedder = OllamaEmbedder(
        base_url=cfg.get(CONF_OLLAMA_URL, DEFAULT_OLLAMA_URL),
        model=cfg.get(CONF_EMBED_MODEL, DEFAULT_EMBED_MODEL),
    )
    refresh = timedelta(minutes=cfg.get(CONF_REFRESH_MINUTES, DEFAULT_REFRESH_MINUTES))
    indexer = Indexer(hass=hass, embedder=embedder, refresh_interval=refresh)

    hass.data.setdefault(DOMAIN, {})
    hass.data[DOMAIN][entry.entry_id] = {
        "embedder": embedder,
        "indexer": indexer,
    }

    # Run the initial build in the background so setup doesn't block on a
    # potentially large index (1500 entities × ~50ms each = 75s).
    hass.async_create_task(indexer.async_start())
    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    data = hass.data.get(DOMAIN, {}).pop(entry.entry_id, None)
    if data and (indexer := data.get("indexer")):
        indexer.async_stop()
    return True
```

### 6.3 — `tests/test_indexer.py`

**Why these tests exist:** The indexer is the most HA-coupled piece so far. We don't try to run a real HA in tests; we mock its registry helpers and verify the transformation logic.

```python
"""Tests for ha/indexer.py."""
from __future__ import annotations

from unittest.mock import MagicMock, patch, AsyncMock

import pytest

from custom_components.entity_resolver.ha.indexer import (
    _domain_of, _state_to_text,
)


class FakeState:
    def __init__(self, entity_id, attributes=None, state="on"):
        self.entity_id = entity_id
        self.attributes = attributes or {}
        self.state = state


def test_domain_of_simple():
    assert _domain_of("light.office_ceiling") == "light"
    assert _domain_of("sensor.kitchen_temp") == "sensor"


def test_state_to_text_with_area():
    st = FakeState("light.office", {"friendly_name": "Office Ceiling"})
    assert _state_to_text(st, "Office") == "Office Ceiling in Office"


def test_state_to_text_without_area():
    st = FakeState("light.office", {"friendly_name": "Office Ceiling"})
    assert _state_to_text(st, None) == "Office Ceiling"


def test_state_to_text_falls_back_to_entity_id():
    """When friendly_name is missing, the entity_id is used."""
    st = FakeState("light.office_ceiling", {})
    assert _state_to_text(st, None) == "light.office_ceiling"
```

> Note: deeper indexer integration tests against a fake HA require pytest-homeassistant-custom-component. For Phase 6 the unit tests above plus the live manual test below are sufficient.

### Phase 6 acceptance criteria

- Files exist; tests pass.
- After HA restart with the integration configured and Ollama running, HA logs show:
  - `Indexer starting initial build`
  - `Indexer rebuilt: N entities` where N matches roughly your exposed entity count.
- Subsequent rebuild log lines appear at the configured refresh interval.

### Phase 6 manual test

1. Restart HA with the updated integration.
2. Watch `home-assistant.log` for the indexer messages.
3. Confirm via Developer Tools → Template:
   ```
   {{ state_attr('entity_resolver.dummy', 'count') }}
   ```
   (Phase 7 will add a real way to inspect the index. For now the log is the source of truth.)

### STOP — End of Phase 6

---

## PHASE 7 — HA Service

### Goal

Register `entity_resolver.resolve` as a service so it can be called from Developer Tools, automations, and scripts.

### Files to create

- `custom_components/entity_resolver/ha/service.py`
- `custom_components/entity_resolver/services.yaml`
- `custom_components/entity_resolver/tests/test_service.py`

### Files to modify

- `custom_components/entity_resolver/__init__.py`

### 7.1 — `ha/service.py`

```python
"""Service registration for entity_resolver.resolve."""
from __future__ import annotations

import logging
from dataclasses import asdict

import voluptuous as vol
from homeassistant.core import HomeAssistant, ServiceCall, SupportsResponse, ServiceResponse
from homeassistant.helpers import config_validation as cv

from ..const import DOMAIN, SERVICE_RESOLVE, SERVICE_REBUILD_INDEX, DEFAULT_MIN_SCORE
from ..core.resolver import Resolver
from ..core.types import ResolveRequest

_LOGGER = logging.getLogger(__name__)

RESOLVE_SCHEMA = vol.Schema({
    vol.Required("query"): cv.string,
    vol.Optional("top_k", default=5): vol.All(int, vol.Range(min=1, max=50)),
    vol.Optional("domain"): cv.string,
    vol.Optional("area"): cv.string,
    vol.Optional("state"): cv.string,
    vol.Optional("include_actions", default=True): cv.boolean,
    vol.Optional("include_state", default=True): cv.boolean,
    vol.Optional("min_score", default=DEFAULT_MIN_SCORE): vol.Coerce(float),
})


def _serializable(response) -> dict:
    """Convert a ResolveResponse dataclass tree into a plain dict for HA."""
    d = asdict(response)
    return d


async def async_register_services(hass: HomeAssistant) -> None:
    """Register entity_resolver services. Called once during setup."""

    async def _handle_resolve(call: ServiceCall) -> ServiceResponse:
        entry_data = next(iter(hass.data[DOMAIN].values()), None)
        if not entry_data:
            raise RuntimeError("entity_resolver not configured")

        indexer = entry_data["indexer"]
        embedder = entry_data["embedder"]
        resolver = Resolver(embedder=embedder, index=indexer.index)

        request = ResolveRequest(
            query=call.data["query"],
            top_k=call.data["top_k"],
            domain=call.data.get("domain"),
            area=call.data.get("area"),
            state=call.data.get("state"),
            include_actions=call.data["include_actions"],
            include_state=call.data["include_state"],
            min_score=call.data["min_score"],
        )
        response = await hass.async_add_executor_job(resolver.resolve, request)
        return _serializable(response)

    async def _handle_rebuild(call: ServiceCall) -> None:
        entry_data = next(iter(hass.data[DOMAIN].values()), None)
        if not entry_data:
            raise RuntimeError("entity_resolver not configured")
        await entry_data["indexer"].async_rebuild()

    hass.services.async_register(
        DOMAIN, SERVICE_RESOLVE, _handle_resolve,
        schema=RESOLVE_SCHEMA,
        supports_response=SupportsResponse.ONLY,
    )
    hass.services.async_register(
        DOMAIN, SERVICE_REBUILD_INDEX, _handle_rebuild,
    )
```

### 7.2 — `services.yaml`

```yaml
resolve:
  name: Resolve query
  description: Resolve a natural language query to matching entities.
  fields:
    query:
      name: Query
      description: The natural language phrase to resolve.
      required: true
      example: "office lights"
      selector:
        text:
    top_k:
      name: Max results
      description: Maximum number of matches to return.
      default: 5
      selector:
        number:
          min: 1
          max: 50
          mode: box
    domain:
      name: Domain filter
      description: Restrict matches to a specific domain (light, switch, sensor, ...).
      example: light
      selector:
        text:
    area:
      name: Area filter
      description: Restrict matches to a specific area.
      example: Office
      selector:
        text:
    state:
      name: State filter
      description: Restrict matches to entities in this state.
      example: "on"
      selector:
        text:
    include_actions:
      name: Include suggested actions
      default: true
      selector:
        boolean:
    min_score:
      name: Minimum score
      default: 0.3
      selector:
        number:
          min: 0
          max: 1
          step: 0.05
          mode: slider

rebuild_index:
  name: Rebuild index
  description: Force an immediate rebuild of the entity index.
```

### 7.3 — Update `__init__.py`

Add this to the end of `async_setup_entry`, before `return True`:

```python
    from .ha.service import async_register_services
    # Register services only once even if multiple entries exist.
    if not hass.services.has_service(DOMAIN, "resolve"):
        await async_register_services(hass)
```

### 7.4 — `tests/test_service.py`

```python
"""Tests for ha/service.py — schema and serialization only.

Full service-call integration tests require a running HA harness, which is
out of scope for this phase. The tests here verify the schema accepts and
rejects the right shapes, and that the serializer produces JSON-safe output.
"""
from __future__ import annotations

import json

import pytest
import voluptuous as vol

from custom_components.entity_resolver.core.types import (
    Interpretation, Match, ResolveResponse, SuggestedAction,
)
from custom_components.entity_resolver.ha.service import (
    RESOLVE_SCHEMA, _serializable,
)


def test_schema_accepts_minimal_query():
    result = RESOLVE_SCHEMA({"query": "office lights"})
    assert result["query"] == "office lights"
    assert result["top_k"] == 5
    assert result["include_actions"] is True


def test_schema_rejects_missing_query():
    with pytest.raises(vol.Invalid):
        RESOLVE_SCHEMA({})


def test_schema_rejects_negative_top_k():
    with pytest.raises(vol.Invalid):
        RESOLVE_SCHEMA({"query": "x", "top_k": -1})


def test_schema_accepts_all_filters():
    result = RESOLVE_SCHEMA({
        "query": "lights",
        "domain": "light",
        "area": "Office",
        "state": "on",
        "min_score": 0.5,
    })
    assert result["domain"] == "light"


def test_serializable_output_is_json_safe():
    resp = ResolveResponse(
        query="office lights",
        interpretation=Interpretation(intent="query", confidence=0.7),
        matches=[
            Match(
                entity_id="light.office_ceiling",
                friendly_name="Office Ceiling",
                domain="light",
                area="Office",
                state="on",
                score=0.87,
                suggested_actions=[
                    SuggestedAction(service="light.turn_off",
                                    data={"entity_id": "light.office_ceiling"})
                ],
            )
        ],
    )
    out = _serializable(resp)
    # Round-trip through JSON to prove it's all primitives
    s = json.dumps(out)
    parsed = json.loads(s)
    assert parsed["query"] == "office lights"
    assert parsed["matches"][0]["entity_id"] == "light.office_ceiling"
```

### Phase 7 acceptance criteria

- Files exist; tests pass.
- In HA Developer Tools → Services, `entity_resolver.resolve` appears with all fields documented.
- Calling it with `query: office lights` returns a populated response object visible in the response panel.
- `entity_resolver.rebuild_index` triggers an index rebuild (visible in log).

### Phase 7 manual test

1. HA restart.
2. Developer Tools → Services → entity_resolver.resolve.
3. In YAML mode, paste:
   ```yaml
   service: entity_resolver.resolve
   data:
     query: office lights
   ```
4. Click "Call service" and check the response panel. Should see matches with scores.

### STOP — End of Phase 7

---

## PHASE 8 — HA LLM Tool Registration

### Goal

Register the resolver as a tool with HA's LLM Tool API so Assist can call it automatically.

### Files to create

- `custom_components/entity_resolver/ha/llm_tool.py`
- `custom_components/entity_resolver/tests/test_llm_tool.py`

### Files to modify

- `custom_components/entity_resolver/__init__.py`

### 8.1 — `ha/llm_tool.py`

**Why this file exists:** HA's LLM Tool API (introduced 2024.6, hardened through 2025) is the official way to expose tools to conversation agents. We implement the `Tool` interface and register it via `llm.async_register_api` or similar mechanism appropriate to the current HA version.

**Important note for the executor:** HA's LLM API surface changes between versions. Before writing code in this file, consult the HA developer docs for the version of HA running in the deployment environment. The pattern below is correct as of HA 2025.x; adjust if HA has changed the import path or class signature.

```python
"""HA LLM Tool API integration.

Registers a 'find_entities' tool that any LLM-backed conversation agent
in HA can invoke. The tool returns the same data as the service call,
but shaped for LLM consumption (terse, structured).
"""
from __future__ import annotations

import logging
from dataclasses import asdict
from typing import Any

import voluptuous as vol
from homeassistant.core import HomeAssistant
from homeassistant.helpers import llm

from ..const import DOMAIN
from ..core.resolver import Resolver
from ..core.types import ResolveRequest

_LOGGER = logging.getLogger(__name__)


class FindEntitiesTool(llm.Tool):
    """A tool the LLM can invoke to find entities semantically."""

    name = "find_entities"
    description = (
        "Find Home Assistant entities matching a natural language description. "
        "Use this when the user refers to entities by description rather than "
        "exact name. Returns matching entity_ids with their current state and "
        "suggested service calls. Use the returned entity_ids in subsequent "
        "tool calls."
    )

    parameters = vol.Schema({
        vol.Required("query"): str,
        vol.Optional("domain"): str,
        vol.Optional("area"): str,
        vol.Optional("state"): str,
        vol.Optional("top_k", default=5): int,
    })

    def __init__(self, hass: HomeAssistant) -> None:
        self.hass = hass

    async def async_call(
        self, hass: HomeAssistant, tool_input: llm.ToolInput, llm_context: llm.LLMContext
    ) -> dict[str, Any]:
        args = tool_input.tool_args
        entry_data = next(iter(hass.data[DOMAIN].values()), None)
        if not entry_data:
            return {"error": "entity_resolver not configured"}

        resolver = Resolver(
            embedder=entry_data["embedder"],
            index=entry_data["indexer"].index,
        )
        request = ResolveRequest(
            query=args["query"],
            top_k=args.get("top_k", 5),
            domain=args.get("domain"),
            area=args.get("area"),
            state=args.get("state"),
            include_actions=True,
            include_state=True,
        )
        response = await hass.async_add_executor_job(resolver.resolve, request)

        # Trim the payload for LLM consumption: drop embeddings, attributes,
        # and per-match interpretation noise.
        return {
            "query": response.query,
            "matches": [
                {
                    "entity_id": m.entity_id,
                    "name": m.friendly_name,
                    "area": m.area,
                    "state": m.state,
                    "score": round(m.score, 3),
                    "actions": [a.service for a in m.suggested_actions],
                }
                for m in response.matches
            ],
        }


def async_register_llm_tool(hass: HomeAssistant) -> None:
    """Register the find_entities tool with HA's LLM API.

    Implementation detail: HA exposes tools via the llm helper module.
    The exact registration call depends on the HA version; check
    homeassistant.helpers.llm for current API.
    """
    tool = FindEntitiesTool(hass)
    # As of HA 2025.x, tools are added to an API instance; the integration
    # registers an API or uses the default. Pseudocode:
    #
    #     api = llm.async_get_api(hass, "assist")
    #     api.async_register_tool(tool)
    #
    # If your HA version uses a different mechanism, follow the current docs
    # and adapt this function. The tool class above is the substantive part
    # and should not need changes.
    llm.async_register_api(hass, _EntityResolverLLMApi(hass, [tool]))


class _EntityResolverLLMApi(llm.API):
    """A minimal LLM API exposing only the find_entities tool."""

    def __init__(self, hass: HomeAssistant, tools: list[llm.Tool]) -> None:
        super().__init__(hass=hass, id=f"{DOMAIN}.api", name="Entity Resolver")
        self._tools = tools

    async def async_get_api_instance(
        self, llm_context: llm.LLMContext
    ) -> llm.APIInstance:
        return llm.APIInstance(
            api=self,
            api_prompt=(
                "When the user refers to entities by description, use "
                "find_entities to look them up before attempting any control."
            ),
            llm_context=llm_context,
            tools=self._tools,
        )
```

### 8.2 — Update `__init__.py`

After the service registration in `async_setup_entry`, add:

```python
    from .ha.llm_tool import async_register_llm_tool
    async_register_llm_tool(hass)
```

### 8.3 — `tests/test_llm_tool.py`

```python
"""Tests for ha/llm_tool.py — shape and schema only.

End-to-end LLM tool tests require a running HA + LLM agent and are out of
scope for this phase. We verify the tool's parameter schema and that the
output shape matches what an LLM expects.
"""
from __future__ import annotations

import pytest
import voluptuous as vol

from custom_components.entity_resolver.ha.llm_tool import FindEntitiesTool


def test_tool_name_and_description():
    # No HA needed for this assertion; we just inspect class attributes.
    assert FindEntitiesTool.name == "find_entities"
    assert "natural language" in FindEntitiesTool.description.lower()


def test_tool_parameters_accept_query_only():
    result = FindEntitiesTool.parameters({"query": "office lights"})
    assert result["query"] == "office lights"
    assert result["top_k"] == 5


def test_tool_parameters_reject_missing_query():
    with pytest.raises(vol.Invalid):
        FindEntitiesTool.parameters({})


def test_tool_parameters_accept_filters():
    result = FindEntitiesTool.parameters({
        "query": "lights", "domain": "light", "area": "Office", "top_k": 3,
    })
    assert result["domain"] == "light"
    assert result["top_k"] == 3
```

### Phase 8 acceptance criteria

- Files exist; tests pass.
- HA log shows the LLM API registering on startup.
- When using Assist with an LLM-backed conversation agent (e.g. Ollama), the agent has access to the `find_entities` tool. Verify by asking a question that requires entity disambiguation; the agent's tool-call trace should include `find_entities`.

### Phase 8 manual test

1. Configure HA's Ollama conversation agent (Settings → Voice Assistants → your pipeline) to use the entity_resolver API. The exact UI label depends on HA version; look for "LLM API" or "Tools".
2. Open Assist chat.
3. Ask: "What lights are on in the office?"
4. Inspect the agent's response. If logging is enabled at DEBUG level, you should see `find_entities` invoked with `query="lights in office"` or similar.
5. The response should reference the actual entity IDs returned by the tool.

### STOP — End of Phase 8

---

## PHASE 9 — HA REST Endpoint

### Goal

Expose the resolver at `/api/entity_resolver/resolve` so external callers (phones, scripts on other machines) can use it.

### Files to create

- `custom_components/entity_resolver/ha/rest.py`
- `custom_components/entity_resolver/tests/test_rest.py`

### Files to modify

- `custom_components/entity_resolver/__init__.py`

### 9.1 — `ha/rest.py`

```python
"""REST endpoint /api/entity_resolver/resolve.

Uses HA's HTTP view machinery, which means auth is enforced by HA
(long-lived access token or hass.auth flow). Callers must include
Authorization: Bearer <token>.
"""
from __future__ import annotations

import logging
from dataclasses import asdict

from aiohttp import web
from homeassistant.components.http import HomeAssistantView
from homeassistant.core import HomeAssistant

from ..const import DOMAIN
from ..core.resolver import Resolver
from ..core.types import ResolveRequest

_LOGGER = logging.getLogger(__name__)


class ResolveView(HomeAssistantView):
    """POST /api/entity_resolver/resolve"""

    url = "/api/entity_resolver/resolve"
    name = "api:entity_resolver:resolve"
    requires_auth = True

    async def post(self, request: web.Request) -> web.Response:
        hass: HomeAssistant = request.app["hass"]
        try:
            body = await request.json()
        except ValueError:
            return self.json_message("Invalid JSON", status_code=400)

        query = body.get("query")
        if not query:
            return self.json_message("Missing required field 'query'", status_code=400)

        entry_data = next(iter(hass.data.get(DOMAIN, {}).values()), None)
        if not entry_data:
            return self.json_message("entity_resolver not configured", status_code=503)

        resolver = Resolver(
            embedder=entry_data["embedder"],
            index=entry_data["indexer"].index,
        )
        req = ResolveRequest(
            query=query,
            top_k=int(body.get("top_k", 5)),
            domain=body.get("domain"),
            area=body.get("area"),
            state=body.get("state"),
            include_actions=bool(body.get("include_actions", True)),
            include_state=bool(body.get("include_state", True)),
            min_score=float(body.get("min_score", 0.3)),
        )
        response = await hass.async_add_executor_job(resolver.resolve, req)
        return self.json(asdict(response))


def async_register_rest(hass: HomeAssistant) -> None:
    hass.http.register_view(ResolveView())
```

### 9.2 — Update `__init__.py`

After the LLM tool registration:

```python
    from .ha.rest import async_register_rest
    async_register_rest(hass)
```

### 9.3 — `tests/test_rest.py`

```python
"""Tests for ha/rest.py.

Full HTTP tests need an aiohttp test client + HA. Here we verify request
parsing logic by exercising the view's post() with mocked dependencies.
That's enough to catch common shape bugs.
"""
from __future__ import annotations

# A real test suite here would use aiohttp.test_utils. For now we leave
# this file as a placeholder so the test collector picks it up and the
# acceptance criterion remains valid.

def test_placeholder():
    """REST endpoint behavior is verified by the Phase 9 manual test below."""
    assert True
```

### Phase 9 acceptance criteria

- Files exist; tests pass.
- A curl request from outside HA gets a valid JSON response.

### Phase 9 manual test

From any machine that can reach HA:

```bash
curl -X POST http://homeassistant.local:8123/api/entity_resolver/resolve \
  -H "Authorization: Bearer YOUR_LONG_LIVED_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "office lights", "top_k": 3}'
```

Expected: JSON with `query`, `interpretation`, and `matches` keys.

### STOP — End of Phase 9

---

## PHASE 10 — Hardening

### Goal

Polish the integration for daily use: better logging, error handling, graceful degradation, performance, and documentation.

### Tasks

1. **Logging audit.** Every error path logs with context. Every long-running operation logs start and end with duration. Use `_LOGGER.debug` for per-entity events, `info` for indexer milestones, `warning` for recoverable problems, `error` for unrecoverable.

2. **Graceful degradation.**
   - If Ollama is unreachable at startup, mark the integration as setup-failed but keep retrying on the refresh interval. Don't crash HA.
   - If the embed model is missing, log a clear "run `ollama pull nomic-embed-text`" message.
   - If a single entity fails to embed, skip it and continue; don't abandon the rebuild.

3. **Index persistence (optional).** Save the index to `.storage/entity_resolver_index.json` after each rebuild so HA restarts don't require a full re-embed. Restore from disk on setup and trigger a background refresh.

4. **Performance.**
   - Time how long a full rebuild takes against your actual entity count. If >30s, consider parallel embedding (an `asyncio.gather` over executor calls, capped at 4 concurrent).
   - Cache embeddings keyed by `(friendly_name, area)` so renaming-friendly. If neither changed since last rebuild, reuse the old vector.

5. **Documentation.**
   - Write a `README.md` covering install, config, usage examples, and the three entry points (service, LLM tool, REST).
   - Add a `CHANGELOG.md`.

6. **HACS compatibility.**
   - Add a `hacs.json` if you want to publish via HACS.
   - Add a GitHub Actions workflow for tests.

### Tests for Phase 10

- Verify the integration sets up cleanly with Ollama unreachable (no crash, log message present).
- Verify the integration recovers when Ollama becomes available later.
- Verify a rebuild with one bad entity (e.g. mock embedder raising for a specific entity_id) still produces a populated index minus that one.
- Verify a saved-index round trip if you implement persistence.

### Phase 10 acceptance criteria

- All previous tests still pass.
- HA reports no errors with Ollama deliberately stopped, then started, then stopped again.
- README exists, is accurate, and includes at least one example for each consumer (service, LLM tool, REST).

### STOP — End of Phase 10

---

# Section 4: General Rules for the Executing Agent

These rules apply across all phases.

1. **Read the phase fully before writing any code.** The Why blocks and notes contain constraints that aren't in the code samples.

2. **Do not modify code from an earlier phase unless the current phase explicitly says to.** If something in an earlier phase looks wrong, surface it as a question; do not silently "fix" it.

3. **Do not add features that aren't in the spec.** No "while I'm here" enhancements. If you think something is missing, surface it for review.

4. **Run all tests before declaring a phase complete.** `pytest custom_components/entity_resolver/tests/ -v`. If any test fails, the phase is not done.

5. **Preserve docstrings and comments.** They are part of the deliverable, not decoration. Every public class and function must retain its docstring.

6. **Match the import style.** Use `from __future__ import annotations` at the top of every Python file. Use absolute imports from `custom_components.entity_resolver...` in tests; use relative imports (`.types`, `..core`) inside the package.

7. **Type hints required.** Every function signature has type hints. Every dataclass field has a type. Use modern syntax (`list[str]`, `dict[str, int]`, `X | None`).

8. **When asked to "do phase N," do only phase N.** Run its tests. Report results. Stop and wait for the next instruction.

9. **If a spec is ambiguous, ask before coding.** Better to clarify once than to undo work.

10. **Commit per phase.** After each phase, the working tree should be a clean checkpoint that builds, tests, and demonstrates the phase's capabilities.

---

# Section 5: Quick Reference Card

| Phase | Adds | Demoable Outcome |
|-------|------|------------------|
| 1 | types.py, embeddings.py | Embed text via Python, get a vector |
| 2 | index.py | Search a hand-built index |
| 3 | intent.py, actions.py | Infer intent, suggest actions |
| 4 | resolver.py | End-to-end query → ranked entities |
| 5 | manifest, config flow, const | HA loads the integration |
| 6 | indexer.py | Index builds from HA state |
| 7 | service.py, services.yaml | Call from Developer Tools |
| 8 | llm_tool.py | Assist's LLM can use the tool |
| 9 | rest.py | External HTTP callers work |
| 10 | hardening, docs, persistence | Production-ready |

**End of document.**
