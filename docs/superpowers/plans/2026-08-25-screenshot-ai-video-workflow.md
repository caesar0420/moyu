# Screenshot AI Video Workflow Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a Windows-local browser workspace that turns 1–3 screenshots and a Chinese viewpoint into an approved script, AI voiceover, captioned 9:16 MP4, and reusable project artifacts.

**Architecture:** A FastAPI service serves a small vanilla HTML/CSS/JS workspace. A file-backed project store keeps inputs, versioned scripts, generated audio, subtitle/timeline metadata, and exports. Pipeline services expose provider-neutral interfaces for script generation, TTS, and FFmpeg rendering; an explicit state machine blocks voice/render actions until a script version is approved.

**Tech Stack:** Python 3.11+, FastAPI, Uvicorn, Pydantic, `httpx`, `python-multipart`, Pillow, pytest, and a locally installed FFmpeg executable. The first remote adapters target OpenAI-compatible APIs, configured only through `.env` values; all core tests use fakes.

---

## Repository Map

Create the following focused units:

- `app/main.py`: FastAPI app factory and route wiring.
- `app/config.py`: typed environment configuration and provider settings.
- `app/models.py`: Pydantic request/response models and project state enum.
- `app/store.py`: file-backed project persistence and atomic JSON writes.
- `app/services/script_service.py`: script prompt construction and provider adapter contract.
- `app/services/tts_service.py`: TTS adapter contract and audio generation.
- `app/services/timeline_service.py`: deterministic screenshot timing, caption segments, and focus metadata.
- `app/services/render_service.py`: FFmpeg command construction and subprocess execution.
- `app/services/pipeline.py`: stage transitions, retries, and cache checks.
- `app/templates/index.html`: single-page workspace shell.
- `app/static/app.js`: upload, script review, approval, render controls, and status polling.
- `app/static/styles.css`: relaxed, concise tech visual system for the local tool.
- `tests/`: unit and route tests with fake providers and temporary project roots.
- `scripts/run.ps1`: Windows startup script that checks FFmpeg and starts Uvicorn.
- `.env.example`: documented configuration keys without secrets.
- `requirements.txt`: pinned runtime and test dependencies.
- `README.md`: setup, API-key configuration, FFmpeg installation, and usage walkthrough.

## Task 1: Bootstrap the Local Service

**Files:**
- Create: `requirements.txt`, `.env.example`, `app/__init__.py`, `app/config.py`, `app/main.py`, `tests/test_health.py`

- [ ] **Step 1: Write the failing health test**

```python
from fastapi.testclient import TestClient
from app.main import app


def test_health_reports_ready():
    response = TestClient(app).get("/health")
    assert response.status_code == 200
    assert response.json() == {"status": "ok"}
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `python -m pytest tests/test_health.py -q`

Expected: FAIL because `app.main` and the `/health` route do not exist.

- [ ] **Step 3: Add the minimal service and configuration**

Define `Settings` with `project_root`, `openai_api_key`, `script_model`, `tts_model`, and `ffmpeg_path`, reading `.env` and environment variables. Create a FastAPI `app` and `GET /health` returning `{"status": "ok"}`. Add runtime dependencies to `requirements.txt`: `fastapi`, `uvicorn[standard]`, `pydantic-settings`, `httpx`, `python-multipart`, `Pillow`; add test dependencies `pytest`, `pytest-asyncio`, and `httpx`.

- [ ] **Step 4: Run the test to verify it passes**

Run: `python -m pytest tests/test_health.py -q`

Expected: `1 passed`.

## Task 2: Add Project Storage and State Transitions

**Files:**
- Create: `app/models.py`, `app/store.py`, `tests/test_store.py`
- Modify: `app/config.py`

- [ ] **Step 1: Write failing tests for project creation and approval gating**

```python
from app.models import ProjectState
from app.store import ProjectStore


def test_create_project_persists_inputs(tmp_path):
    store = ProjectStore(tmp_path)
    project = store.create("观点测试", ["first.png"], "原始观点")
    loaded = store.get(project.id)
    assert loaded.title == "观点测试"
    assert loaded.state is ProjectState.DRAFT
    assert loaded.source_images == ["first.png"]


def test_only_approved_script_can_start_voice(tmp_path):
    store = ProjectStore(tmp_path)
    project = store.create("x", [], "观点")
    try:
        store.transition(project.id, ProjectState.VOICED)
    except ValueError as exc:
        assert "approved" in str(exc)
    else:
        raise AssertionError("draft project was allowed to become voiced")
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `python -m pytest tests/test_store.py -q`

Expected: FAIL because the models and store are not implemented.

- [ ] **Step 3: Implement the file-backed store**

Create `ProjectState` values `draft`, `approved`, `voiced`, `rendered`, `exported`. Store each project under `<project_root>/<project_id>/` with `project.json`, `inputs/`, `scripts/`, `audio/`, `captions/`, and `exports/`. Use atomic write-to-temporary-then-replace for JSON. `transition()` must enforce `draft -> approved -> voiced -> rendered -> exported`; allow idempotent transitions and reject skips with a message naming the required state.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `python -m pytest tests/test_store.py -q`

Expected: `2 passed`.

## Task 3: Implement Script Generation Behind a Provider Boundary

**Files:**
- Create: `app/services/script_service.py`, `tests/test_script_service.py`
- Modify: `app/models.py`, `app/config.py`

- [ ] **Step 1: Write failing tests for prompt shape and versioning**

```python
from app.services.script_service import ScriptService


class FakeScriptProvider:
    def __init__(self):
        self.prompt = None

    def generate(self, prompt: str) -> dict:
        self.prompt = prompt
        return {"title": "标题", "hook": "钩子", "segments": [{"text": "讲解"}], "ending": "结论"}


def test_script_service_preserves_technical_terms():
    provider = FakeScriptProvider()
    result = ScriptService(provider).draft("截图说明", "RAG 检索增强生成")
    assert result["title"] == "标题"
    assert "RAG" in provider.prompt


def test_script_service_returns_structured_segments():
    result = ScriptService(FakeScriptProvider()).draft("图", "观点")
    assert result["segments"][0]["text"] == "讲解"
```

- [ ] **Step 2: Run the tests to verify they fail**

Run: `python -m pytest tests/test_script_service.py -q`

Expected: FAIL because `ScriptService` does not exist.

- [ ] **Step 3: Implement the contract and OpenAI-compatible adapter**

Define `ScriptProvider.generate(prompt: str) -> dict`. Build a Chinese prompt requiring JSON with `title`, `hook`, `segments[]` (`image_index`, `text`, `focus_hint`), `ending`, and `estimated_seconds`; explicitly require preserving domain terms and adding short plain-language explanations only when useful. Validate the response with Pydantic. Implement an `OpenAIScriptProvider` using `httpx` and the configured chat/responses endpoint, with a 60-second timeout and one retry for transient 429/5xx responses. Keep provider calls out of route handlers.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `python -m pytest tests/test_script_service.py -q`

Expected: `2 passed`.

## Task 4: Add HTTP Routes for Inputs, Drafts, and Approval

**Files:**
- Create: `tests/test_projects_api.py`
- Modify: `app/main.py`, `app/models.py`, `app/store.py`, `app/services/pipeline.py`

- [ ] **Step 1: Write failing route tests**

Cover these requests with `TestClient`: `POST /api/projects` multipart upload returns a project id; `POST /api/projects/{id}/draft` returns a draft; `POST /api/projects/{id}/approve` changes state to `approved`; `POST /api/projects/{id}/voice` before approval returns HTTP 409.

- [ ] **Step 2: Run the tests to verify they fail**

Run: `python -m pytest tests/test_projects_api.py -q`

Expected: FAIL because the routes are not wired.

- [ ] **Step 3: Implement route handlers and stage orchestration**

Validate 1–3 images, accept PNG/JPEG/WebP, reject files over 20 MB each, and copy them into the project `inputs/` directory with generated safe names. Persist the original viewpoint. The draft route calls `ScriptService`, writes `scripts/v1.json`, and leaves state `draft`. The approval route records the approved script version and transitions to `approved`. The voice route checks state and returns a clear 409 response until approval exists.

- [ ] **Step 4: Run the tests to verify they pass**

Run: `python -m pytest tests/test_projects_api.py -q`

Expected: all route tests pass.

## Task 5: Build Timeline, Captions, and TTS

**Files:**
- Create: `app/services/timeline_service.py`, `app/services/tts_service.py`, `tests/test_timeline_service.py`, `tests/test_tts_service.py`
- Modify: `app/models.py`, `app/main.py`, `app/services/pipeline.py`

- [ ] **Step 1: Write failing deterministic timeline tests**

```python
from app.services.timeline_service import build_timeline


def test_timeline_assigns_non_overlapping_segments():
    timeline = build_timeline(["一", "二"], 12.0)
    assert timeline[0].start == 0
    assert timeline[0].end <= timeline[1].start
    assert timeline[-1].end == 12.0
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `python -m pytest tests/test_timeline_service.py -q`

Expected: FAIL because timeline generation is missing.

- [ ] **Step 3: Implement timeline and TTS contracts**

Use proportional text length to distribute the measured audio duration across segments, clamp each segment to at least 1.5 seconds, and normalize the final segment end to the exact audio duration. Emit `captions.srt` and `timeline.json` with `start`, `end`, `text`, `image_index`, and optional `focus_hint`. Define `TTSProvider.synthesize(text, output_path, voice, speed)`. Implement an OpenAI-compatible adapter that streams audio to a temporary file, validates a non-zero file size, and atomically moves it into `audio/vN.wav`.

- [ ] **Step 4: Add the voice route and test the approval gate**

`POST /api/projects/{id}/voice` loads the approved script, calls TTS, builds captions/timeline, stores artifacts, and transitions to `voiced`. A fake provider test must prove a draft cannot call TTS and an approved project can.

- [ ] **Step 5: Run the tests to verify they pass**

Run: `python -m pytest tests/test_timeline_service.py tests/test_tts_service.py tests/test_projects_api.py -q`

Expected: all selected tests pass.

## Task 6: Implement FFmpeg Rendering and Export

**Files:**
- Create: `app/services/render_service.py`, `tests/test_render_service.py`
- Modify: `app/main.py`, `app/services/pipeline.py`, `app/models.py`

- [ ] **Step 1: Write failing tests for command construction and cache behavior**

```python
from app.services.render_service import build_ffmpeg_command


def test_render_command_targets_vertical_h264_output():
    command = build_ffmpeg_command("timeline.json", "voice.wav", "out.mp4")
    joined = " ".join(command)
    assert "1080" in joined and "1920" in joined
    assert "libx264" in joined
```

- [ ] **Step 2: Run the test to verify it fails**

Run: `python -m pytest tests/test_render_service.py -q`

Expected: FAIL because the renderer is missing.

- [ ] **Step 3: Implement deterministic FFmpeg rendering**

Create one visual segment per timeline item, using `scale`, `crop`, and a bounded `zoompan` expression; concatenate segments with the generated WAV and burn in the SRT subtitle track. The command must include `-vf` output size `1080:1920`, `-c:v libx264`, `-pix_fmt yuv420p`, `-c:a aac`, and `-movflags +faststart`. Run with `subprocess.run(..., check=True, capture_output=True, text=True)` and surface stderr on failure. Never overwrite an existing export; write to a temporary path and replace atomically.

- [ ] **Step 4: Add render route and cache checks**

`POST /api/projects/{id}/render` requires state `voiced`, reuses an existing export when script/audio/timeline hashes are unchanged, otherwise invokes FFmpeg and transitions to `rendered` then `exported`. Return the absolute export path and a browser download URL.

- [ ] **Step 5: Run tests and an FFmpeg smoke test**

Run: `python -m pytest tests/test_render_service.py -q`.

Then run: `ffmpeg -version` and a test render using two generated solid-color PNGs and a 3-second silent WAV. Expected: FFmpeg exits 0 and the output opens with `ffprobe` as 1080×1920 H.264/AAC.

## Task 7: Create the Local Browser Workspace

**Files:**
- Create: `app/templates/index.html`, `app/static/app.js`, `app/static/styles.css`, `tests/test_static_routes.py`
- Modify: `app/main.py`

- [ ] **Step 1: Write a route test for the workspace shell**

Assert `GET /` returns status 200 and contains the labels “上传截图”, “生成脚本”, and “确认脚本”.

- [ ] **Step 2: Run the test to verify it fails**

Run: `python -m pytest tests/test_static_routes.py -q`

Expected: FAIL because the template and static routes do not exist.

- [ ] **Step 3: Implement the single-page workflow UI**

Use a three-stage layout: input panel, script review panel, and render/export panel. Keep the visual treatment concise and relaxed: neutral background, one calm accent color, compact controls, no decorative gradients or oversized cards. Disable voice/render buttons until the API reports `approved`/`voiced`. Use `fetch` for multipart upload and JSON actions, show API errors inline, poll `/api/projects/{id}` during long-running stages, and offer a download link after export.

- [ ] **Step 4: Run route tests and manually exercise the flow**

Run: `python -m pytest tests/test_static_routes.py tests/test_projects_api.py -q`.

Then run `powershell -ExecutionPolicy Bypass -File scripts/run.ps1`, open `http://127.0.0.1:8000`, create a project with two screenshots, generate a draft, approve it, and verify the UI does not expose voice/render controls before approval.

## Task 8: Add Windows Startup, Documentation, and End-to-End Verification

**Files:**
- Create: `scripts/run.ps1`, `README.md`, `tests/test_end_to_end.py`
- Modify: `.env.example`, `requirements.txt`

- [ ] **Step 1: Write an end-to-end fake-provider test**

Use a temporary project root, fake script/TTS providers, and a fake FFmpeg runner. Assert the final state is `exported`, the project contains `scripts/v1.json`, `audio/v1.wav`, `captions/v1.srt`, `timeline/v1.json`, and `exports/v1.mp4`, and rerunning render does not invoke the fake runner a second time.

- [ ] **Step 2: Run the test to verify it fails**

Run: `python -m pytest tests/test_end_to_end.py -q`

Expected: FAIL until the complete pipeline is wired.

- [ ] **Step 3: Implement the startup script and documentation**

`scripts/run.ps1` must check that the configured FFmpeg executable is available, create the configured project root, and start `python -m uvicorn app.main:app --reload --host 127.0.0.1 --port 8000`. `README.md` must document Python setup, `pip install -r requirements.txt`, FFmpeg installation, copying `.env.example` to `.env`, API-key placement, startup, the approval gate, and output locations.

- [ ] **Step 4: Run the full verification suite**

Run: `python -m pytest -q`.

Expected: all tests pass. Run the documented startup command and complete one real sample with 2–3 screenshots, confirming a playable 1080×1920 MP4 and readable captions.

## Verification Checklist

- Script generation preserves technical terms and produces editable structured JSON.
- Voice and render routes reject unapproved projects with HTTP 409.
- API failures leave the project and previous artifacts intact.
- Re-rendering unchanged inputs reuses cached audio/timeline/export artifacts.
- Export is 1080×1920 H.264/AAC and playable in a standard Windows media player.
- The browser UI keeps screenshot content visible while captions occupy a dedicated region.
- Secrets remain in local configuration and are absent from logs and exports.

The current workspace has no Git repository, so implementation checkpoints should be recorded as filesystem changes until version control is initialized.
