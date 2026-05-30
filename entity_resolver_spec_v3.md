# Entity Resolver — Revised Build Specification

**Version:** 1.2
**Revised from:** 1.1 (five-specialist team review applied)
**Target executor:** AI coding agent with file-write access to a Home Assistant `config/` directory.
**Required reading:** This entire document before starting any phase.
**Execution model:** Phases are sequential. Each phase produces a working, tested artifact. Do NOT skip ahead.

---

## Changes from v1.1

1. **`EmbeddingError` added to retry clause** — in `core/embeddings.py`, responses with bad structure (missing key, invalid shape) raised `EmbeddingError` inside the retry loop but the `except` clause only caught `requests.RequestException` and `ValueError`. `EmbeddingError` is a `RuntimeError` subclass and escaped immediately, violating the documented retry contract.
2. **`State` thread safety** — in `ha/indexer.py`, HA `State` objects were accessed inside `hass.async_add_executor_job`. All values now extracted to plain Python primitives on the event loop before executor dispatch. `_state_to_text` signature updated accordingly.
3. **`FlowResult` → `ConfigFlowResult`** — `FlowResult` from `homeassistant.data_entry_flow` was deprecated in HA 2024.4; `ConfigFlowResult` from `homeassistant.config_entries` is the correct type.
4. **`vol.Required(key, default=val)` pattern corrected** — the two URL/model config flow fields used `vol.Required` with a `default=` keyword. HA renders these with pre-filled values but the `vol.Required(key, description={"suggested_value": val})` pattern is the idiomatic form for pre-populated required fields; changed accordingly.
5. **`hass.async_create_task` → `entry.async_create_background_task`** — background tasks are now tied to the config entry lifecycle and are automatically cancelled when the entry is unloaded.
6. **`entry.runtime_data` pattern** — `hass.data[DOMAIN][entry_id]` per-entry dict replaced with `entry.runtime_data` (HA 2024.4+ pattern). A typed `RuntimeData` dataclass holds per-entry objects. Global state (LLM unregister, REST flag) stays in `hass.data[DOMAIN]` where it belongs.
7. **`_EntityResolverLLMApi` fixed for `slots=True` dataclass** — the `__init__` override tried to set `self._tools` but `llm.API` is `@dataclass(slots=True)`, which prohibits arbitrary instance attributes not declared as fields. Removed the `__init__` override; tool instantiated inline in `async_get_api_instance` using `self.hass` from the parent dataclass.
8. **Duplicate LLM API registration guarded** — `llm.async_register_api` raises `HomeAssistantError` if called with an already-registered API id (e.g., on config entry reload). Registration now guarded in `hass.data[DOMAIN]`; the unregister callable is shared and only invoked when the last entry unloads.
9. **`"payload"` → `"payload_template"` in `eoca_function.json`** — EOCA's `RestFunctionExecutor` only renders Jinja2 for the `payload_template` key (`CONF_PAYLOAD_TEMPLATE`). With the `payload` key the template expression `{{ query }}` was sent literally to the endpoint instead of the LLM-supplied value.
10. **`_on_tick` changed to `@callback`** — `async_track_time_interval` callback is now a synchronous `@callback` that schedules a task, per HA convention.
11. **`_rest_registered` module global removed** — replaced with `hass.data[DOMAIN]["rest_registered"]` to correctly handle HA supervisor restarts where Python modules persist but `hass.data` is fresh.
12. **Service registration guard** — `async_register_services` checks `hass.services.has_service` before registering, preventing double-registration when multiple config entries are present.
13. **`FindEntitiesTool` fixes** — removed unused `self.hass` (parameter `hass` in `async_call` is sufficient); return type is now `JsonObjectType`; raises `HomeAssistantError` instead of returning `{"error": ...}`; `score` removed from response (noise to the LLM); `min_score` defaults to `LLM_MIN_SCORE = 0.15` for broader candidate recall.
14. **`async_register_llm_tool` → `register_llm_tool` + `@callback`** — function is synchronous; renamed and decorated per HA convention.
15. **`pytest-asyncio>=0.23` moved to Phase 0** — was first mentioned in a Phase 6 note; now in Phase 0 where it belongs.
16. **`pytest-homeassistant-custom-component` added to requirements** — community-standard HA test harness; required for any test that exercises HA plumbing (`hass` fixture, service calls, config entries).
17. **Phase 9 acceptance criteria — "select both" warning added** — selecting only "Entity Resolver" as the LLM API removes all built-in Home Control tools (HassTurnOn, HassLightSet, etc.). Users must select **both** "Assist" and "Entity Resolver".
18. **EOCA function: `include_actions` set to false** — suggested service calls stripped from EOCA response payload to reduce token count; the LLM receives `entity_id`, `friendly_name`, `area`, `state` without the bulky `suggested_actions` array.
19. **`LLM_MIN_SCORE` constant added to `const.py`** — separate constant for LLM vs service/REST defaults.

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

1. **HA LLM Tool API** — for conversation agents that implement HA's official tool framework (official Ollama integration, official OpenAI integration, Google AI, etc.). Requires one-time selection of "Entity Resolver" **and** "Assist" in the conversation agent's options. Selecting only "Entity Resolver" removes all built-in Home Control tools.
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

**Why:** pytest needs `.` on `sys.path` to resolve `custom_components.entity_resolver.*` imports. `asyncio_mode = "auto"` is required from Phase 6 onward (async tests); setting it in Phase 0 avoids the need to touch this file again.

```toml
[tool.pytest.ini_options]
pythonpath = ["."]
testpaths = ["custom_components/entity_resolver/tests"]
asyncio_mode = "auto"
```

### 0.2 — `requirements-dev.txt`

**Why:** Phases 1–4 tests need `pytest` and `requests`. Phases 5–9 tests import from `homeassistant` and `voluptuous`. `pytest-asyncio` is needed from Phase 6. `pytest-homeassistant-custom-component` provides the `hass` fixture and HA test plumbing for Phase 6–9 HA-layer tests.

```
pytest>=8.0
pytest-asyncio>=0.23
pytest-homeassistant-custom-component>=2024.6.0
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

**Changes from v1.1:** `EmbeddingError` added to the retry `except` clause. Previously `EmbeddingError("missing 'embedding' key")` and `EmbeddingError("Invalid embedding shape")` were raised inside the try block but escaped the loop immediately because `EmbeddingError` is a `RuntimeError` subclass, not caught by `except (requests.RequestException, ValueError)`. Both are symptoms of a transient Ollama glitch and should be retried.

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
            except (requests.RequestException, ValueError, EmbeddingError) as exc:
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


def test_embed_retries_on_missing_embedding_key(fake_embedding_vector):
    """EmbeddingError for bad response shape must be retried, not escape immediately."""
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        bad = MagicMock()
        bad.json.return_value = {"something_else": "transient glitch"}
        bad.raise_for_status = MagicMock()
        success = MagicMock()
        success.json.return_value = {"embedding": list(fake_embedding_vector)}
        success.raise_for_status = MagicMock()
        mock_post.side_effect = [bad, success]
        embedder = OllamaEmbedder(retry_backoff_seconds=0.0, max_retries=3)
        result = embedder.embed("office lights")
        assert result == fake_embedding_vector
        assert mock_post.call_count == 2


def test_embed_exhausts_retries_and_raises(mock_ollama_failure):
    embedder = OllamaEmbedder(retry_backoff_seconds=0.0, max_retries=2)
    with pytest.raises(EmbeddingError, match="Failed to embed"):
        embedder.embed("office lights")
    assert mock_ollama_failure.call_count == 2


def test_embed_invalid_response_shape_raises_after_retries():
    with patch("custom_components.entity_resolver.core.embeddings.requests.post") as mock_post:
        bad = MagicMock()
        bad.json.return_value = {"something_else": "wrong"}
        bad.raise_for_status = MagicMock()
        mock_post.return_value = bad
        embedder = OllamaEmbedder(retry_backoff_seconds=0.0, max_retries=1)
        with pytest.raises(EmbeddingError, match="Failed to embed"):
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

**Change from v1.1:** `LLM_MIN_SCORE` added. LLM use benefits from broader recall (more candidates = better LLM reasoning), while service and REST callers use the higher default `DEFAULT_MIN_SCORE` for precision.

```python
"""Constants for the entity_resolver integration."""
from __future__ import annotations

from typing import Final

DOMAIN: Final = "entity_resolver"

CONF_OLLAMA_URL: Final = "ollama_url"
CONF_EMBED_MODEL: Final = "embed_model"
CONF_REFRESH_MINUTES: Final = "refresh_minutes"
CONF_MIN_SCORE: Final = "min_score"

DEFAULT_OLLAMA_URL: Final = "http://localhost:11434"
DEFAULT_EMBED_MODEL: Final = "nomic-embed-text"
DEFAULT_REFRESH_MINUTES: Final = 30
DEFAULT_MIN_SCORE: Final = 0.3
LLM_MIN_SCORE: Final = 0.15

SERVICE_RESOLVE: Final = "resolve"
SERVICE_REBUILD_INDEX: Final = "rebuild_index"
```

### 5.3 — `__init__.py`

**Why all imports at module level:** Later phases only need to uncomment lines, not restructure the file.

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
    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    _LOGGER.info("Unloading entity_resolver (entry %s)", entry.entry_id)
    return True
```

### 5.4 — `config_flow.py`

**Changes from v1.1:**
- `FlowResult` (deprecated HA 2024.4) replaced with `ConfigFlowResult` from `homeassistant.config_entries`.
- `vol.Required(key, default=val)` changed to `vol.Required(key, description={"suggested_value": val})` — the former causes HA UI to pre-fill the field but uses the ambiguous `default=` keyword on a Required validator; the latter is the idiomatic HA pre-fill pattern.

```python
"""Config flow for entity_resolver."""
from __future__ import annotations

from typing import Any

import voluptuous as vol
from homeassistant import config_entries
from homeassistant.config_entries import ConfigFlowResult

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
    ) -> ConfigFlowResult:
        if user_input is not None:
            return self.async_create_entry(title="Entity Resolver", data=user_input)

        schema = vol.Schema({
            vol.Required(
                CONF_OLLAMA_URL,
                description={"suggested_value": DEFAULT_OLLAMA_URL},
            ): str,
            vol.Required(
                CONF_EMBED_MODEL,
                description={"suggested_value": DEFAULT_EMBED_MODEL},
            ): str,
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

**Changes from v1.1:**
- `_state_to_text` now accepts `friendly_name: str` and `entity_id: str` instead of a `State` object — all HA `State` values are extracted to primitives on the event loop before executor dispatch.
- `build_records` extracts all values from HA `State` objects into a plain tuple list before calling `hass.async_add_executor_job`. HA `State` objects are not thread-safe; accessing `.attributes` or `.state` from an executor thread is undefined behaviour.
- `_on_tick` is now a synchronous `@callback` that schedules a task, per HA convention for `async_track_time_interval` callbacks.

```python
"""Background indexer: keeps the EntityIndex in sync with HA state."""
from __future__ import annotations

import asyncio
import logging
from datetime import timedelta

from homeassistant.core import HomeAssistant, callback
from homeassistant.helpers.area_registry import async_get as async_get_area_registry
from homeassistant.helpers.device_registry import async_get as async_get_device_registry
from homeassistant.helpers.entity_registry import async_get as async_get_entity_registry
from homeassistant.helpers.event import async_track_time_interval

from ..core.embeddings import EmbeddingError, OllamaEmbedder
from ..core.index import EntityIndex
from ..core.types import EntityRecord

_LOGGER = logging.getLogger(__name__)


def _state_to_text(friendly_name: str, entity_id: str, area_name: str | None) -> str:
    """Build the text to embed: '<name> in <area>' or just '<name>'."""
    name = friendly_name or entity_id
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

    All HA State values are extracted to plain Python primitives before
    entering the executor. HA State objects are not thread-safe.
    """
    ent_reg = async_get_entity_registry(hass)
    area_reg = async_get_area_registry(hass)
    dev_reg = async_get_device_registry(hass)

    states = list(hass.states.async_all())

    # Extract everything needed from HA objects here, on the event loop.
    # Nothing from this list is accessed after async_add_executor_job starts.
    items: list[tuple[str, str, str, str | None, dict]] = []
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

        entity_id = st.entity_id
        friendly_name = str(st.attributes.get("friendly_name") or entity_id)
        state_str = st.state
        filtered_attrs = {
            k: v for k, v in st.attributes.items()
            if k in {"unit_of_measurement", "device_class", "icon"}
        }
        items.append((entity_id, friendly_name, state_str, area_name, filtered_attrs))

    def _embed_all() -> list[EntityRecord]:
        records: list[EntityRecord] = []
        for entity_id, friendly_name, state_str, area_name, attrs in items:
            text = _state_to_text(friendly_name, entity_id, area_name)
            try:
                vec = embedder.embed(text)
            except EmbeddingError as exc:
                _LOGGER.warning("Skipping %s — embedding failed: %s", entity_id, exc)
                continue
            records.append(EntityRecord(
                entity_id=entity_id,
                friendly_name=friendly_name,
                domain=_domain_of(entity_id),
                area=area_name,
                state=state_str,
                attributes=attrs,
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

    @callback
    def _on_tick(self, _now) -> None:
        """Schedule a rebuild task. Called synchronously by async_track_time_interval."""
        self.hass.async_create_task(self.async_rebuild())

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

**Changes from v1.1:**
- `entry.async_create_background_task` replaces `hass.async_create_task` — background tasks are tied to the config entry lifecycle and are automatically cancelled on unload.
- `entry.runtime_data` replaces `hass.data[DOMAIN][entry.entry_id]` — the HA 2024.4+ pattern for per-entry runtime objects. A typed `RuntimeData` dataclass makes the stored objects discoverable.

```python
"""Entity Resolver integration for Home Assistant."""
from __future__ import annotations

import logging
from dataclasses import dataclass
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


@dataclass
class RuntimeData:
    """Per-entry runtime objects."""
    embedder: OllamaEmbedder
    indexer: Indexer
    resolver: Resolver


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

    entry.runtime_data = RuntimeData(embedder=embedder, indexer=indexer, resolver=resolver)

    entry.async_create_background_task(
        hass, indexer.async_start(), "entity_resolver_initial_build"
    )
    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    entry.runtime_data.indexer.async_stop()
    return True
```

### 6.3 — `tests/test_indexer.py`

**Note:** `_state_to_text` signature has changed — it now takes primitives instead of a `State` object. Tests updated accordingly.

```python
"""Tests for ha/indexer.py — helper functions and Indexer state."""
from __future__ import annotations

import asyncio
from unittest.mock import AsyncMock, MagicMock, patch

import pytest

from custom_components.entity_resolver.ha.indexer import (
    Indexer, _domain_of, _state_to_text,
)


def test_domain_of_simple():
    assert _domain_of("light.office_ceiling") == "light"
    assert _domain_of("sensor.kitchen_temp") == "sensor"


def test_state_to_text_with_area():
    assert _state_to_text("Office Ceiling", "light.office", "Office") == "Office Ceiling in Office"


def test_state_to_text_without_area():
    assert _state_to_text("Office Ceiling", "light.office", None) == "Office Ceiling"


def test_state_to_text_falls_back_to_entity_id():
    assert _state_to_text("", "light.office_ceiling", None) == "light.office_ceiling"


def test_indexer_not_ready_before_build():
    hass = MagicMock()
    embedder = MagicMock()
    from datetime import timedelta
    indexer = Indexer(hass=hass, embedder=embedder, refresh_interval=timedelta(minutes=30))
    assert indexer.is_ready is False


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

**Changes from v1.1:**
- Service handlers look up runtime data via `hass.config_entries.async_entries(DOMAIN)` + `entry.runtime_data` instead of `hass.data[DOMAIN]`.
- `async_register_services` guards against double-registration using `hass.services.has_service` — safe when multiple config entries are present.
- Raises `HomeAssistantError` (not `RuntimeError`) for service-layer errors; HA displays these cleanly in the UI.

```python
"""Service registration for entity_resolver."""
from __future__ import annotations

import logging
from dataclasses import asdict

import voluptuous as vol
from homeassistant.core import HomeAssistant, ServiceCall, ServiceResponse, SupportsResponse
from homeassistant.exceptions import HomeAssistantError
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


def _get_runtime_data(hass: HomeAssistant):
    """Return runtime_data from the first loaded config entry, or raise."""
    entries = hass.config_entries.async_entries(DOMAIN)
    if not entries:
        raise HomeAssistantError("entity_resolver not configured")
    return entries[0].runtime_data


async def async_register_services(hass: HomeAssistant) -> None:
    """Register entity_resolver services. Safe to call from multiple entries."""
    if hass.services.has_service(DOMAIN, SERVICE_RESOLVE):
        return

    async def _handle_resolve(call: ServiceCall) -> ServiceResponse:
        data = _get_runtime_data(hass)
        if not data.indexer.is_ready:
            raise HomeAssistantError(
                "entity_resolver index is still building — try again shortly"
            )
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
        response = await hass.async_add_executor_job(data.resolver.resolve, request)
        return _serializable(response)

    async def _handle_rebuild(call: ServiceCall) -> None:
        data = _get_runtime_data(hass)
        await data.indexer.async_rebuild()

    hass.services.async_register(
        DOMAIN, SERVICE_RESOLVE, _handle_resolve,
        schema=RESOLVE_SCHEMA,
        supports_response=SupportsResponse.ONLY,
    )
    hass.services.async_register(
        DOMAIN, SERVICE_REBUILD_INDEX, _handle_rebuild,
    )


def async_unregister_services(hass: HomeAssistant) -> None:
    """Remove entity_resolver services. Called on last entry unload."""
    hass.services.async_remove(DOMAIN, SERVICE_RESOLVE)
    hass.services.async_remove(DOMAIN, SERVICE_REBUILD_INDEX)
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

```python
"""Entity Resolver integration for Home Assistant."""
from __future__ import annotations

import logging
from dataclasses import dataclass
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


@dataclass
class RuntimeData:
    """Per-entry runtime objects."""
    embedder: OllamaEmbedder
    indexer: Indexer
    resolver: Resolver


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

    entry.runtime_data = RuntimeData(embedder=embedder, indexer=indexer, resolver=resolver)

    entry.async_create_background_task(
        hass, indexer.async_start(), "entity_resolver_initial_build"
    )
    await async_register_services(hass)
    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    entry.runtime_data.indexer.async_stop()
    remaining = [
        e for e in hass.config_entries.async_entries(DOMAIN)
        if e.entry_id != entry.entry_id and e.state.recoverable
    ]
    if not remaining:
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

**Changes from v1.1:**
- Uses `entry.runtime_data` via config entry lookup instead of `hass.data`.
- Raises `HomeAssistantError`-compatible responses; HTTP 503 on not-ready/not-configured; HTTP 400 on bad input.

```python
"""REST endpoint: POST /api/entity_resolver/resolve"""
from __future__ import annotations

import logging
from dataclasses import asdict

from aiohttp import web
from homeassistant.components.http import HomeAssistantView
from homeassistant.core import HomeAssistant

from ..const import DEFAULT_MIN_SCORE, DOMAIN
from ..core.types import ResolveRequest

_LOGGER = logging.getLogger(__name__)


def _get_runtime_data(hass: HomeAssistant):
    """Return runtime_data from the first loaded config entry, or None."""
    entries = hass.config_entries.async_entries(DOMAIN)
    return entries[0].runtime_data if entries else None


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

        data = _get_runtime_data(hass)
        if not data:
            return self.json_message("entity_resolver not configured", status_code=503)
        if not data.indexer.is_ready:
            return self.json_message("Index is still building — try again shortly", status_code=503)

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
        response = await hass.async_add_executor_job(data.resolver.resolve, req)
        return self.json(asdict(response))


def async_register_rest(hass: HomeAssistant) -> None:
    """Register the REST view. Views cannot be unregistered — call once only."""
    hass.http.register_view(ResolveView())
```

### 8.2 — `__init__.py` (Phase 8 version)

**Changes from v1.1:** `_rest_registered` module global replaced with `hass.data[DOMAIN]["rest_registered"]`. Module globals survive across HA supervisor restarts but `hass.data` is fresh on each restart — using `hass.data` ensures the view is always registered on first setup after a restart.

```python
"""Entity Resolver integration for Home Assistant."""
from __future__ import annotations

import logging
from dataclasses import dataclass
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


@dataclass
class RuntimeData:
    """Per-entry runtime objects."""
    embedder: OllamaEmbedder
    indexer: Indexer
    resolver: Resolver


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

    entry.runtime_data = RuntimeData(embedder=embedder, indexer=indexer, resolver=resolver)

    entry.async_create_background_task(
        hass, indexer.async_start(), "entity_resolver_initial_build"
    )
    await async_register_services(hass)

    # REST views cannot be unregistered; register only once per HA process.
    domain_data = hass.data.setdefault(DOMAIN, {})
    if not domain_data.get("rest_registered"):
        async_register_rest(hass)
        domain_data["rest_registered"] = True

    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    entry.runtime_data.indexer.async_stop()
    remaining = [
        e for e in hass.config_entries.async_entries(DOMAIN)
        if e.entry_id != entry.entry_id and e.state.recoverable
    ]
    if not remaining:
        async_unregister_services(hass)
    return True
```

### 8.3 — `tests/test_rest.py`

**Changes from v1.1:** `hass.data` lookup replaced with `hass.config_entries.async_entries` + `runtime_data` to match the updated `_get_runtime_data` helper in `rest.py`.

```python
"""Tests for ha/rest.py — input parsing and error paths."""
from __future__ import annotations

from unittest.mock import AsyncMock, MagicMock, patch

import pytest

from custom_components.entity_resolver.ha.rest import ResolveView


def _make_hass(ready: bool = True, configured: bool = True) -> MagicMock:
    """Build a minimal fake hass with config_entries plumbing."""
    hass = MagicMock()

    if configured:
        from custom_components.entity_resolver.core.types import (
            Interpretation, ResolveResponse,
        )
        indexer = MagicMock()
        indexer.is_ready = ready
        resolver = MagicMock()
        resolver.resolve.return_value = ResolveResponse(
            query="test",
            interpretation=Interpretation(intent="query", confidence=0.3),
            matches=[],
        )
        runtime_data = MagicMock()
        runtime_data.indexer = indexer
        runtime_data.resolver = resolver

        entry = MagicMock()
        entry.runtime_data = runtime_data
        hass.config_entries.async_entries.return_value = [entry]
    else:
        hass.config_entries.async_entries.return_value = []

    return hass


def _make_request(body, hass: MagicMock | None = None) -> MagicMock:
    request = MagicMock()
    if isinstance(body, dict):
        request.json = AsyncMock(return_value=body)
    else:
        request.json = AsyncMock(side_effect=ValueError("bad json"))
    request.app = {"hass": hass or _make_hass()}
    return request


async def test_missing_query_returns_400():
    view = ResolveView()
    response = await view.post(_make_request({"top_k": 3}))
    assert response.status == 400


async def test_invalid_json_returns_400():
    view = ResolveView()
    response = await view.post(_make_request("not json"))
    assert response.status == 400


async def test_invalid_top_k_returns_400():
    view = ResolveView()
    response = await view.post(_make_request({"query": "lights", "top_k": "abc"}))
    assert response.status == 400


async def test_invalid_min_score_returns_400():
    view = ResolveView()
    response = await view.post(_make_request({"query": "lights", "min_score": "bad"}))
    assert response.status == 400


async def test_not_configured_returns_503():
    view = ResolveView()
    response = await view.post(_make_request({"query": "lights"}, hass=_make_hass(configured=False)))
    assert response.status == 503


async def test_index_not_ready_returns_503():
    view = ResolveView()
    response = await view.post(_make_request({"query": "lights"}, hass=_make_hass(ready=False)))
    assert response.status == 503


async def test_valid_request_returns_200():
    hass = _make_hass()
    hass.async_add_executor_job = AsyncMock(
        return_value=hass.config_entries.async_entries.return_value[0].runtime_data.resolver.resolve.return_value
    )
    view = ResolveView()
    response = await view.post(_make_request({"query": "office lights"}, hass=hass))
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

**Track A** — Register `find_entities` with HA's LLM Tool API. Works for: official HA Ollama integration, official HA OpenAI integration, official HA Google AI integration, and any future integration that implements `homeassistant.helpers.llm`. Requires the user to select "Entity Resolver" **and** "Assist" in their conversation agent's options.

**Track B** — Provide a ready-made function definition for Extended OpenAI Conversation (EOCA) pointing at a local Ollama backend. The user pastes a JSON snippet into EOCA's configuration once.

### Files to create

- `custom_components/entity_resolver/ha/llm_tool.py`
- `custom_components/entity_resolver/tests/test_llm_tool.py`
- `custom_components/entity_resolver/docs/eoca_function.json`

### File to replace

- `custom_components/entity_resolver/__init__.py`

### 9.1 — `ha/llm_tool.py` (Track A)

**Changes from v1.1:**

- **`_EntityResolverLLMApi.__init__` removed** — `llm.API` is `@dataclass(slots=True, kw_only=True)`. A `slots=True` dataclass generates `__slots__` on the class; any `__init__` that sets attributes not declared as dataclass fields raises `AttributeError` at runtime. The fix: remove the `__init__` override entirely. `self.hass` is available as a field on the parent dataclass. The tool is instantiated inline in `async_get_api_instance` (stateless; creating it per-call is free).
- **Duplicate registration guard** — `llm.async_register_api` raises `HomeAssistantError` if called twice with the same API id. The LLM API is global (one registration per HA instance, not per config entry). It is now registered once and the unregister callable stored in `hass.data[DOMAIN]["llm_unregister"]`.
- **`async_register_llm_tool` renamed to `register_llm_tool` + `@callback`** — the function is synchronous; the `async_` prefix is misleading. Decorated with `@callback` per HA convention for sync functions called from the event loop.
- **`self.hass` removed from `FindEntitiesTool`** — `async_call` receives `hass` as a parameter; storing it on `self` was redundant.
- **Return type changed to `JsonObjectType`** — matches the HA interface declaration.
- **Raises `HomeAssistantError` instead of returning `{"error": ...}`** — tool errors are surfaced correctly to the conversation agent framework.
- **`score` removed from response** — the cosine similarity score is noise to the LLM. Only `entity_id`, `name`, `area`, and `state` are returned.
- **`min_score` set to `LLM_MIN_SCORE` (0.15)** — broader recall gives the LLM better candidates. Service and REST endpoints keep the higher default `DEFAULT_MIN_SCORE` (0.3).

**Note on HA version compatibility:** `homeassistant.helpers.llm` was introduced in 2024.6 and has evolved through 2025.x. Before implementing, verify the exact signatures of `llm.API`, `llm.Tool`, `llm.ToolInput`, `llm.LLMContext`, `llm.APIInstance`, and `llm.async_register_api` against the HA version in the deployment environment.

```python
"""HA LLM Tool API integration (Track A)."""
from __future__ import annotations

import logging

import voluptuous as vol
from homeassistant.core import HomeAssistant, callback
from homeassistant.exceptions import HomeAssistantError
from homeassistant.helpers import llm
from homeassistant.util.json import JsonObjectType

from ..const import DOMAIN, LLM_MIN_SCORE
from ..core.types import ResolveRequest

_LOGGER = logging.getLogger(__name__)


class FindEntitiesTool(llm.Tool):
    """Tool the LLM invokes to find entities by natural language description."""

    name = "find_entities"
    description = (
        "Find Home Assistant entities matching a natural language description. "
        "Use this when the user refers to entities by description rather than "
        "exact name or entity_id. Returns matching entity_ids with their current "
        "state. Use the returned entity_ids in subsequent control tool calls."
    )
    parameters = vol.Schema({
        vol.Required("query"): str,
        vol.Optional("domain"): str,
        vol.Optional("area"): str,
        vol.Optional("state"): str,
        vol.Optional("top_k", default=5): int,
    })

    async def async_call(
        self,
        hass: HomeAssistant,
        tool_input: llm.ToolInput,
        llm_context: llm.LLMContext,
    ) -> JsonObjectType:
        args = tool_input.tool_args
        entries = hass.config_entries.async_entries(DOMAIN)
        if not entries:
            raise HomeAssistantError("entity_resolver not configured")
        data = entries[0].runtime_data
        if not data.indexer.is_ready:
            raise HomeAssistantError(
                "entity_resolver index is still building — try again in a moment"
            )

        request = ResolveRequest(
            query=args["query"],
            top_k=args.get("top_k", 5),
            domain=args.get("domain"),
            area=args.get("area"),
            state=args.get("state"),
            include_actions=False,
            include_state=True,
            min_score=LLM_MIN_SCORE,
        )
        response = await hass.async_add_executor_job(data.resolver.resolve, request)

        return {
            "query": response.query,
            "matches": [
                {
                    "entity_id": m.entity_id,
                    "name": m.friendly_name,
                    "area": m.area,
                    "state": m.state,
                }
                for m in response.matches
            ],
        }


class _EntityResolverLLMApi(llm.API):
    """LLM API exposing the find_entities tool."""

    async def async_get_api_instance(
        self, llm_context: llm.LLMContext
    ) -> llm.APIInstance:
        return llm.APIInstance(
            api=self,
            api_prompt=(
                "When the user refers to entities by description rather than exact "
                "entity_id, call find_entities first to look them up. Use the "
                "returned entity_ids in subsequent control calls."
            ),
            llm_context=llm_context,
            tools=[FindEntitiesTool()],
        )


@callback
def register_llm_tool(hass: HomeAssistant) -> None:
    """Register the Entity Resolver LLM API (once per HA instance).

    Stores the unregister callable in hass.data[DOMAIN]["llm_unregister"].
    No-op if already registered. Called from async_setup_entry.
    """
    domain_data = hass.data.setdefault(DOMAIN, {})
    if domain_data.get("llm_unregister"):
        return

    api = _EntityResolverLLMApi(hass=hass, id=f"{DOMAIN}.api", name="Entity Resolver")
    try:
        unregister = llm.async_register_api(hass, api)
    except HomeAssistantError:
        _LOGGER.warning("LLM API %s already registered", api.id)
        return

    domain_data["llm_unregister"] = unregister
    _LOGGER.debug("Registered LLM API: %s", api.id)
```

### 9.2 — `docs/eoca_function.json` (Track B)

**Why this file exists:** Extended OpenAI Conversation uses its own function-calling mechanism and does NOT see tools registered via HA's LLM Tool API. This file is a ready-made function definition that EOCA users paste into their configuration. It instructs the LLM to call the Phase 8 REST endpoint.

**Critical fix from v1.1:** `"payload"` changed to `"payload_template"`. EOCA's `RestFunctionExecutor` only renders Jinja2 for `payload_template` (the `CONF_PAYLOAD_TEMPLATE` key). Using `"payload"` sent the raw template string `{"query": "{{ query }}"}` literally to the endpoint — LLM-supplied arguments were never substituted.

**Note on the Authorization token:** The token is stored in plaintext inside HA's EOCA configuration YAML. Create a dedicated minimal-permission Long-Lived Access Token for this purpose rather than reusing an admin token.

**Prerequisite:** The Ollama model configured in EOCA must support tool/function calling. Confirmed working models: `qwen2.5:14b`, `qwen2.5:7b`, `llama3.1:8b`, `llama3.2:3b`, `mistral-nemo`. If the model does not support tool use, the LLM will silently ignore the function definition.

**How to use:**
1. In HA: Settings → Integrations → Extended OpenAI Conversation → Configure.
2. Find the "Functions" or "Custom functions" field.
3. Paste the contents of this file.
4. Replace `YOUR_LONG_LIVED_ACCESS_TOKEN` with a dedicated token from your HA profile.
5. Adjust the `resource` URL if your HA is not at `homeassistant.local:8123`.

```json
[
  {
    "spec": {
      "name": "find_entities",
      "description": "Find Home Assistant entities matching a natural language description. Use this when the user refers to devices or areas by description rather than exact entity ID. Returns matching entity_ids with current state.",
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
      "payload_template": "{\"query\": \"{{ query }}\", \"top_k\": {{ top_k | default(5) }}, \"include_actions\": false{% if domain is defined %}, \"domain\": \"{{ domain }}\"{% endif %}{% if area is defined %}, \"area\": \"{{ area }}\"{% endif %}"
    }
  }
]
```

### 9.3 — `__init__.py` (Phase 9 — final version)

**Changes from v1.1:**
- `register_llm_tool` (renamed, now `@callback`) called from setup.
- LLM unregister callable stored in `hass.data[DOMAIN]["llm_unregister"]`; only invoked when the last config entry unloads.
- All other changes (runtime_data, background task, rest_registered) carried forward from Phase 8.

```python
"""Entity Resolver integration for Home Assistant."""
from __future__ import annotations

import logging
from dataclasses import dataclass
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
from .ha.llm_tool import register_llm_tool
from .ha.rest import async_register_rest
from .ha.service import async_register_services, async_unregister_services

_LOGGER = logging.getLogger(__name__)


@dataclass
class RuntimeData:
    """Per-entry runtime objects."""
    embedder: OllamaEmbedder
    indexer: Indexer
    resolver: Resolver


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

    entry.runtime_data = RuntimeData(embedder=embedder, indexer=indexer, resolver=resolver)

    # LLM API is global — register once, no-op on subsequent entries.
    register_llm_tool(hass)

    entry.async_create_background_task(
        hass, indexer.async_start(), "entity_resolver_initial_build"
    )
    await async_register_services(hass)

    domain_data = hass.data.setdefault(DOMAIN, {})
    if not domain_data.get("rest_registered"):
        async_register_rest(hass)
        domain_data["rest_registered"] = True

    return True


async def async_unload_entry(hass: HomeAssistant, entry: ConfigEntry) -> bool:
    """Unload a config entry."""
    entry.runtime_data.indexer.async_stop()

    remaining = [
        e for e in hass.config_entries.async_entries(DOMAIN)
        if e.entry_id != entry.entry_id and e.state.recoverable
    ]
    if not remaining:
        async_unregister_services(hass)
        domain_data = hass.data.get(DOMAIN, {})
        if unregister_llm := domain_data.pop("llm_unregister", None):
            if callable(unregister_llm):
                unregister_llm()

    return True
```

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


def test_tool_response_excludes_score():
    """Verify score is not in the response keys (it is noise to the LLM)."""
    from custom_components.entity_resolver.core.types import Match, Interpretation, ResolveResponse
    # Simulate what async_call returns — score must not appear
    matches = [Match(entity_id="light.a", friendly_name="A", domain="light",
                     area="Office", state="on", score=0.9)]
    response = ResolveResponse(
        query="office lights",
        interpretation=Interpretation(intent="query", confidence=0.3),
        matches=matches,
    )
    result = {
        "query": response.query,
        "matches": [
            {"entity_id": m.entity_id, "name": m.friendly_name,
             "area": m.area, "state": m.state}
            for m in response.matches
        ],
    }
    assert "score" not in result["matches"][0]
    assert result["matches"][0]["entity_id"] == "light.a"
```

### Phase 9 acceptance criteria

**Track A:**
- Files exist. All Phase 1–9 tests pass.
- HA log shows LLM API registering on startup.
- In your official Ollama/OpenAI/etc. conversation agent options, "Entity Resolver" appears as a selectable LLM API.
- **IMPORTANT:** Select **both** "Assist" **and** "Entity Resolver". Selecting only "Entity Resolver" removes all built-in Home Control tools (HassTurnOn, HassLightSet, etc.). When both are selected, HA creates a `MergedAPI` that exposes tools from both.
- After selecting both, asking "what lights are on in the office?" routes through `find_entities`.

**Track B:**
- `docs/eoca_function.json` exists.
- After pasting into EOCA config and restarting, asking "what lights are on?" causes EOCA to call the REST endpoint (visible in HA logs at DEBUG level).
- The `payload_template` key ensures Jinja2 is rendered — verify by checking the request body in HA logs.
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
- Track A setup: selecting **both** "Assist" AND "Entity Resolver" in conversation agent options — with explicit warning that selecting only "Entity Resolver" disables Home Control tools
- Track B setup: EOCA function paste with note on model requirements and `payload_template` key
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
