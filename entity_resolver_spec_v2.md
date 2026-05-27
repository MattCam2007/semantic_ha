# Entity Resolver — Revised Build Specification

**Version:** 1.1
**Revised from:** 1.0 (staff review findings applied)
**Target executor:** AI coding agent with file-write access to a Home Assistant `config/` directory.
**Required reading:** This entire document before starting any phase.
**Execution model:** Phases are sequential. Each phase produces a working, tested artifact. Do NOT skip ahead.

---

## Changes from v1.0

1. **Phase 0 added** — project scaffolding (pytest config, dev dependencies). Without this, no tests run on a fresh clone.
2. **Annotation style unified** — `Optional[X]` replaced with `X | None` throughout. The spec said "use modern syntax" but used legacy style in the code.
3. **Minimum HA version added** to `manifest.json`. The LLM Tool API requires 2024.6+; loading on older versions produces cryptic errors.
4. **Device registry import moved** out of loop body in `ha/indexer.py`.
5. **Concurrent rebuild guard added** to `Indexer` — without it, slow Ollama + timer tick = two simultaneous rebuilds racing on index replacement.
6. **`Indexer.is_ready` property added** — callers return a descriptive error instead of silent empty results during initial build.
7. **Dead `entity_ids` parameter removed** from `build_records` — never called with a value, never tested.
8. **`Resolver` stored in `hass.data`** — created once per entry, not on every service/tool call.
9. **Services unregistered on unload** — the original `async_unload_entry` only cleaned `hass.data`, leaving stale handlers on reload.
10. **LLM API unregistered on unload** — same issue.
11. **`include_state` added to `services.yaml`** — was in schema and dataclass but invisible in Developer Tools UI.
12. **Phase order swapped** — Phase 8 is now REST endpoint, Phase 9 is LLM tool. The EOCA function definition (Track B of Phase 9) depends on the REST endpoint existing first.
13. **REST input validation hardened** — `int()`/`float()` coercions on untrusted input wrapped in try/except; returns 400 instead of 500.
14. **`test_rest.py` is a real test file** — the placeholder `assert True` is replaced with actual tests.
15. **Phase 9 has two tracks** — Track A: HA LLM Tool API (official integrations). Track B: ready-made EOCA function definition for Extended OpenAI Conversation pointing at Ollama.
16. **Section 1 design claim corrected** — "no per-consumer wiring" was false. Track A requires one-time selection in conversation agent options. Track B requires one-time config paste.
17. **Phase 10 tasks prioritised** — split into required-for-production and nice-to-have.
18. **Inline imports moved to module level** in `__init__.py`.

---

## Document Conventions

- **Why blocks** explain rationale. Do not strip them.
- **Code blocks** are reference implementations — complete and minimal.
- **Test blocks** are mandatory. A phase is not complete until all tests pass.
- **STOP markers** are phase boundaries. Do not cross without explicit instruction.

---

# Section 1: High-Level Overview

## What this project is

A Home Assistant custom integration named **Entity Resolver** that turns natural language queries into structured references to HA entities, annotated with current state and suggested service-call actions.

It exists as three things in one codebase:

1. A **standalone Python module** with the pure resolver logic (no HA dependency).
2. A **Home Assistant integration** that wraps that module and registers it with HA's LLM Tool API, its service API, and its REST API.
3. An **embedding-backed entity index** built and refreshed in the background using a local Ollama instance running `nomic-embed-text`.

## What problem it solves

Home Assistant's built-in entity matching is template-based. Large language models bridge natural language gaps but hallucinate entity IDs when given raw entity lists. Embedding-based semantic search resolves these failures deterministically using a small specialist model.

## Who uses it

The integration exposes three entry points:

1. **HA LLM Tool API** — for conversation agents that implement HA's official tool framework (official Ollama integration, official OpenAI integration, Google AI, etc.). Requires one-time selection of "Entity Resolver" in the conversation agent's options.
2. **EOCA custom function** — for Extended OpenAI Conversation pointing at any OpenAI-compatible backend (e.g. local Ollama). Requires one-time paste of a ready-made function definition into EOCA's config. Note: the Ollama model must support tool/function calling (e.g. `qwen2.5`, `llama3.1`, `llama3.2`, `mistral-nemo`).
3. **HA service + REST endpoint** — for automations, scripts, and external callers.

## Core design principles

1. **Resolve, don't execute.** The integration suggests actions but never calls services. Callers execute.
2. **Pure core, thin shells.** All matching logic lives in `core/` with no HA imports. HA-specific code is a thin wrapper.
3. **Embeddings for recall, filters for precision.**
4. **Fail loudly in development, gracefully in production.**
5. **Minimal user wiring.** One-time setup per conversation agent is acceptable. Zero ongoing configuration is the goal.

## Glossary

- **Entity** — A controllable or observable thing in HA (`light.office_ceiling`).
- **Domain** — The prefix before the dot: `light`, `switch`, `sensor`, `climate`, etc.
- **Area** — A user-defined room or zone. Entities can be assigned to areas.
- **Embedding** — A fixed-length vector of floats representing semantic meaning.
- **Cosine similarity** — A scalar in [-1, 1] measuring vector alignment.
- **Index** — Pre-computed `{entity, embedding, metadata}` collection.
- **LLM Tool API** — HA's mechanism (added 2024.6) for integrations to expose tools to LLM conversation agents.
- **EOCA** — Extended OpenAI Conversation, a custom integration that uses OpenAI-style function calling independently of HA's LLM Tool API.

---

# Section 2: Architecture

## Module structure

```
custom_components/entity_resolver/
├── __init__.py
├── manifest.json
├── const.py
├── config_flow.py
├── strings.json
├── translations/en.json
├── services.yaml
├── core/
│   ├── __init__.py
│   ├── types.py
│   ├── embeddings.py
│   ├── index.py
│   ├── intent.py
│   ├── actions.py
│   └── resolver.py
├── ha/
│   ├── __init__.py
│   ├── indexer.py
│   ├── service.py
│   ├── rest.py
│   └── llm_tool.py
├── docs/
│   └── eoca_function.json
└── tests/
    ├── __init__.py
    ├── conftest.py
    ├── test_types.py
    ├── test_embeddings.py
    ├── test_index.py
    ├── test_intent.py
    ├── test_actions.py
    ├── test_resolver.py
    ├── test_service.py
    ├── test_rest.py
    └── test_llm_tool.py
```

## The two-layer rule

`core/` — no HA imports allowed. Pure Python, testable in isolation.
`ha/` — only place HA imports are allowed. Translates between HA data shapes and core dataclasses.

## Phase plan

| Phase | Adds | Demoable outcome |
|-------|------|-----------------|
| 0 | pyproject.toml, requirements-dev.txt | `pytest` runs without import errors |
| 1 | types.py, embeddings.py | Embed text, get a vector |
| 2 | index.py | Search a hand-built index |
| 3 | intent.py, actions.py | Infer intent, suggest actions |
| 4 | resolver.py | End-to-end query → ranked entities |
| 5 | manifest, config flow, const | HA loads the integration |
| 6 | indexer.py | Index builds from HA state |
| 7 | service.py, services.yaml | Call from Developer Tools |
| 8 | rest.py | External HTTP callers work |
| 9 | llm_tool.py + EOCA docs | Assist/EOCA can use the tool |
| 10 | Hardening, docs, persistence | Production-ready |

---

# Section 3: Phase Specifications

---

## PHASE 0 — Project Scaffolding

### Goal

Establish the files that make the project runnable on a fresh clone. Without these, `pytest` fails immediately with `ModuleNotFoundError`.

### Files to create

- `pyproject.toml`
- `requirements-dev.txt`

### 0.1 — `pyproject.toml`

**Why:** pytest needs `.` on `sys.path` to resolve `custom_components.entity_resolver.*` imports. Without `pythonpath = ["."]`, every test fails before a single assertion runs.

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["custom_components/entity_resolver/tests"]
```

### 0.2 — `requirements-dev.txt`

**Why:** Phases 1–4 tests need `pytest` and `requests`. Phases 5–9 tests import from `homeassistant` and `voluptuous`. Without a pinned list, a fresh executor has no way to know what to install.

```
pytest>=8.0
requests>=2.31.0
voluptuous>=0.14.0
homeassistant>=2024.6.0
```

### Phase 0 acceptance criteria

- `pip install -r requirements-dev.txt` completes without error.
- `pytest --collect-only` (with no test files yet) exits 0.

### STOP — End of Phase 0

---

## PHASE 1 — Core Types and Embeddings

### Goal

Create the foundational data structures and the Ollama client.

### Files to create

- `custom_components/entity_resolver/__init__.py` (empty)
- `custom_components/entity_resolver/core/__init__.py` (empty)
- `custom_components/entity_resolver/core/types.py`
- `custom_components/entity_resolver/core/embeddings.py`
- `custom_components/entity_resolver/tests/__init__.py` (empty)
- `custom_components/entity_resolver/tests/conftest.py`
- `custom_components/entity_resolver/tests/test_types.py`
- `custom_components/entity_resolver/tests/test_embeddings.py`

### 1.1 — `core/types.py`

**Why:** Every other module imports from here. One file for all dataclass definitions prevents circular imports and lets a reader grasp the data model in 60 seconds.

Note on annotations: `from __future__ import annotations` is required in every file. Use `X | None` (PEP 604) not `Optional[X]`. Use `list[X]` and `dict[K, V]` (PEP 585) not `List[X]` or `Dict[K, V]`.

```python
"""Core data types for the entity resolver."""
from __future__ import annotations

from dataclasses import dataclass, field


@dataclass(frozen=True)
class EntityRecord:
    """One indexed entity with the data needed for search and response.

    Frozen because once indexed, a record must not be mutated.
    Re-indexing produces a new record.
    """
    entity_id: str
    friendly_name: str
    domain: str
    area: str | None
    state: str
    attributes: dict
    embedding: tuple[float, ...]


@dataclass
class ResolveRequest:
    """Input to the resolver."""
    query: str
    top_k: int = 5
    domain: str | None = None
    area: str | None = None
    state: str | None = None
    include_actions: bool = True
    include_state: bool = True
    min_score: float = 0.3


@dataclass
class SuggestedAction:
    """A single service call template the caller could execute."""
    service: str
    data: dict


@dataclass
class Match:
    """A single resolved entity in a response."""
    entity_id: str
    friendly_name: str
    domain: str
    area: str | None
    state: str
    score: float
    suggested_actions: list[SuggestedAction] = field(default_factory=list)


@dataclass
class Interpretation:
    """The resolver's guess at user intent from the query text.

    intent: one of "turn_on", "turn_off", "toggle", "query", "set", "unknown".
    confidence: heuristic score in [0, 1]. Rule-based, not calibrated.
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

**Why:** Centralising Ollama HTTP calls means tests mock one class and nothing else touches the network.

```python
"""Ollama embedding client."""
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
    """Embeds text using a local Ollama instance."""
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
        """Embed multiple strings sequentially.

        Ollama's /api/embeddings does not support batching natively.
        Kept as a separate method so callers signal intent and real
        batching can be added later without API change.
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
            return any(m.startswith(self.model) for m in models)
        except (requests.RequestException, ValueError) as exc:
            logger.warning("Ollama health check failed: %s", exc)
            return False
```

### 1.3 — `tests/conftest.py`

```python
"""Shared pytest fixtures for entity_resolver tests."""
from __future__ import annotations

from unittest.mock import MagicMock, patch

import pytest


@pytest.fixture
def fake_embedding_vector() -> tuple[float, ...]:
    """A short fake embedding vector. Real nomic-embed-text returns 768 floats."""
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
    import requests as req
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        mock_post.side_effect = req.ConnectionError("simulated network failure")
        yield mock_post
```

### 1.4 — `tests/test_types.py`

```python
"""Tests for core/types.py."""
from __future__ import annotations

import pytest

from custom_components.entity_resolver.core.types import (
    EntityRecord, Interpretation, Match, ResolveRequest,
    ResolveResponse, SuggestedAction,
)


def test_entity_record_is_frozen():
    rec = EntityRecord(
        entity_id="light.office_ceiling",
        friendly_name="Office Ceiling",
        domain="light",
        area="Office",
        state="on",
        attributes={},
        embedding=(0.1, 0.2),
    )
    with pytest.raises((AttributeError, Exception)):
        rec.entity_id = "light.kitchen"  # type: ignore


def test_resolve_request_defaults():
    req = ResolveRequest(query="office lights")
    assert req.top_k == 5
    assert req.domain is None
    assert req.area is None
    assert req.state is None
    assert req.include_actions is True
    assert req.include_state is True
    assert req.min_score == 0.3


def test_match_default_actions_is_independent_list():
    m1 = Match(entity_id="light.a", friendly_name="A", domain="light",
               area=None, state="on", score=0.9)
    m2 = Match(entity_id="light.b", friendly_name="B", domain="light",
               area=None, state="off", score=0.8)
    m1.suggested_actions.append(SuggestedAction(service="light.turn_off", data={}))
    assert len(m2.suggested_actions) == 0


def test_resolve_response_round_trip():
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
```

### 1.5 — `tests/test_embeddings.py`

```python
"""Tests for core/embeddings.py."""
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
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        success = MagicMock()
        success.json.return_value = {"embedding": list(fake_embedding_vector)}
        success.raise_for_status = MagicMock()
        mock_post.side_effect = [
            requests.ConnectionError("boom"),
            requests.ConnectionError("boom"),
            success,
        ]
        embedder = OllamaEmbedder(retry_backoff_seconds=0.0)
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
        assert OllamaEmbedder().health_check() is True


def test_health_check_false_when_model_missing():
    with patch("custom_components.entity_resolver.core.embeddings.requests.get") as mock_get:
        mock_response = MagicMock()
        mock_response.json.return_value = {"models": [{"name": "qwen2.5:14b"}]}
        mock_response.raise_for_status = MagicMock()
        mock_get.return_value = mock_response
        assert OllamaEmbedder().health_check() is False


def test_health_check_false_on_connection_error():
    with patch("custom_components.entity_resolver.core.embeddings.requests.get") as mock_get:
        mock_get.side_effect = requests.ConnectionError("boom")
        assert OllamaEmbedder().health_check() is False


@pytest.mark.integration
@pytest.mark.skipif(
    os.environ.get("RUN_INTEGRATION_TESTS") != "1",
    reason="Set RUN_INTEGRATION_TESTS=1 to run.",
)
def test_real_ollama_round_trip():
    embedder = OllamaEmbedder()
    assert embedder.health_check(), "Ollama not reachable or model missing"
    vec = embedder.embed("office lights")
    assert len(vec) > 100
    assert all(isinstance(x, float) for x in vec)
```

### Phase 1 acceptance criteria

- All files exist with specified content.
- `pytest custom_components/entity_resolver/tests/ -v` exits 0.

### STOP — End of Phase 1

---

## PHASE 2 — Index and Search

### Files to create

- `custom_components/entity_resolver/core/index.py`
- `custom_components/entity_resolver/tests/test_index.py`

### 2.1 — `core/index.py`

**Why:** Centralises all entity storage and cosine search. Plain Python + math.sqrt is fast enough for ≤1500 entities (sub-10ms). If entity count exceeds 10k, swap in numpy — the interface stays the same.

```python
"""In-memory entity index with cosine-similarity search."""
from __future__ import annotations

import math
from dataclasses import dataclass, field
from typing import Iterable

from .types import EntityRecord


def cosine_similarity(a: tuple[float, ...], b: tuple[float, ...]) -> float:
    """Cosine similarity in [-1, 1]. Returns 0.0 for zero-magnitude vectors."""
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
    """In-memory store of EntityRecords with cosine search."""
    records: tuple[EntityRecord, ...] = field(default_factory=tuple)

    def replace(self, new_records: Iterable[EntityRecord]) -> None:
        """Atomically replace the entire index contents."""
        self.records = tuple(new_records)

    def __len__(self) -> int:
        return len(self.records)

    def filter(
        self,
        domain: str | None = None,
        area: str | None = None,
        state: str | None = None,
    ) -> list[EntityRecord]:
        """Apply hard filters. AND-combined. Area match is case-insensitive."""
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
        domain: str | None = None,
        area: str | None = None,
        state: str | None = None,
    ) -> list[tuple[float, EntityRecord]]:
        """Return up to top_k (score, record) tuples sorted by descending score."""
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

```python
"""Tests for core/index.py."""
from __future__ import annotations

import pytest

from custom_components.entity_resolver.core.index import EntityIndex, cosine_similarity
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
        entity_id=entity_id, friendly_name=friendly_name, domain=domain,
        area=area, state=state, attributes={}, embedding=embedding,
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
        assert cosine_similarity((3.0, 4.0), (30.0, 40.0)) == pytest.approx(1.0)


class TestEntityIndexBasics:
    def test_empty_index_has_length_zero(self):
        assert len(EntityIndex()) == 0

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

    def test_filter_by_area(self, populated_index):
        assert len(populated_index.filter(area="Office")) == 2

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

    def test_filter_no_filters_returns_all(self, populated_index):
        assert len(populated_index.filter()) == 4

    def test_filter_area_skips_records_with_no_area(self, populated_index):
        results = populated_index.filter(area="Office")
        assert all(r.area is not None for r in results)


class TestEntityIndexSearch:
    @pytest.fixture
    def directional_index(self):
        idx = EntityIndex()
        idx.replace([
            make_record(entity_id="light.a", embedding=(1.0, 0.0, 0.0)),
            make_record(entity_id="light.b", embedding=(0.0, 1.0, 0.0)),
            make_record(entity_id="light.c", embedding=(0.0, 0.0, 1.0)),
        ])
        return idx

    def test_search_returns_best_match_first(self, directional_index):
        results = directional_index.search(query_embedding=(0.9, 0.1, 0.0), top_k=3, min_score=-1.0)
        assert results[0][1].entity_id == "light.a"

    def test_top_k_limits_results(self, directional_index):
        results = directional_index.search(query_embedding=(1.0, 1.0, 1.0), top_k=2, min_score=-1.0)
        assert len(results) == 2

    def test_min_score_drops_low_matches(self, directional_index):
        results = directional_index.search(query_embedding=(1.0, 1.0, 1.0), top_k=10, min_score=0.99)
        assert len(results) == 0

    def test_search_applies_filters_first(self):
        idx = EntityIndex()
        idx.replace([
            make_record(entity_id="light.a", state="on", embedding=(1.0, 0.0)),
            make_record(entity_id="light.b", state="off", embedding=(1.0, 0.0)),
        ])
        results = idx.search(query_embedding=(1.0, 0.0), top_k=5, min_score=-1.0, state="on")
        assert len(results) == 1
        assert results[0][1].entity_id == "light.a"

    def test_search_returns_scores_in_descending_order(self, directional_index):
        results = directional_index.search(query_embedding=(1.0, 0.5, 0.1), top_k=3, min_score=-1.0)
        scores = [s for s, _ in results]
        assert scores == sorted(scores, reverse=True)

    def test_search_empty_index_returns_empty(self):
        assert EntityIndex().search(query_embedding=(1.0, 0.0), top_k=5) == []
```

### Phase 2 acceptance criteria

- Files exist. All Phase 1–2 tests pass.

### STOP — End of Phase 2

---

## PHASE 3 — Intent and Actions

### Files to create

- `custom_components/entity_resolver/core/intent.py`
- `custom_components/entity_resolver/core/actions.py`
- `custom_components/entity_resolver/tests/test_intent.py`
- `custom_components/entity_resolver/tests/test_actions.py`

### 3.1 — `core/intent.py`

```python
"""Heuristic intent inference from natural language query."""
from __future__ import annotations

from .types import Interpretation

# Order matters: more specific intents first.
INTENT_KEYWORDS: list[tuple[str, list[str]]] = [
    ("set", ["set ", "change to ", "adjust ", "make it "]),
    ("turn_off", ["turn off", "switch off", "shut off", "disable", "stop ", "kill "]),
    ("turn_on", ["turn on", "switch on", "enable", "start ", "light up", "fire up"]),
    ("toggle", ["toggle", "flip "]),
    ("query", ["is ", "are ", "what is", "what's", "status", "state of", "show me", "tell me"]),
]


def infer_intent(query: str) -> Interpretation:
    """Return an Interpretation with intent and coarse confidence.

    0.7 if a keyword matched, 0.3 if default "query" fallback.
    These numbers are placeholders for a future calibrated classifier.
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

```python
"""Domain → suggested service action templates."""
from __future__ import annotations

from .types import SuggestedAction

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
    # sensor, binary_sensor, weather, sun — read-only, no actions
}


def suggest_actions_for(entity_id: str, domain: str) -> list[SuggestedAction]:
    """Build action templates for an entity. Returns [] for read-only domains."""
    return [
        SuggestedAction(service=svc, data={"entity_id": entity_id})
        for svc in DOMAIN_ACTIONS.get(domain, [])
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
    result = infer_intent("office lights")
    assert result.intent == "query"
    assert result.confidence == 0.3


def test_empty_query_returns_unknown():
    assert infer_intent("").intent == "unknown"
    assert infer_intent("   ").intent == "unknown"


def test_intent_is_case_insensitive():
    assert infer_intent("TURN OFF EVERYTHING").intent == "turn_off"


def test_specific_intent_wins_over_query():
    result = infer_intent("is the light on, then turn off the kitchen")
    assert result.intent == "turn_off"
```

### 3.4 — `tests/test_actions.py`

```python
"""Tests for core/actions.py."""
from __future__ import annotations

from custom_components.entity_resolver.core.actions import DOMAIN_ACTIONS, suggest_actions_for


def test_light_actions():
    services = [a.service for a in suggest_actions_for("light.office_ceiling", "light")]
    assert "light.turn_on" in services
    assert "light.turn_off" in services
    assert "light.toggle" in services


def test_each_action_includes_entity_id():
    for a in suggest_actions_for("light.test", "light"):
        assert a.data.get("entity_id") == "light.test"


def test_sensor_domain_has_no_actions():
    assert suggest_actions_for("sensor.kitchen_temp", "sensor") == []


def test_unknown_domain_returns_empty():
    assert suggest_actions_for("foo.bar", "foo") == []


def test_climate_actions():
    services = [a.service for a in suggest_actions_for("climate.bedroom", "climate")]
    assert "climate.set_temperature" in services
    assert "climate.set_hvac_mode" in services


def test_lock_actions():
    services = [a.service for a in suggest_actions_for("lock.front_door", "lock")]
    assert services == ["lock.lock", "lock.unlock"]


def test_all_domain_services_have_correct_format():
    for domain, services in DOMAIN_ACTIONS.items():
        for svc in services:
            assert "." in svc, f"{svc!r} missing dot"
            assert svc.startswith(domain + "."), f"{svc!r} should start with {domain!r}"
```

### Phase 3 acceptance criteria

- Files exist. All Phase 1–3 tests pass.

### STOP — End of Phase 3

---

## PHASE 4 — Resolver Orchestrator

### Files to create

- `custom_components/entity_resolver/core/resolver.py`
- `custom_components/entity_resolver/tests/test_resolver.py`

### 4.1 — `core/resolver.py`

**Why:** Single entry point for all consumers. The resolver does NOT manage the index lifecycle — that is the indexer's job.

```python
"""Resolver: composes embeddings + index + intent + actions into one API."""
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

    embedder: used to embed query text.
    index: populated by the caller (ha/indexer.py). Not built here.
    """
    embedder: OllamaEmbedder
    index: EntityIndex

    def resolve(self, request: ResolveRequest) -> ResolveResponse:
        """Resolve a natural language query to ranked entity matches."""
        interpretation = infer_intent(request.query)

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
                if request.include_actions else []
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

```python
"""Tests for core/resolver.py."""
from __future__ import annotations

from unittest.mock import MagicMock

import pytest

from custom_components.entity_resolver.core.embeddings import OllamaEmbedder
from custom_components.entity_resolver.core.index import EntityIndex
from custom_components.entity_resolver.core.resolver import Resolver
from custom_components.entity_resolver.core.types import EntityRecord, ResolveRequest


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
    emb.embed.return_value = (1.0, 0.0)
    return emb


def test_resolve_basic_flow(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="office lights", min_score=0.0))
    assert response.query == "office lights"
    assert response.matches[0].entity_id == "light.office_ceiling"
    mock_embedder.embed.assert_called_once_with("office lights")


def test_resolve_empty_index_returns_empty_matches(mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=EntityIndex())
    response = resolver.resolve(ResolveRequest(query="anything"))
    assert response.matches == []
    mock_embedder.embed.assert_not_called()


def test_resolve_attaches_suggested_actions(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="office lights", min_score=0.0, include_actions=True))
    assert any(a.service == "light.turn_off" for a in response.matches[0].suggested_actions)


def test_resolve_skips_actions_when_disabled(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="office lights", min_score=0.0, include_actions=False))
    for m in response.matches:
        assert m.suggested_actions == []


def test_resolve_applies_domain_filter(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="anything", min_score=-1.0, domain="sensor"))
    assert len(response.matches) == 1
    assert response.matches[0].domain == "sensor"


def test_resolve_applies_area_filter(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="anything", min_score=-1.0, area="Kitchen"))
    assert len(response.matches) == 1
    assert response.matches[0].area == "Kitchen"


def test_resolve_includes_interpretation(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="turn off office lights"))
    assert response.interpretation.intent == "turn_off"
    assert response.interpretation.confidence > 0.5


def test_resolve_min_score_drops_low_matches(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    mock_embedder.embed.return_value = (1.0, 0.0)
    response = resolver.resolve(ResolveRequest(query="office lights", min_score=0.99))
    assert len(response.matches) == 1
    assert response.matches[0].entity_id == "light.office_ceiling"


def test_resolve_top_k_caps_results(populated_index, mock_embedder):
    resolver = Resolver(embedder=mock_embedder, index=populated_index)
    response = resolver.resolve(ResolveRequest(query="anything", min_score=-1.0, top_k=1))
    assert len(response.matches) == 1
```

### Phase 4 acceptance criteria

- Files exist. All Phase 1–4 tests pass.
- Phase 4 demo script runs end-to-end against real Ollama and prints sensible results.

### Phase 4 demo script

Save as `/tmp/phase4_demo.py` and run from the project root:

```python
from custom_components.entity_resolver.core.embeddings import OllamaEmbedder
from custom_components.entity_resolver.core.index import EntityIndex
from custom_components.entity_resolver.core.resolver import Resolver
from custom_components.entity_resolver.core.types import EntityRecord, ResolveRequest

embedder = OllamaEmbedder()
entities = [
    ("light.office_ceiling", "Office Ceiling", "light", "Office", "on"),
    ("light.kitchen_island", "Kitchen Island", "light", "Kitchen", "off"),
    ("climate.bedroom", "Bedroom Thermostat", "climate", "Bedroom", "heat"),
    ("lock.front_door", "Front Door Lock", "lock", "Entryway", "locked"),
]
records = []
for eid, name, domain, area, state in entities:
    vec = embedder.embed(f"{name} in {area}")
    records.append(EntityRecord(entity_id=eid, friendly_name=name, domain=domain,
                                area=area, state=state, attributes={}, embedding=vec))

index = EntityIndex()
index.replace(records)
resolver = Resolver(embedder=embedder, index=index)

for q in ["office lights", "warm up the bedroom", "is the front door locked"]:
    resp = resolver.resolve(ResolveRequest(query=q, top_k=3, min_score=0.4))
    print(f"\nQuery: {q!r}  intent={resp.interpretation.intent}")
    for m in resp.matches:
        print(f"  {m.score:.3f}  {m.entity_id}")
```

### STOP — End of Phase 4

---

## PHASE 5 — Home Assistant Scaffolding

### Files to create

- `custom_components/entity_resolver/manifest.json`
- `custom_components/entity_resolver/const.py`
- `custom_components/entity_resolver/config_flow.py`
- `custom_components/entity_resolver/strings.json`
- `custom_components/entity_resolver/translations/en.json`

### File to replace

- `custom_components/entity_resolver/__init__.py` (was empty from Phase 1)

### 5.1 — `manifest.json`

**Why `homeassistant` field:** The LLM Tool API (used in Phase 9) was introduced in 2024.6. Without a minimum version declaration, the integration installs on older HA and fails at import with a confusing error.

```json
{
  "domain": "entity_resolver",
  "name": "Entity Resolver",
  "version": "0.1.0",
  "homeassistant": "2024.6.0",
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

### 5.2 — `const.py`

```python
"""Constants for the entity_resolver integration."""
from __future__ import annotations

DOMAIN = "entity_resolver"

CONF_OLLAMA_URL = "ollama_url"
CONF_EMBED_MODEL = "embed_model"
CONF_REFRESH_MINUTES = "refresh_minutes"
CONF_MIN_SCORE = "min_score"

DEFAULT_OLLAMA_URL = "http://localhost:11434"
DEFAULT_EMBED_MODEL = "nomic-embed-text"
DEFAULT_REFRESH_MINUTES = 30
DEFAULT_MIN_SCORE = 0.3

SERVICE_RESOLVE = "resolve"
SERVICE_REBUILD_INDEX = "rebuild_index"
```

### 5.3 — `__init__.py`

**Why all imports at module level:** Earlier drafts added imports inside `async_setup_entry` incrementally across phases. This version carries the final top-level import list so later phases only need to uncomment lines, not restructure the file.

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

_LOGGER = logging.getLogger(__name__)


async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up entity_resolver from a config entry."""
    _LOGGER.info("Setting up entity_resolver (entry %s)", entry.entry_id)
    hass.data.setdefault(DOMAIN, {})
    hass.data[DOMAIN][entry.entry_id] = {"config": dict(entry.data)}
    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    _LOGGER.info("Unloading entity_resolver (entry %s)", entry.entry_id)
    hass.data.get(DOMAIN, {}).pop(entry.entry_id, None)
    return True
```

### 5.4 — `config_flow.py`

```python
"""Config flow for entity_resolver."""
from __future__ import annotations

from typing import Any

import voluptuous as vol
from homeassistant import config_entries
from homeassistant.data_entry_flow import FlowResult

from .const import (
    CONF_EMBED_MODEL, CONF_MIN_SCORE, CONF_OLLAMA_URL, CONF_REFRESH_MINUTES,
    DEFAULT_EMBED_MODEL, DEFAULT_MIN_SCORE, DEFAULT_OLLAMA_URL,
    DEFAULT_REFRESH_MINUTES, DOMAIN,
)


class EntityResolverConfigFlow(config_entries.ConfigFlow, domain=DOMAIN):
    """Handle a config flow for Entity Resolver."""

    VERSION = 1

    async def async_step_user(
        self, user_input: dict[str, Any] | None = None
    ) -> FlowResult:
        if user_input is not None:
            return self.async_create_entry(title="Entity Resolver", data=user_input)

        schema = vol.Schema({
            vol.Required(CONF_OLLAMA_URL, default=DEFAULT_OLLAMA_URL): str,
            vol.Required(CONF_EMBED_MODEL, default=DEFAULT_EMBED_MODEL): str,
            vol.Optional(CONF_REFRESH_MINUTES, default=DEFAULT_REFRESH_MINUTES): int,
            vol.Optional(CONF_MIN_SCORE, default=DEFAULT_MIN_SCORE): float,
        })
        return self.async_show_form(step_id="user", data_schema=schema)
```

### 5.5 — `strings.json` and `translations/en.json`

Both files are identical:

```json
{
  "config": {
    "step": {
      "user": {
        "title": "Entity Resolver",
        "description": "Configure the connection to Ollama and indexing behaviour.",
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

- Files exist. HA loads the integration and logs "Setting up entity_resolver".
- Integration appears in Settings → Devices & Services.

### STOP — End of Phase 5

---

## PHASE 6 — HA Indexer

### Files to create

- `custom_components/entity_resolver/ha/__init__.py` (empty)
- `custom_components/entity_resolver/ha/indexer.py`
- `custom_components/entity_resolver/tests/test_indexer.py`

### File to replace

- `custom_components/entity_resolver/__init__.py`

### 6.1 — `ha/indexer.py`

**Changes from v1.0:**
- Device registry import moved to top of file (was inside loop body).
- `entity_ids` parameter removed from `build_records` — it was never called with a value and had no tests.
- `asyncio.Lock` added to `Indexer` — prevents two concurrent rebuilds racing on `index.replace()` when Ollama is slow and a timer tick fires mid-rebuild.
- `is_ready` property added — callers can detect the window between startup and first completed build and return a descriptive error instead of silent empty results.

```python
"""Background indexer: keeps the EntityIndex in sync with HA state."""
from __future__ import annotations

import asyncio
import logging
from datetime import timedelta

from homeassistant.core import HomeAssistant, State, callback
from homeassistant.helpers.area_registry import async_get as async_get_area_registry
from homeassistant.helpers.device_registry import async_get as async_get_device_registry
from homeassistant.helpers.entity_registry import async_get as async_get_entity_registry
from homeassistant.helpers.event import async_track_time_interval

from ..core.embeddings import EmbeddingError, OllamaEmbedder
from ..core.index import EntityIndex
from ..core.types import EntityRecord

_LOGGER = logging.getLogger(__name__)


def _state_to_text(state: State, area_name: str | None) -> str:
    """Build the text we embed for an entity: '<name> in <area>' or just '<name>'."""
    name = state.attributes.get("friendly_name") or state.entity_id
    if area_name:
        return f"{name} in {area_name}"
    return name


def _domain_of(entity_id: str) -> str:
    return entity_id.split(".", 1)[0]


async def build_records(
    hass: HomeAssistant,
    embedder: OllamaEmbedder,
) -> list[EntityRecord]:
    """Build EntityRecords for all current HA states.

    Embedding calls are sync blocking HTTP; offloaded to the executor so
    the HA event loop stays responsive.
    """
    ent_reg = async_get_entity_registry(hass)
    area_reg = async_get_area_registry(hass)
    dev_reg = async_get_device_registry(hass)

    states = list(hass.states.async_all())

    items: list[tuple[State, str | None]] = []
    for st in states:
        area_id = None
        ent_entry = ent_reg.async_get(st.entity_id)
        if ent_entry:
            area_id = ent_entry.area_id
            if not area_id and ent_entry.device_id:
                dev = dev_reg.async_get(ent_entry.device_id)
                if dev:
                    area_id = dev.area_id
        area_name: str | None = None
        if area_id:
            ar = area_reg.async_get_area(area_id)
            area_name = ar.name if ar else None
        items.append((st, area_name))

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
        self._lock = asyncio.Lock()
        self._ready = False

    @property
    def is_ready(self) -> bool:
        """True once the first successful index build has completed."""
        return self._ready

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
        """Rebuild the index. Skips if a rebuild is already in progress."""
        if self._lock.locked():
            _LOGGER.debug("Indexer rebuild already in progress — skipping tick")
            return
        async with self._lock:
            try:
                records = await build_records(self.hass, self.embedder)
                self.index.replace(records)
                self._ready = True
                _LOGGER.info("Indexer rebuilt: %d entities", len(self.index))
            except Exception as exc:  # noqa: BLE001
                _LOGGER.exception("Indexer rebuild failed: %s", exc)
```

### 6.2 — `__init__.py` (Phase 6 version)

**Changes:** Wires up the indexer and creates the `Resolver` once per entry, stored in `hass.data`. Both the service handler (Phase 7) and LLM tool handler (Phase 9) retrieve the shared Resolver rather than constructing a new one per call.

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
from .core.resolver import Resolver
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
    resolver = Resolver(embedder=embedder, index=indexer.index)

    hass.data.setdefault(DOMAIN, {})
    hass.data[DOMAIN][entry.entry_id] = {
        "embedder": embedder,
        "indexer": indexer,
        "resolver": resolver,
    }

    # Background task: initial build + schedule. Does not block setup.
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

```python
"""Tests for ha/indexer.py — helper functions and Indexer state."""
from __future__ import annotations

import asyncio
from unittest.mock import AsyncMock, MagicMock, patch

import pytest

from custom_components.entity_resolver.ha.indexer import (
    Indexer, _domain_of, _state_to_text,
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
    st = FakeState("light.office_ceiling", {})
    assert _state_to_text(st, None) == "light.office_ceiling"


def test_indexer_not_ready_before_build():
    hass = MagicMock()
    embedder = MagicMock()
    from datetime import timedelta
    indexer = Indexer(hass=hass, embedder=embedder, refresh_interval=timedelta(minutes=30))
    assert indexer.is_ready is False


@pytest.mark.asyncio
async def test_indexer_ready_after_rebuild():
    from datetime import timedelta
    hass = MagicMock()
    embedder = MagicMock()
    indexer = Indexer(hass=hass, embedder=embedder, refresh_interval=timedelta(minutes=30))

    with patch(
        "custom_components.entity_resolver.ha.indexer.build_records",
        new=AsyncMock(return_value=[]),
    ):
        await indexer.async_rebuild()

    assert indexer.is_ready is True


@pytest.mark.asyncio
async def test_indexer_skips_concurrent_rebuild():
    """A second async_rebuild call while one is running returns immediately."""
    from datetime import timedelta
    hass = MagicMock()
    embedder = MagicMock()
    indexer = Indexer(hass=hass, embedder=embedder, refresh_interval=timedelta(minutes=30))

    call_count = 0

    async def slow_build(*_):
        nonlocal call_count
        call_count += 1
        await asyncio.sleep(0.05)
        return []

    with patch(
        "custom_components.entity_resolver.ha.indexer.build_records",
        new=slow_build,
    ):
        await asyncio.gather(indexer.async_rebuild(), indexer.async_rebuild())

    assert call_count == 1
```

Note: `test_indexer.py` uses `pytest-asyncio`. Add `pytest-asyncio>=0.23` to `requirements-dev.txt` and add `asyncio_mode = "auto"` to `pyproject.toml`:

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["custom_components/entity_resolver/tests"]
asyncio_mode = "auto"
```

And update `requirements-dev.txt`:

```
pytest>=8.0
pytest-asyncio>=0.23
requests>=2.31.0
voluptuous>=0.14.0
homeassistant>=2024.6.0
```

### Phase 6 acceptance criteria

- Files exist. All Phase 1–6 tests pass.
- After HA restart, log shows `Indexer rebuilt: N entities`.

### STOP — End of Phase 6

---

## PHASE 7 — HA Service

### Files to create

- `custom_components/entity_resolver/ha/service.py`
- `custom_components/entity_resolver/services.yaml`
- `custom_components/entity_resolver/tests/test_service.py`

### File to replace

- `custom_components/entity_resolver/__init__.py`

### 7.1 — `ha/service.py`

**Changes from v1.0:**
- Retrieves the shared `Resolver` from `hass.data` instead of constructing a new one per call.

```python
"""Service registration for entity_resolver."""
from __future__ import annotations

import logging
from dataclasses import asdict

import voluptuous as vol
from homeassistant.core import HomeAssistant, ServiceCall, ServiceResponse, SupportsResponse
from homeassistant.helpers import config_validation as cv

from ..const import DEFAULT_MIN_SCORE, DOMAIN, SERVICE_REBUILD_INDEX, SERVICE_RESOLVE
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
    """Convert a ResolveResponse dataclass tree into a plain dict."""
    return asdict(response)


async def async_register_services(hass: HomeAssistant) -> None:
    """Register entity_resolver services."""

    async def _handle_resolve(call: ServiceCall) -> ServiceResponse:
        entry_data = next(iter(hass.data[DOMAIN].values()), None)
        if not entry_data:
            raise RuntimeError("entity_resolver not configured")
        if not entry_data["indexer"].is_ready:
            raise RuntimeError("entity_resolver index is still building — try again shortly")

        resolver = entry_data["resolver"]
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


def async_unregister_services(hass: HomeAssistant) -> None:
    """Remove entity_resolver services. Called on unload."""
    hass.services.async_remove(DOMAIN, SERVICE_RESOLVE)
    hass.services.async_remove(DOMAIN, SERVICE_REBUILD_INDEX)
```

### 7.2 — `services.yaml`

**Change from v1.0:** `include_state` field added so it appears in Developer Tools UI.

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
          step: 1
          mode: box
    domain:
      name: Domain filter
      description: Restrict to a domain (light, switch, sensor, ...).
      example: light
      selector:
        text:
    area:
      name: Area filter
      description: Restrict to a specific area.
      example: Office
      selector:
        text:
    state:
      name: State filter
      description: Restrict to entities in this state.
      example: "on"
      selector:
        text:
    include_actions:
      name: Include suggested actions
      default: true
      selector:
        boolean:
    include_state:
      name: Include current state in results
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

### 7.3 — `__init__.py` (Phase 7 version)

**Changes:** Imports at top level. Services registered on setup, unregistered on unload. No `has_service` guard — always re-register on setup (the unload removes them cleanly).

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
from .core.resolver import Resolver
from .ha.indexer import Indexer
from .ha.service import async_register_services, async_unregister_services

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
    resolver = Resolver(embedder=embedder, index=indexer.index)

    hass.data.setdefault(DOMAIN, {})
    hass.data[DOMAIN][entry.entry_id] = {
        "embedder": embedder,
        "indexer": indexer,
        "resolver": resolver,
    }

    hass.async_create_task(indexer.async_start())
    await async_register_services(hass)
    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    data = hass.data.get(DOMAIN, {}).pop(entry.entry_id, None)
    if data and (indexer := data.get("indexer")):
        indexer.async_stop()
    async_unregister_services(hass)
    return True
```

### 7.4 — `tests/test_service.py`

```python
"""Tests for ha/service.py — schema and serialization."""
from __future__ import annotations

import json

import pytest
import voluptuous as vol

from custom_components.entity_resolver.core.types import (
    Interpretation, Match, ResolveResponse, SuggestedAction,
)
from custom_components.entity_resolver.ha.service import RESOLVE_SCHEMA, _serializable


def test_schema_accepts_minimal_query():
    result = RESOLVE_SCHEMA({"query": "office lights"})
    assert result["query"] == "office lights"
    assert result["top_k"] == 5
    assert result["include_actions"] is True
    assert result["include_state"] is True


def test_schema_rejects_missing_query():
    with pytest.raises(vol.Invalid):
        RESOLVE_SCHEMA({})


def test_schema_rejects_negative_top_k():
    with pytest.raises(vol.Invalid):
        RESOLVE_SCHEMA({"query": "x", "top_k": -1})


def test_schema_accepts_all_filters():
    result = RESOLVE_SCHEMA({
        "query": "lights", "domain": "light", "area": "Office",
        "state": "on", "min_score": 0.5, "include_state": False,
    })
    assert result["domain"] == "light"
    assert result["include_state"] is False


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
    parsed = json.loads(json.dumps(out))
    assert parsed["query"] == "office lights"
    assert parsed["matches"][0]["entity_id"] == "light.office_ceiling"
```

### Phase 7 acceptance criteria

- Files exist. All Phase 1–7 tests pass.
- `entity_resolver.resolve` and `entity_resolver.rebuild_index` appear in Developer Tools → Services.
- Calling resolve with `query: office lights` returns populated matches.

### STOP — End of Phase 7

---

## PHASE 8 — HA REST Endpoint

### Goal

Expose the resolver at `/api/entity_resolver/resolve` for external callers (scripts, phone apps, EOCA — see Phase 9 Track B).

### Files to create

- `custom_components/entity_resolver/ha/rest.py`
- `custom_components/entity_resolver/tests/test_rest.py`

### File to replace

- `custom_components/entity_resolver/__init__.py`

### 8.1 — `ha/rest.py`

**Changes from v1.0:**
- Input coercions (`int()`, `float()`) wrapped in try/except — bad values return 400 instead of 500.
- Uses shared `Resolver` from `hass.data`.
- Note: HA HTTP views have no unregister mechanism. Once registered, a view persists until HA restarts. This is a known HA limitation — document it, do not work around it.

```python
"""REST endpoint /api/entity_resolver/resolve."""
from __future__ import annotations

import logging
from dataclasses import asdict

from aiohttp import web
from homeassistant.components.http import HomeAssistantView
from homeassistant.core import HomeAssistant

from ..const import DEFAULT_MIN_SCORE, DOMAIN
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
        except (ValueError, Exception):
            return self.json_message("Invalid JSON body", status_code=400)

        if not body.get("query"):
            return self.json_message("Missing required field 'query'", status_code=400)

        try:
            top_k = int(body.get("top_k", 5))
            min_score = float(body.get("min_score", DEFAULT_MIN_SCORE))
        except (TypeError, ValueError) as exc:
            return self.json_message(f"Invalid numeric field: {exc}", status_code=400)

        entry_data = next(iter(hass.data.get(DOMAIN, {}).values()), None)
        if not entry_data:
            return self.json_message("entity_resolver not configured", status_code=503)
        if not entry_data["indexer"].is_ready:
            return self.json_message("Index is still building — try again shortly", status_code=503)

        resolver = entry_data["resolver"]
        req = ResolveRequest(
            query=body["query"],
            top_k=top_k,
            domain=body.get("domain"),
            area=body.get("area"),
            state=body.get("state"),
            include_actions=bool(body.get("include_actions", True)),
            include_state=bool(body.get("include_state", True)),
            min_score=min_score,
        )
        response = await hass.async_add_executor_job(resolver.resolve, req)
        return self.json(asdict(response))


def async_register_rest(hass: HomeAssistant) -> None:
    """Register the REST view. Views cannot be unregistered — call once only."""
    hass.http.register_view(ResolveView())
```

### 8.2 — `__init__.py` (Phase 8 version)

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
from .core.resolver import Resolver
from .ha.indexer import Indexer
from .ha.rest import async_register_rest
from .ha.service import async_register_services, async_unregister_services

_LOGGER = logging.getLogger(__name__)

_rest_registered = False


async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up entity_resolver from a config entry."""
    global _rest_registered  # noqa: PLW0603

    cfg = entry.data
    embedder = OllamaEmbedder(
        base_url=cfg.get(CONF_OLLAMA_URL, DEFAULT_OLLAMA_URL),
        model=cfg.get(CONF_EMBED_MODEL, DEFAULT_EMBED_MODEL),
    )
    refresh = timedelta(minutes=cfg.get(CONF_REFRESH_MINUTES, DEFAULT_REFRESH_MINUTES))
    indexer = Indexer(hass=hass, embedder=embedder, refresh_interval=refresh)
    resolver = Resolver(embedder=embedder, index=indexer.index)

    hass.data.setdefault(DOMAIN, {})
    hass.data[DOMAIN][entry.entry_id] = {
        "embedder": embedder,
        "indexer": indexer,
        "resolver": resolver,
    }

    hass.async_create_task(indexer.async_start())
    await async_register_services(hass)

    # REST views cannot be unregistered; register only once per HA process.
    if not _rest_registered:
        async_register_rest(hass)
        _rest_registered = True

    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    data = hass.data.get(DOMAIN, {}).pop(entry.entry_id, None)
    if data and (indexer := data.get("indexer")):
        indexer.async_stop()
    async_unregister_services(hass)
    return True
```

### 8.3 — `tests/test_rest.py`

**Changes from v1.0:** Real tests replacing the `assert True` placeholder.

```python
"""Tests for ha/rest.py — input parsing and error paths."""
from __future__ import annotations

import json
from unittest.mock import AsyncMock, MagicMock, patch

import pytest

from custom_components.entity_resolver.ha.rest import ResolveView


def _make_request(body: dict | str, hass_data: dict | None = None) -> MagicMock:
    """Build a fake aiohttp request."""
    request = MagicMock()
    if isinstance(body, dict):
        request.json = AsyncMock(return_value=body)
    else:
        request.json = AsyncMock(side_effect=ValueError("bad json"))

    hass = MagicMock()
    hass.data = {
        "entity_resolver": {
            "entry1": hass_data or _ready_entry_data()
        }
    } if hass_data is not None else {"entity_resolver": {"entry1": _ready_entry_data()}}
    request.app = {"hass": hass}
    return request


def _ready_entry_data():
    from unittest.mock import MagicMock
    from custom_components.entity_resolver.core.types import (
        Interpretation, ResolveResponse,
    )
    indexer = MagicMock()
    indexer.is_ready = True
    resolver = MagicMock()
    resolver.resolve.return_value = ResolveResponse(
        query="test",
        interpretation=Interpretation(intent="query", confidence=0.3),
        matches=[],
    )
    return {"indexer": indexer, "resolver": resolver}


@pytest.mark.asyncio
async def test_missing_query_returns_400():
    view = ResolveView()
    request = _make_request({"top_k": 3})
    response = await view.post(request)
    assert response.status == 400


@pytest.mark.asyncio
async def test_invalid_json_returns_400():
    view = ResolveView()
    request = _make_request("not json")
    response = await view.post(request)
    assert response.status == 400


@pytest.mark.asyncio
async def test_invalid_top_k_returns_400():
    view = ResolveView()
    request = _make_request({"query": "lights", "top_k": "abc"})
    response = await view.post(request)
    assert response.status == 400


@pytest.mark.asyncio
async def test_invalid_min_score_returns_400():
    view = ResolveView()
    request = _make_request({"query": "lights", "min_score": "bad"})
    response = await view.post(request)
    assert response.status == 400


@pytest.mark.asyncio
async def test_not_configured_returns_503():
    view = ResolveView()
    request = MagicMock()
    request.json = AsyncMock(return_value={"query": "lights"})
    hass = MagicMock()
    hass.data = {"entity_resolver": {}}
    request.app = {"hass": hass}
    response = await view.post(request)
    assert response.status == 503


@pytest.mark.asyncio
async def test_index_not_ready_returns_503():
    entry_data = _ready_entry_data()
    entry_data["indexer"].is_ready = False
    view = ResolveView()
    request = _make_request({"query": "lights"}, hass_data=entry_data)
    response = await view.post(request)
    assert response.status == 503


@pytest.mark.asyncio
async def test_valid_request_returns_200():
    view = ResolveView()
    request = _make_request({"query": "office lights"})
    hass = request.app["hass"]
    hass.async_add_executor_job = AsyncMock(
        return_value=hass.data["entity_resolver"]["entry1"]["resolver"].resolve.return_value
    )
    response = await view.post(request)
    assert response.status == 200
```

### Phase 8 acceptance criteria

- Files exist. All Phase 1–8 tests pass.
- `curl -X POST .../api/entity_resolver/resolve -H "Authorization: Bearer TOKEN" -d '{"query":"office lights"}'` returns JSON.

### Phase 8 manual test

```bash
curl -X POST http://homeassistant.local:8123/api/entity_resolver/resolve \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"query": "office lights", "top_k": 3}'
```

### STOP — End of Phase 8

---

## PHASE 9 — LLM Tool Registration

### Goal

Two independent tracks. Both deliver the same capability to different conversation agent architectures.

**Track A** — Register `find_entities` with HA's LLM Tool API. Works for: official HA Ollama integration, official HA OpenAI integration, official HA Google AI integration, and any future integration that implements the `homeassistant.helpers.llm` API. Requires the user to select "Entity Resolver" in their conversation agent's options once.

**Track B** — Provide a ready-made function definition for Extended OpenAI Conversation (EOCA) pointing at a local Ollama backend. The user pastes a JSON snippet into EOCA's configuration once. Requires an Ollama model that supports tool/function calling (`qwen2.5`, `llama3.1`, `llama3.2`, `mistral-nemo`, etc.).

### Files to create

- `custom_components/entity_resolver/ha/llm_tool.py`
- `custom_components/entity_resolver/tests/test_llm_tool.py`
- `custom_components/entity_resolver/docs/eoca_function.json`

### File to replace

- `custom_components/entity_resolver/__init__.py`

### 9.1 — `ha/llm_tool.py` (Track A)

**Note on HA version compatibility:** The `homeassistant.helpers.llm` API was introduced in 2024.6 and has been refined through 2025.x. The code below targets 2024.6+. Before coding, verify the exact `llm.API`, `llm.Tool`, `llm.ToolInput`, `llm.LLMContext`, and `llm.APIInstance` signatures against the HA version in the deployment environment. The `FindEntitiesTool` class is the substantive part and should not need changes; `_EntityResolverLLMApi` and `async_register_llm_tool` may need minor adjustments.

```python
"""HA LLM Tool API integration (Track A)."""
from __future__ import annotations

import logging
from typing import Any

import voluptuous as vol
from homeassistant.core import HomeAssistant
from homeassistant.helpers import llm

from ..const import DOMAIN
from ..core.types import ResolveRequest

_LOGGER = logging.getLogger(__name__)


class FindEntitiesTool(llm.Tool):
    """Tool the LLM invokes to find entities by natural language description."""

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
        self,
        hass: HomeAssistant,
        tool_input: llm.ToolInput,
        llm_context: llm.LLMContext,
    ) -> dict[str, Any]:
        args = tool_input.tool_args
        entry_data = next(iter(hass.data.get(DOMAIN, {}).values()), None)
        if not entry_data:
            return {"error": "entity_resolver not configured"}
        if not entry_data["indexer"].is_ready:
            return {"error": "Index is still building — try again in a moment"}

        resolver = entry_data["resolver"]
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


class _EntityResolverLLMApi(llm.API):
    """LLM API exposing the find_entities tool."""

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


def async_register_llm_tool(hass: HomeAssistant) -> None:
    """Register the Entity Resolver LLM API.

    Returns the unsubscribe callable from llm.async_register_api.
    Store it in hass.data and call it on unload.
    """
    tool = FindEntitiesTool(hass)
    api = _EntityResolverLLMApi(hass, [tool])
    return llm.async_register_api(hass, api)
```

### 9.2 — `docs/eoca_function.json` (Track B)

**Why this file exists:** Extended OpenAI Conversation uses its own function-calling mechanism and does not see tools registered via HA's LLM Tool API. This file is a ready-made function definition that EOCA users paste into their configuration. It instructs the LLM to call the Phase 8 REST endpoint to find entities.

**Prerequisite:** The Ollama model configured in EOCA must support tool/function calling. Confirmed working models: `qwen2.5:14b`, `qwen2.5:7b`, `llama3.1:8b`, `llama3.2:3b`, `mistral-nemo`. If the model does not support tool use, the LLM will silently ignore the function definition.

**How to use:**
1. In HA: Settings → Integrations → Extended OpenAI Conversation → Configure.
2. Find the "Functions" or "Custom functions" field.
3. Paste the contents of this file.
4. Replace `YOUR_LONG_LIVED_ACCESS_TOKEN` with a token from your HA profile.
5. Adjust the `resource` URL if your HA is not at `homeassistant.local:8123`.

```json
[
  {
    "spec": {
      "name": "find_entities",
      "description": "Find Home Assistant entities matching a natural language description. Use this when the user refers to devices or areas by description rather than exact entity ID. Returns matching entity_ids with current state and suggested service calls.",
      "parameters": {
        "type": "object",
        "properties": {
          "query": {
            "type": "string",
            "description": "Natural language description, e.g. 'office lights' or 'bedroom thermostat'"
          },
          "domain": {
            "type": "string",
            "description": "Optional: restrict to a domain (light, switch, sensor, climate, lock, cover, etc.)"
          },
          "area": {
            "type": "string",
            "description": "Optional: restrict to a specific area or room"
          },
          "top_k": {
            "type": "integer",
            "description": "Maximum number of matches to return (default 5)"
          }
        },
        "required": ["query"]
      }
    },
    "function": {
      "type": "rest",
      "resource": "http://homeassistant.local:8123/api/entity_resolver/resolve",
      "method": "POST",
      "headers": {
        "Authorization": "Bearer YOUR_LONG_LIVED_ACCESS_TOKEN",
        "Content-Type": "application/json"
      },
      "payload": "{\"query\": \"{{ query }}\", \"top_k\": {{ top_k | default(5) }}{% if domain is defined %}, \"domain\": \"{{ domain }}\"{% endif %}{% if area is defined %}, \"area\": \"{{ area }}\"{% endif %}"
    }
  }
]
```

### 9.3 — `__init__.py` (Phase 9 — final version)

**Changes:** LLM API registered on setup; unsubscribe callable stored and called on unload.

```python
"""Entity Resolver integration for Home Assistant."""
from __future__ import annotations

import logging
from datetime import timedelta
from typing import Callable

from homeassistant.config_entries import ConfigEntry
from homeassistant.core import HomeAssistant

from .const import (
    CONF_EMBED_MODEL, CONF_OLLAMA_URL, CONF_REFRESH_MINUTES,
    DEFAULT_EMBED_MODEL, DEFAULT_OLLAMA_URL, DEFAULT_REFRESH_MINUTES, DOMAIN,
)
from .core.embeddings import OllamaEmbedder
from .core.resolver import Resolver
from .ha.indexer import Indexer
from .ha.llm_tool import async_register_llm_tool
from .ha.rest import async_register_rest
from .ha.service import async_register_services, async_unregister_services

_LOGGER = logging.getLogger(__name__)

_rest_registered = False


async def async_setup_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Set up entity_resolver from a config entry."""
    global _rest_registered  # noqa: PLW0603

    cfg = entry.data
    embedder = OllamaEmbedder(
        base_url=cfg.get(CONF_OLLAMA_URL, DEFAULT_OLLAMA_URL),
        model=cfg.get(CONF_EMBED_MODEL, DEFAULT_EMBED_MODEL),
    )
    refresh = timedelta(minutes=cfg.get(CONF_REFRESH_MINUTES, DEFAULT_REFRESH_MINUTES))
    indexer = Indexer(hass=hass, embedder=embedder, refresh_interval=refresh)
    resolver = Resolver(embedder=embedder, index=indexer.index)

    unregister_llm = async_register_llm_tool(hass)

    hass.data.setdefault(DOMAIN, {})
    hass.data[DOMAIN][entry.entry_id] = {
        "embedder": embedder,
        "indexer": indexer,
        "resolver": resolver,
        "unregister_llm": unregister_llm,
    }

    hass.async_create_task(indexer.async_start())
    await async_register_services(hass)

    if not _rest_registered:
        async_register_rest(hass)
        _rest_registered = True

    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    data = hass.data.get(DOMAIN, {}).pop(entry.entry_id, None)
    if data:
        if indexer := data.get("indexer"):
            indexer.async_stop()
        if unregister_llm := data.get("unregister_llm"):
            if callable(unregister_llm):
                unregister_llm()
    async_unregister_services(hass)
    return True
```

**Note on `unregister_llm`:** `llm.async_register_api` may return `None` rather than a callable depending on the HA version. The `if callable(unregister_llm)` guard handles both cases. If it returns `None`, consult the HA developer docs for the correct removal function (likely `llm.async_remove_api(hass, f"{DOMAIN}.api")`).

### 9.4 — `tests/test_llm_tool.py`

```python
"""Tests for ha/llm_tool.py."""
from __future__ import annotations

import pytest
import voluptuous as vol

from custom_components.entity_resolver.ha.llm_tool import FindEntitiesTool


def test_tool_name_and_description():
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

### Phase 9 acceptance criteria

**Track A:**
- Files exist. All Phase 1–9 tests pass.
- HA log shows LLM API registering on startup.
- In your official Ollama/OpenAI/etc. conversation agent options, "Entity Resolver" appears as a selectable LLM API.
- After selecting it, asking "what lights are on in the office?" routes through `find_entities`.

**Track B:**
- `docs/eoca_function.json` exists.
- After pasting into EOCA config, asking "what lights are on?" causes EOCA to call the REST endpoint (visible in HA logs at DEBUG level).
- Confirmed working with tool-capable Ollama models only.

### STOP — End of Phase 9

---

## PHASE 10 — Hardening

### Required for production

These must be complete before calling the integration production-ready.

**1. Graceful degradation when Ollama is unreachable at startup.**

Currently: if Ollama is down when the initial build runs, the indexer logs an exception and `is_ready` stays `False` forever (until the next timer tick). With a 30-minute default interval that means 30 minutes of unavailability.

Fix: in `Indexer.async_rebuild`, on failure, schedule a retry at a shorter interval (e.g., 2 minutes) using `async_call_later`. Resume normal interval after first success. Log a clear message including the `ollama pull nomic-embed-text` hint if the health check indicates the model is missing.

**2. Parallel embedding for large installs.**

Current sequential embedding: 1500 entities × ~50ms = ~75 seconds per rebuild. This blocks the executor pool.

Fix: in `_embed_all`, use `concurrent.futures.ThreadPoolExecutor` with a cap of 4 workers. Wrap in a semaphore so Ollama is not overwhelmed. This brings rebuild time to ~20 seconds for 1500 entities.

**3. README.**

Must cover:
- Installation (HACS or manual)
- Prerequisites (Ollama running, `nomic-embed-text` pulled)
- Configuration (URL, model, refresh interval)
- Usage via service call (with example YAML)
- Usage via REST endpoint (with example curl)
- Track A setup: selecting Entity Resolver API in conversation agent options
- Track B setup: EOCA function paste with note on model requirements
- Troubleshooting: Ollama unreachable, empty results, model missing

### Nice to have (post-production)

**4. Index persistence.**

Save the index to `.storage/entity_resolver_index.json` after each successful rebuild. Restore on startup before the background build completes so the window of `is_ready = False` is eliminated for restarts. Implement with a hash of `(friendly_name, area)` per entity so unchanged entities reuse cached vectors.

**5. HACS compatibility.**

Add `hacs.json`:
```json
{
  "name": "Entity Resolver",
  "content_in_root": false,
  "zip_release": false,
  "filename": "entity_resolver.zip"
}
```

Add a GitHub Actions workflow running `pytest` on push.

**6. Sensor entity.**

Expose `sensor.entity_resolver_index_size` with `state = len(index)` and `last_built` attribute. Makes index status visible in the HA dashboard without reading logs.

### Phase 10 acceptance criteria

**Required:**
- HA starts, Ollama is unreachable: no crash, log shows retry schedule, integration keeps working.
- Ollama becomes available: next retry succeeds, index builds, `is_ready` becomes `True`.
- Rebuild with one entity embedding failing: index builds successfully minus that one entity.
- Full rebuild of a representative entity count completes in under 30 seconds.
- README exists and is accurate.

**Nice to have (if implemented):**
- HA restart with persisted index: service is immediately available.
- HACS install works from a GitHub release.

### STOP — End of Phase 10

---

# Section 4: General Rules

1. Read the full phase spec before writing any code.
2. Do not modify code from an earlier phase unless the current phase explicitly says to.
3. Do not add features not in the spec.
4. Run all tests before declaring a phase complete: `pytest -v`
5. Preserve docstrings and comments.
6. `from __future__ import annotations` at the top of every Python file.
7. Use absolute imports (`custom_components.entity_resolver...`) in tests; relative imports (`.types`, `..core`) inside the package.
8. All type hints use modern syntax: `X | None`, `list[X]`, `dict[K, V]`, `tuple[X, ...]`.
9. When asked to "do phase N," do only phase N. Run tests. Report results. Stop.
10. If a spec is ambiguous, ask before coding.
11. Commit per phase. Each commit is a clean checkpoint.

---

# Section 5: Quick Reference

| Phase | Adds | Demoable outcome |
|-------|------|-----------------|
| 0 | pyproject.toml, requirements-dev.txt | pytest runs |
| 1 | types.py, embeddings.py | embed text, get vector |
| 2 | index.py | search hand-built index |
| 3 | intent.py, actions.py | infer intent, suggest actions |
| 4 | resolver.py | end-to-end query → ranked entities |
| 5 | manifest, config flow, const | HA loads integration |
| 6 | indexer.py | index builds from HA state |
| 7 | service.py, services.yaml | call from Developer Tools |
| 8 | rest.py | external HTTP callers work |
| 9 | llm_tool.py + eoca_function.json | Assist (Track A) and EOCA (Track B) |
| 10 | hardening, docs | production-ready |

**End of document.**
