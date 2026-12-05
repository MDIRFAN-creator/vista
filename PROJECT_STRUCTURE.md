# Project Structure Specification
## VISTA: Visual Intelligence & Support Technology Assistant

---

### Document Information
- **Document:** Monorepo Directory Layout & Module Organization (Navigation Architecture Update)
- **System:** VISTA (Visual Intelligence & Support Technology Assistant)
- **Phase:** Phase 0 — Blueprint & Technical Planning
- **Status:** Architecture Proposal / Implementation-Ready Design

---

### 1. Monorepo Organization Philosophy

VISTA employs a **modular single-repository (monorepo)** architecture designed for clear separation of concerns, high maintainability, and rapid development during hackathon execution:

1. **Strict Transport / Inference Boundary:** WebRTC session management, signaling, and packet decoding (`backend/src/webrtc/`) are completely decoupled from perception algorithms (`backend/src/perception/`), navigation modules (`backend/src/navigation/`), and proactive decision logic (`backend/src/proactive/`).
2. **Distinct Navigation vs. Proactive Decision Engines:**
   - The **Navigation Subsystem** (`backend/src/navigation/`) interprets destination intent, tracks room-exit session states, evaluates traversable paths, and synthesizes step-by-step guidance.
   - The **Proactive Assistance Engine** (`backend/src/proactive/`) independently scores unsolicited hazard priorities, enforces cooldowns, and interrupts navigation when immediate collision dangers arise.
3. **Structured Spatial Reasoning:** Spatial clearance and path estimation (`backend/src/navigation/path_estimator.py`) operate on structured geometric outputs from computer vision rather than relying on unstructured text predictions from an LLM.
4. **No Premature Microservices:** All backend components run as modular asynchronous Python packages within a single process, avoiding Docker orchestration overhead and inter-service network friction on a single laptop host.
5. **Phased Evolution:** Files needed for the **Initial Connectivity Milestone (Phase 1)** are explicitly distinguished from files introduced in **Later Phases (Phases 2–6)**.

> [!NOTE]
> As part of the Phase 0 documentation-only mandate, **no placeholder files or code directories have been created on disk**. This specification defines the planned layout for upcoming implementation phases.

---

### 2. Monorepo Directory Tree

```
vista/
│
├── .gitignore                           # Git ignore rules for node, python, venv, certs
├── .env.example                         # Master environment template (backend & frontend)
├── README.md                            # Project overview, setup quickstart & demo guide
├── PRD.md                               # Product Requirements Document (including Navigation)
├── ARCHITECTURE.md                      # System Architecture & Technical Specification
├── PROJECT_STRUCTURE.md                 # This file: Directory & module responsibilities
│
├── docs/                                # Detailed technical guides & runbooks
│   ├── WEBRTC_SIGNING_PROTOCOL.md       # [Phase 1] JSON protocol contract for WebSocket signaling
│   ├── SSL_SETUP_GUIDE.md               # [Phase 1] Guide for mkcert and mobile browser HTTPS
│   └── DEMO_SCRIPT.md                   # [Phase 6] Step-by-step hackathon live demo script (Navigation)
│
├── frontend/                            # Mobile-first React + Vite + TypeScript Client
│   ├── package.json                     # Frontend dependencies and run scripts
│   ├── tsconfig.json                    # TypeScript compiler configuration
│   ├── tsconfig.node.json               # Node-specific TypeScript config
│   ├── vite.config.ts                   # Vite bundler config (HTTPS dev server, port 5173)
│   ├── index.html                       # Single Page Application HTML entry point
│   │
│   ├── public/
│   │   ├── favicon.ico                  # Application icon
│   │   ├── sounds/                      # Auditory earcons (connect.mp3, alert.mp3, nav_step.mp3, error.mp3)
│   │   └── manifest.json                # PWA manifest for full-screen mobile installation
│   │
│   └── src/
│       ├── main.tsx                     # React application bootstrap
│       ├── App.tsx                      # Root component orchestrating screen views
│       ├── index.css                    # Design system, high-contrast tokens, base CSS
│       │
│       ├── types/                       # TypeScript definitions and message contracts
│       │   ├── signaling.ts             # [Phase 1] Offer, answer, candidate, and ping interfaces
│       │   ├── webrtc.ts                # [Phase 1] Connection status, telemetry types
│       │   ├── navigation.ts            # [Phase 3] Navigation state, guidance cues, candidate path schemas
│       │   └── events.ts                # [Phase 1/4] DataChannel alert, hazard, and speech payloads
│       │
│       ├── services/                    # WebRTC and network communication layers
│       │   ├── signaling.ts             # [Phase 1] WebSocket signaling client & reconnection logic
│       │   ├── webrtc.ts                # [Phase 1] RTCPeerConnection wrapper, track & data channel manager
│       │   └── audio.ts                 # [Phase 1] Web Audio API unlock, earcons & Web Speech TTS
│       │
│       ├── hooks/                       # Custom React hooks
│       │   ├── useWebRTC.ts             # [Phase 1] Manages connection lifecycle and media stream state
│       │   ├── useCamera.ts             # [Phase 1] Manages rear-camera getUserMedia constraints
│       │   ├── useSpeechSynthesis.ts    # [Phase 1] Manages browser voice alerts and guidance queue
│       │   ├── useNavigation.ts         # [Phase 3] Manages active navigation session and step tracking
│       │   └── useHaptics.ts            # [Phase 1] Haptic vibration API wrapper
│       │
│       ├── components/                  # UI components
│       │   ├── ConnectionStatus.tsx     # [Phase 1] High-contrast state badge (Connected/Disconnected)
│       │   ├── CameraPreview.tsx        # [Phase 1] Live video viewfinder preview with ARIA attributes
│       │   ├── NavigationOverlay.tsx    # [Phase 3] Spoken step cue display, target indicator, ARIA live banner
│       │   ├── AlertBanner.tsx          # [Phase 1/4] Prominent visual hazard text with aria-live alert
│       │   ├── ControlPanel.tsx         # [Phase 1] Tactile touch buttons (Start, Stop, Navigate Exit, Mute)
│       │   ├── VoicePromptButton.tsx    # [Phase 5] Push-to-talk button for conversational queries & navigation
│       │   └── DiagnosticsModal.tsx     # [Phase 1] Debug drawer for ICE states, RTT, and resolution
│       │
│       └── tests/                       # Frontend unit & integration tests
│           ├── webrtc.test.ts           # [Phase 1] Unit test for signaling message serialization
│           ├── navigation.test.ts       # [Phase 3] Unit test for navigation event parsing and state transitions
│           └── audio.test.ts            # [Phase 1] Unit test for Web Speech TTS fallback
│
├── backend/                             # Python 3.10+ FastAPI + aiortc Processing Backend
│   ├── requirements.txt                 # Core dependencies (fastapi, uvicorn, aiortc, av, etc.)
│   ├── requirements-dev.txt             # Testing dependencies (pytest, pytest-asyncio, flake8)
│   ├── pyproject.toml                   # Python project tooling and test runner configs
│   │
│   └── src/
│       ├── __init__.py
│       ├── main.py                      # [Phase 1] FastAPI entry point, CORS, lifespan, router mounts
│       ├── config.py                    # [Phase 1] Pydantic settings loading from .env
│       │
│       ├── webrtc/                      # WebRTC session management and media sinks
│       │   ├── __init__.py
│       │   ├── router.py                # [Phase 1] WebSocket route (/ws/signaling) and REST health checks
│       │   ├── session_manager.py       # [Phase 1] Session mapping, RTCPeerConnection lifecycle, cleanup
│       │   ├── track_sink.py            # [Phase 1] Video/audio track consumers (PyAV frame extraction)
│       │   ├── datachannel.py           # [Phase 1] DataChannel sender/receiver message dispatcher
│       │   └── ice_config.py            # [Phase 1] STUN/TURN server configuration generator
│       │
│       ├── models/                      # Pydantic data schemas
│       │   ├── __init__.py
│       │   ├── signaling_messages.py    # [Phase 1] Pydantic models for SDP offer/answer/candidates
│       │   ├── telemetry.py             # [Phase 1] Ping, pong, FPS, and RTT schemas
│       │   ├── detection_events.py      # [Phase 2] Bounding boxes, labels, confidence schemas
│       │   ├── navigation_models.py     # [Phase 3] CandidatePath, NavigationState, GuidanceInstruction models
│       │   └── alert_events.py          # [Phase 4] Prioritized alert payloads for DataChannel
│       │
│       ├── perception/                  # Computer vision and sensory ingest (Planned)
│       │   ├── __init__.py
│       │   ├── frame_buffer.py          # [Phase 2] Single-slot queue for dropping stale video frames
│       │   ├── base_detector.py         # [Phase 2] Abstract base class for computer vision detectors
│       │   ├── yolo_detector.py         # [Phase 2] Lightweight YOLOv8 obstacle & object inference
│       │   ├── landmark_detector.py     # [Phase 2] Doorway, exit opening, and reference landmark detector
│       │   └── ocr_engine.py            # [Phase 2] Text detection and extraction pipeline
│       │
│       ├── navigation/                  # Indoor Step-by-Step Navigation Subsystem (Planned)
│       │   ├── __init__.py
│       │   ├── session_manager.py       # [Phase 3] Navigation state machine (ACTIVE, PAUSED, UNCERTAIN, ARRIVED)
│       │   ├── intent_parser.py         # [Phase 3] Extracts navigation intent and destination from text/voice
│       │   ├── path_estimator.py        # [Phase 3] Spatial clearance & candidate floor corridor estimation
│       │   ├── route_selector.py        # [Phase 3] Selects candidate route; evaluates obstacle intersection
│       │   ├── guidance_generator.py    # [Phase 3] Translates path vectors to short, cautious spoken cues
│       │   └── freshness_monitor.py     # [Phase 3] Invalidation logic for stale observations (>1000ms)
│       │
│       ├── context/                     # Contextual tracking and spatial memory (Planned)
│       │   ├── __init__.py
│       │   ├── spatial_tracker.py       # [Phase 2/3] Multi-object centroid tracker & distance estimator
│       │   └── scene_history.py         # [Phase 2/3] Rolling temporal memory of detected scene items
│       │
│       ├── proactive/                   # Proactive Alert & Hazard Preemption Engine (Planned)
│       │   ├── __init__.py
│       │   ├── engine.py                # [Phase 4] Main proactive evaluation loop
│       │   ├── priority_matrix.py       # [Phase 4] Priority classification (CRITICAL, OBSTACLE, INFO)
│       │   ├── cooldown_manager.py      # [Phase 4] Object deduplication & alert cooldown timers
│       │   └── suppression_rules.py     # [Phase 4] Velocity, lighting, and low-confidence suppression
│       │
│       ├── conversation/                # Conversational Q&A & speech components (Planned)
│       │   ├── __init__.py
│       │   ├── agent.py                 # [Phase 5] VQA coordinator fusing speech transcript + keyframe
│       │   ├── stt_service.py           # [Phase 5] Speech-to-text transcriber (Whisper / cloud API)
│       │   └── tts_service.py           # [Phase 5] Optional backend neural speech synthesizer
│       │
│       └── utils/                       # Shared utility helpers
│           ├── __init__.py
│           ├── logger.py                # [Phase 1] Structured JSON log formatter
│           └── network.py               # [Phase 1] LAN IP auto-discovery helper for display on terminal
│
├── tests/                               # Backend test suite
│   ├── __init__.py
│   ├── conftest.py                      # [Phase 1] Pytest fixtures for mock WebSocket & RTC sessions
│   ├── test_signaling.py                # [Phase 1] Unit tests for WebSocket signaling handshake
│   ├── test_datachannel.py              # [Phase 1] Tests for DataChannel payload serialization
│   ├── test_path_estimator.py           # [Phase 3] Tests for traversability and clearance calculations
│   ├── test_navigation_engine.py        # [Phase 3] Tests for navigation state transitions & stale invalidation
│   ├── test_guidance_generator.py       # [Phase 3] Tests for cautious verbal phrasing generation
│   ├── test_proactive_engine.py         # [Phase 4] Tests for priority ordering and cooldown logic
│   └── integration/
│       ├── __init__.py
│       └── test_webrtc_loopback.py      # [Phase 1] Python-to-Python WebRTC connection loopback test
│
└── scripts/                             # Operational automation scripts
    ├── generate_certs.py                # [Phase 1] Generates local self-signed / mkcert TLS certs
    ├── run_backend.py                   # [Phase 1] Launches FastAPI with Uvicorn and TLS bindings
    └── run_frontend.ps1                 # [Phase 1] Launches Vite frontend development server
```

---

### 3. Detailed Responsibilities of Key Directories and Modules

#### 3.1 Frontend Navigation Modules (`frontend/src/`)
- **`types/navigation.ts`**: Defines TypeScript contracts for navigation state (`ACTIVE_GUIDANCE`, `PAUSED_REASSESSING`, `TARGET_LOST`, `UNCERTAIN`, `ARRIVED`), guidance step payloads, bearing indicators, and clearance confidence scores.
- **`hooks/useNavigation.ts`**: Subscribes to navigation events delivered over the `vista-control` DataChannel, manages client-side step progression, and triggers speech synthesis and directional haptics.
- **`components/NavigationOverlay.tsx`**: Renders large-print status for sighted observers and emits `aria-live="assertive"` announcements for screen readers when guidance updates.

#### 3.2 Backend Navigation Subsystem (`backend/src/navigation/`) *(Planned: Phase 3)*
- **`session_manager.py`**: Manages the navigation finite state machine. Controls transitions between `IDLE`, `ACTIVE_GUIDANCE`, `PAUSED_REASSESSING`, `TARGET_LOST`, `UNCERTAIN`, and `ARRIVED`. Enforces safe session aborts upon WebRTC disconnect or user command.
- **`intent_parser.py`**: Intercepts natural language requests (e.g., *"Guide me on how to exit this room"*) and extracts structured destination targets (`DOORWAY_EXIT`) and action commands (`START_NAVIGATION`).
- **`path_estimator.py`**: Evaluates floor traversability from detected obstacle bounding boxes and estimated camera ground-plane perspective. Determines whether a candidate corridor provides sufficient lateral body clearance.
- **`route_selector.py`**: Computes relative directional bearings (e.g., `SLIGHT_LEFT`, `STRAIGHT`, `SLIGHT_RIGHT`) toward the target doorway while steering around visible obstacles.
- **`guidance_generator.py`**: Formats path vectors into concise, cautious verbal instructions (e.g., *"The doorway appears slightly to your left. Move forward two paces cautiously."*).
- **`freshness_monitor.py`**: Compares frame arrival timestamps against real-time clocks. If frames are delayed >1,000 ms, forces the state machine into `PAUSED_REASSESSING` and commands the client to pause.

#### 3.3 Backend Perception Modules (`backend/src/perception/`) *(Planned: Phase 2)*
- **`landmark_detector.py`**: Specialized detector identifying architectural door frames (open, closed, ajar), exit signs, and reference indoor landmarks.
- **`yolo_detector.py`**: General obstacle and furniture detector (chairs, tables, people, trash bins).
- **`frame_buffer.py`**: Single-capacity queue ensuring computer vision inference only processes the most recent frame, preventing processing backlogs.

#### 3.4 Backend Proactive Engine (`backend/src/proactive/`) *(Planned: Phase 4)*
- **`engine.py`**: Evaluates unsolicited hazard alerts independently of navigation planning.
- **Preemption Behavior:** If a sudden obstacle appears in the walking path, the proactive engine emits a `CRITICAL_HAZARD` alert that immediately interrupts any active navigation instruction and forces the navigation state machine to pause.

---

### 4. Implementation Phase Mapping

The table below indicates the milestone in which each file and subsystem is created:

| Subsystem / File | Milestone | Description |
| :--- | :--- | :--- |
| **Documentation (`PRD.md`, `ARCHITECTURE.md`, `PROJECT_STRUCTURE.md`)** | **Phase 0 (Current)** | Blueprints, requirements, and system design specifications including navigation. |
| **Backend Core (`main.py`, `config.py`, `logger.py`, `network.py`)** | **Phase 1** | FastAPI app initialization, configuration loading, and logging. |
| **Signaling & WebRTC (`webrtc/*`, `models/signaling_messages.py`)** | **Phase 1** | WebSocket signaling, `aiortc` connection, media track sinks, and data channel. |
| **Frontend Core (`App.tsx`, `useWebRTC.ts`, `signaling.ts`, `webrtc.ts`)** | **Phase 1** | Mobile React PWA, WebRTC handshake, camera streaming, and status UI. |
| **Perception Module (`perception/*`, `models/detection_events.py`)** | **Phase 2** | Frame sampling queue, object detection (YOLO), landmark detector, and OCR. |
| **Spatial / Path Estimation & Navigation (`navigation/*`, `models/navigation_models.py`)** | **Phase 3** | Traversability heuristics, candidate route selector, state machine, step-by-step guidance. |
| **Proactive Engine (`proactive/*`, `context/*`, `models/alert_events.py`)** | **Phase 4** | Alert prioritization, cooldown tracking, and hazard preemption interrupts. |
| **Conversational AI (`conversation/*`)** | **Phase 5** | Speech-to-text, destination intent parsing, visual question answering. |
| **Controlled Navigation Demo & Evaluation (`docs/DEMO_SCRIPT.md`)** | **Phase 6** | Controlled room-exit evaluation, latency benchmarks, accessibility audits. |
