# Architecture Specification
## VISTA: Visual Intelligence & Support Technology Assistant

---

### Document Information
- **Document:** Technical Architecture & System Design (Navigation Architecture Update)
- **System:** VISTA (Visual Intelligence & Support Technology Assistant)
- **Phase:** Phase 0 — Blueprint & Technical Planning
- **Status:** Architecture Proposal / Implementation-Ready Design

---

### 1. Architectural Goals and Design Principles

1. **Sub-Second Responsiveness:** Ensure the perception-to-alert loop operates within low latency (<800 ms target for hazards, <1,200 ms target for navigation steps) to allow timely avoidance and reassuring guidance without disorienting the user.
2. **Proactive over Reactive Intelligence:** Decouple sensor streaming from user queries. The system must autonomously prioritize, filter, and emit cues based on scene context, rather than awaiting user prompting.
3. **Iterative Closed-Loop Navigation:** Treat navigation as an ongoing, tight sensory feedback loop—reassessing the environment with fresh camera frames after every physical step rather than relying on a static image snapshot.
4. **Decoupled Transport, Perception, and Decision Engines:** WebRTC handling is completely isolated from computer vision, spatial estimation, proactive hazard scoring, and navigation state machines. Networking glitches must never crash inference, and heavy inference must never block network socket servicing.
5. **Clear Separation of Navigation and Proactive Alerts:** The **Navigation Engine** governs destination selection and candidate route planning, while the **Proactive Assistance Engine** independently monitors for immediate hazards (e.g., dynamic obstacles or side collisions), preempting navigation instructions when safety demands it.
6. **Acoustic Restraint & Cognitive Economy:** Respect the user's auditory channel. Keep navigation directions short and cautious. Suppress redundant notifications through explicit spatial tracking and cooldown timers.
7. **Graceful Hardware Scaling:** Explicitly target a constrained host environment (16 GB RAM, 4 GB VRAM) by implementing single-slot frame-sampling queues and modular Python components running in a single asynchronous process.

---

### 2. High-Level System Architecture

VISTA partitions responsibility across two physical tiers over a Local Area Network (LAN):

1. **The Edge Sensor & Presentation Client (Smartphone):**
   - Running a modern mobile web browser (Chrome / Safari) as a Progressive Web App (PWA).
   - Captures low-latency video via `navigator.mediaDevices.getUserMedia`.
   - Sends real-time video tracks and optional microphone audio tracks over WebRTC.
   - Receives structured alert and navigation event payloads over a WebRTC DataChannel (`vista-control`).
   - Synthesizes audio cues and directional guidance using the browser Web Speech API or plays incoming WebRTC audio tracks.
   - Delivers high-contrast visual status and accessibility feedback (ARIA live regions, haptic pulses).

2. **The Processing & Reasoning Host (Laptop):**
   - Implemented in Python 3.10+ using FastAPI and `aiortc`.
   - Manages WebSocket-based WebRTC signaling and terminates the peer connection.
   - Dispatches incoming video frames to an asynchronous single-slot Frame Buffer.
   - Runs a multi-stage modular processing pipeline:
     - **Transport Layer:** WebSocket signaling, `aiortc` peer connection, RTP track decoders, DataChannel dispatcher.
     - **Perception Engine:** Detects objects, obstacles, doorways, exit signage, and indoor landmarks.
     - **Spatial / Path Estimation Engine:** Estimates candidate traversable floor corridors and geometric clearance around obstacles.
     - **Navigation Engine:** Interprets destination intent, tracks navigation session state, selects candidate routes, and reassesses scene changes.
     - **Guidance Generator:** Converts path decisions into concise, cautious verbal instructions.
     - **Proactive Assistance Engine:** Independently prioritizes unsolicited safety alerts, manages alert cooldowns, and interrupts navigation when sudden hazards arise.
     - **Conversational Interface:** Processes voice queries, routes navigation requests, and provides ad-hoc visual answers.

---

### 3. Mermaid Component Diagram

```mermaid
flowchart TB
    subgraph SmartphoneClient["Smartphone Client (Mobile Browser / PWA)"]
        UI["Accessible UI & Status Display\n(ARIA Live Regions, High Contrast)"]
        Camera["Camera Capture\n(getUserMedia Rear Lens)"]
        Mic["Microphone Capture\n(Audio Stream / Voice Query)"]
        SpeechOut["Audio Playback / TTS\n(Web Speech API / AudioContext)"]
        Haptics["Haptic Feedback\n(navigator.vibrate)"]
        WebRTCClient["WebRTC Client Engine\n(RTCPeerConnection)"]
        DataChanClient["DataChannel Handler\n('vista-control')"]
        SignalingClient["WebSocket Signaling Client"]

        Camera --> WebRTCClient
        Mic --> WebRTCClient
        WebRTCClient <--> DataChanClient
        DataChanClient --> SpeechOut
        DataChanClient --> Haptics
        DataChanClient --> UI
        SignalingClient <--> UI
    end

    subgraph LaptopHost["Laptop Host (FastAPI + aiortc Backend - Monolithic Async Process)"]
        subgraph TransportLayer["Transport & Session Layer"]
            FastAPIServer["FastAPI Server & WS Signaling Endpoint\n(/ws/signaling)"]
            aiortcEngine["aiortc Session Manager\n(PeerConnection, DTLS/SRTP)"]
            MediaTrackSink["MediaStreamTrack Sinks\n(PyAV Video / Audio Extractors)"]
            DataChanServer["DataChannel Dispatcher\n(SCTP Event Router)"]
        end

        subgraph PerceptionEngineModule["Perception Engine (Planned)"]
            FrameSampler["Async Single-Slot Frame Buffer\n(Drops stale frames)"]
            ObjectDetector["Obstacle & Object Detector\n(Lightweight YOLO)"]
            LandmarkDetector["Doorway & Landmark Detector\n(Exits, Openings, Frames)"]
            OCRModule["OCR Text Extractor\n(Room Signs, Room Numbers)"]
        end

        subgraph SpatialAndNavigation["Spatial & Navigation Subsystem (Planned)"]
            PathEstimator["Spatial / Path Estimation\n(Traversability & Floor Clearance)"]
            NavigationEngine["Navigation Engine\n(State Machine, Route Selector, Reassessment)"]
            GuidanceGen["Guidance Generator\n(Short, Cautious Spoken Cues)"]
        end

        subgraph AssistanceAndConversation["Assistance & Conversation (Planned)"]
            ContextTracker["Spatial Context & Entity Tracker\n(Centroid Trackers, Vectors)"]
            ProactiveEngine["Proactive Assistance Engine\n(Priority, Cooldown & Suppression)"]
            ConversationalAI["Conversational VQA & Intent Parser\n(Voice Query & Destination Parser)"]
            TTSModule["Optional Backend TTS Synthesizer"]
        end

        FastAPIServer <--> aiortcEngine
        aiortcEngine --> MediaTrackSink
        aiortcEngine <--> DataChanServer

        MediaTrackSink --> FrameSampler
        FrameSampler --> ObjectDetector
        FrameSampler --> LandmarkDetector
        FrameSampler --> OCRModule

        ObjectDetector --> ContextTracker
        LandmarkDetector --> ContextTracker
        OCRModule --> ContextTracker

        ContextTracker --> PathEstimator
        PathEstimator --> NavigationEngine
        NavigationEngine --> GuidanceGen
        GuidanceGen --> DataChanServer

        ContextTracker --> ProactiveEngine
        ProactiveEngine -->|High-Priority Hazard Preempt| DataChanServer

        DataChanServer --> ConversationalAI
        ConversationalAI -->|Route Request: 'Guide me to exit'| NavigationEngine
        ContextTracker --> ConversationalAI
        TTSModule -.-> aiortcEngine
    end

    SignalingClient <== "WebSocket (JSON SDP / ICE / Session Keepalives)" ==> FastAPIServer
    WebRTCClient <== "WebRTC MediaStream (RTP / SRTP Video 720p @ 15fps)" ==> aiortcEngine
    DataChanClient <== "WebRTC DataChannel (SCTP Events, Navigation Cues, Alerts)" ==> DataChanServer
```

---

### 4. Mermaid Sequence Diagram: Indoor Room-Exit Navigation Lifecycle

```mermaid
sequenceDiagram
    autonumber
    actor User as Visually Impaired User
    participant Phone as Smartphone (PWA)
    participant WS as FastAPI Signaling (Laptop)
    participant RTC as aiortc PeerConnection (Laptop)
    participant Perc as Perception Engine (Laptop)
    participant Nav as Navigation Engine (Laptop)
    participant Proact as Proactive Engine (Laptop)

    Note over User,Phone: 1. Session Connection & Ambient Stream
    User->>Phone: Open VISTA & Tap "Start Assistance"
    Phone->>WS: Connect WebSocket (wss://laptop-ip:8000/ws/signaling)
    Phone->>RTC: WebRTC Handshake (SDP Offer/Answer & ICE via WS)
    RTC-->>Phone: WebRTC State -> 'connected'
    Phone->>User: Audio Earcon: "VISTA Connected"

    Note over User,Nav: 2. Voice Query: Navigation Intent
    User->>Phone: Spoken Query: "Guide me on how to exit this room"
    Phone->>RTC: DataChannel Message: { type: "VOICE_QUERY", text: "Guide me on how to exit this room" }
    RTC->>Nav: Intent Parser: Target = "DOORWAY_EXIT", Command = "START_NAVIGATION"
    Nav->>Nav: Set NavigationState -> ACTIVE_GUIDANCE

    Note over Phone,Nav: 3. Perception, Path Estimation & Initial Instruction
    Phone->>RTC: Stream Fresh Camera Frame (t=0ms)
    RTC->>Perc: Decode Video Frame
    Perc->>Perc: Detect Doorway at 11 o'clock (conf: 0.88); Chair at 12 o'clock (dist: 2.5m)
    Perc->>Nav: Forward Detections (Doorway, Obstacles, Landmarks)
    Nav->>Nav: Path Estimator: Candidate path bears slightly left to clear chair
    Nav->>Nav: Guidance Generator: "The doorway appears slightly to your left. Move forward two paces cautiously."
    Nav->>RTC: Emit Navigation Event to DataChannel
    RTC-->>Phone: SCTP DataChannel: { type: "NAV_GUIDANCE", text: "The doorway appears slightly to your left. Move forward two paces cautiously." }
    Phone->>User: Spoken Voice: "The doorway appears slightly to your left. Move forward two paces cautiously."

    Note over User,Nav: 4. User Moves & Continuous Reassessment Loop
    User->>User: Takes two steps forward
    Phone->>RTC: Stream Updated Camera Frame (t=1200ms)
    RTC->>Perc: Decode Fresh Frame
    Perc->>Perc: Doorway now directly ahead at 12 o'clock; distance reduced
    Perc->>Nav: Updated Spatial Observations
    Nav->>Nav: Reassessment: Path clear straight ahead
    Nav->>RTC: Emit Updated Instruction
    RTC-->>Phone: SCTP DataChannel: { type: "NAV_GUIDANCE", text: "Path is clear. Continue forward three paces toward the door." }
    Phone->>User: Spoken Voice: "Path is clear. Continue forward three paces toward the door."

    Note over Proact,User: 5. Dynamic Hazard Preemption (Proactive Alert)
    Note over Perc: Dynamic Hazard: Person steps into walking corridor
    Perc->>Proact: New obstacle detected in corridor at 1.1m
    Proact->>Nav: Signal Hazard Interrupt -> State: PAUSED_REASSESSING
    Proact->>RTC: Emit Priority 1 Hazard Alert
    RTC-->>Phone: SCTP DataChannel: { type: "ALERT", priority: "CRITICAL_HAZARD", text: "Stop. Obstacle detected in path." }
    Phone->>User: Immediate Speech & Haptic Buzz: "Stop. Obstacle detected in path."

    Note over User,RTC: 6. Arrival & Session Completion
    User->>User: Pauses; obstacle moves away
    Phone->>RTC: Stream Fresh Frame -> Doorway directly ahead at 0.8m
    Nav->>Nav: Transition State -> ARRIVED
    Nav->>RTC: Emit Arrival Message
    RTC-->>Phone: SCTP DataChannel: { type: "NAV_GUIDANCE", text: "You have arrived at the doorway. Please proceed cautiously." }
    Phone->>User: Spoken Audio: "You have arrived at the doorway. Please proceed cautiously."
```

---

### 5. Detailed Component Responsibilities

The laptop backend runs as a single asynchronous Python service containing clearly delineated modules:

| Component Name | Execution Context | Implementation State | Key Responsibilities |
| :--- | :--- | :--- | :--- |
| **Mobile PWA Client** | Smartphone Browser | *Planned (Phase 1)* | `getUserMedia` camera capture, audio playback, speech synthesis, haptics, ARIA live accessibility, WebRTC client peer. |
| **WebSocket Signaling** | Laptop (FastAPI) | *Planned (Phase 1)* | JSON message routing, SDP offer/answer exchange, trickle ICE candidate relay, session keepalives. |
| **aiortc Session Manager** | Laptop (Python) | *Planned (Phase 1)* | Manages `RTCPeerConnection` lifecycle, DTLS/SRTP termination, PyAV video decode, SCTP DataChannel router. |
| **Frame Buffer & Sampler**| Laptop (Python) | *Planned (Phase 2)* | Ingests raw frames from `aiortc` track reader into an `asyncio.Queue(maxsize=1)`, dropping stale backlogs. |
| **Perception Engine** | Laptop (Python) | *Planned (Phase 2)* | Ingests uncompressed frames; detects objects, obstacles, doorways, exit signs, and reference indoor landmarks. |
| **Spatial / Path Estimation**| Laptop (Python) | *Planned (Phase 3)* | Estimates spatial geometry, floor clearance between obstacles, and candidate traversable floor corridors. |
| **Navigation Engine** | Laptop (Python) | *Planned (Phase 3)* | Manages navigation session lifecycle (`NAVIGATING`, `PAUSED`, `ARRIVED`), selects candidate routes, and triggers reassessment. |
| **Guidance Generator** | Laptop (Python) | *Planned (Phase 3)* | Translates path state into short, cautious, actionable speech sentences. |
| **Proactive Assistance Engine** | Laptop (Python) | *Planned (Phase 4)* | Evaluates unsolicited hazard alerts, enforces cooldowns, and preempts navigation instructions when sudden hazards arise. |
| **Conversational Interface** | Laptop (Python) | *Planned (Phase 5)* | Interprets voice queries, extracts navigation intent ("guide me to exit"), and coordinates ad-hoc VQA. |

---

### 6. The End-to-End Navigation Processing Pipeline

```
Smartphone Camera (Rear 720p @ 15fps)
  │ (WebRTC MediaStreamTrack over LAN UDP)
  ▼
aiortc Media Receiver & PyAV Decoder
  │ (Raw Uncompressed VideoFrame)
  ▼
Frame Selection & Freshness Check (Drop stale frames >1000ms old)
  │
  ▼
Scene Perception (Lightweight YOLO Object & Landmark Detector)
  ├── Doorways, Exits, Openings, Frame Headers
  ├── Stationary Furniture (Chairs, Tables, Desks)
  └── Dynamic Entities (People, Pets, Moving Obstacles)
  │
  ▼
Spatial & Path Estimation Engine
  ├── Estimate obstacle bounding boxes & lateral positions (Left/Center/Right)
  ├── Identify candidate traversable floor corridor leading toward target exit
  └── Evaluate passage width clearance against safety threshold
  │
  ▼
Candidate Route Selection & Conflict Check
  ├── Identify conflicts between candidate path and visible obstacles
  └── Flag target visibility (Visible, Partially Obscured, Lost)
  │
  ▼
Navigation Engine & State Machine
  ├── Check observation freshness & target confidence
  ├── Decide next state: [ADVANCE_CAUTIOUSLY | REASSESS_PAUSE | TARGET_LOST | ASK_CLARIFICATION]
  └── Invalidate prior instructions if scene has changed
  │
  ▼
Guidance Generator
  └── Synthesize short, cautious voice cue: "Doorway ahead to your left. Move two paces cautiously."
  │
  ▼
WebRTC DataChannel ('vista-control') Dispatcher
  │ (Reliable SCTP Message to Mobile Client)
  ▼
Smartphone Playback (Browser Web Speech API / High-Contrast UI)
  │
  ▼
User Physical Step & Camera Orientation Shift
  │
  └─► Feeds back into Smartphone Camera (Continuous Reassessment Loop)
```

---

### 7. Navigation State and Observation Freshness

#### 7.1 Tracked Navigation Session State
The `NavigationEngine` maintains a lightweight in-memory state object throughout an active navigation session:
- **`session_id`**: Unique session UUID.
- **`session_state`**: Discrete state machine:
  - `IDLE`: Ambient monitoring, no active destination.
  - `ACTIVE_GUIDANCE`: Destination locked, issuing incremental guidance steps.
  - `PAUSED_REASSESSING`: User stepped or scene changed; pausing to verify path.
  - `TARGET_LOST`: Doorway left camera field of view; prompting user to re-orient.
  - `UNCERTAIN`: Scene confidence low or multiple exits ambiguous; asking clarification.
  - `ARRIVED`: Target exit reached within safe proximity threshold (<1.0m).
  - `STOPPED`: Session manually paused or aborted.
- **`requested_destination`**: Target description (e.g., `"DOORWAY_EXIT"`).
- **`detected_landmarks`**: List of landmark entities (e.g., `["water_cooler_left", "exit_sign_top"]`).
- **`latest_candidate_path`**: Relative path vector, clearance width, and lateral bearing.
- **`path_confidence`**: Confidence score (0.0 to 1.0) of traversability.
- **`last_observation_timestamp`**: Timestamp of the most recent video frame processed.
- **`destination_visible`**: Boolean flag indicating if target is currently visible in frame.
- **`latest_instruction`**: Text and sequence ID of the last verbal instruction issued.
- **`reassessment_required`**: Boolean flag set when camera rotates or user takes steps.

#### 7.2 The Imperative of Observation Freshness
In mobile assistive navigation, **stale observations are hazardous**. If Wi-Fi jitter delays video frames by 2 seconds, the backend might issue a "move forward" instruction based on a frame taken before the user encountered an obstacle.
- **Strict Freshness Invalidation:** Every frame carries a client-side capture timestamp. If `current_time - frame_timestamp > 1,000 ms`, the `NavigationEngine` immediately invalidates the candidate path and commands the client to pause: *"Checking path ahead; please pause for a moment."*
- **Reassessment on Motion:** Instructions are strictly bounded by step counts (e.g., "move forward two paces"). Once the user steps, the engine suppresses further forward guidance until fresh frames verify that the corridor remains clear.

---

### 8. Spatial Limitations of a Single Smartphone Camera

To prevent dangerous over-reliance on experimental software, the architecture explicitly documents the limitations of monocular mobile camera vision:

1. **No Metric Depth:** A single RGB camera does not output true physical distance (meters). Distances are heuristics estimated from relative bounding box pixel heights and floor-plane perspective assumptions.
2. **Limited Field of View & Blind Spots:** Standard phone lenses have a ~70° diagonal field of view. When pointed chest-height forward, the camera cannot see objects directly below the user's feet (e.g., small cables, low toys, or curbs) nor overhead obstacles (e.g., low-hanging signs).
3. **Motion Blur During Walking:** Natural user gait causes camera shake and rolling shutter blur, temporarily degrading computer vision confidence.
4. **Key Conceptual Distinctions:**
   - **Object Detection vs. Obstacle Avoidance:** Detecting an object in an image does not guarantee knowing its exact physical 3D boundary or collision hazard.
   - **Visible Scene Understanding vs. Traversability Estimation:** An LLM describing a room does not calculate whether the ground plane between two objects supports physical passage.
   - **Local Camera Guidance vs. Indoor Map Navigation:** VISTA performs real-time local visual servoing toward visible exits; it does not maintain an absolute architectural floorplan or centimeter-accurate global localization.
   - **Candidate Route vs. Verified Safe Route:** VISTA computes a *candidate visual path* subject to high uncertainty. It is **never** a guaranteed safe mobility route.
   - **LLM Limitations:** Large Language Models (LLMs) hallucinate spatial geometry. An LLM cannot be trusted alone to compute navigation steps; structured computer vision and spatial clearance algorithms are strictly required.

---

### 9. Navigation Failure Handling and Safe Failure Behavior

| Failure Mode | Detection Trigger | Expected System Behavior & Spoken Cues |
| :--- | :--- | :--- |
| **Exit Not Identifiable** | No doorway/exit recognized after 360° pan | State: `UNCERTAIN`. *"I cannot identify an exit from this view. Please pan slowly or ask for human assistance."* |
| **Multiple Exits Plausible** | Two or more doors detected with confidence >0.70 | State: `UNCERTAIN`. Asks clarifying question: *"I see two doors: one on your left and one straight ahead. Which would you like?"* |
| **Spatial Clearance Too Narrow** | Estimated path width < body clearance threshold | State: `PAUSED_REASSESSING`. *"Path is too narrow to pass safely. Please stop while I evaluate alternatives."* |
| **Camera View Obstructed / Dim** | Frame luminance < threshold or 80% blur | State: `UNCERTAIN`. Guidance withheld: *"Visual clarity too low for navigation. Please pause and check lighting."* |
| **Stale Video Feed** | No fresh frame received for >1,000 ms | State: `PAUSED_REASSESSING`. *"Checking the path ahead. Please pause for a moment."* |
| **WebRTC Disconnection** | PeerConnection state transitions to `disconnected`/`failed` | State: `STOPPED`. Client immediately sounds warning chime: *"Connection lost. Please stop moving immediately."* |
| **Sudden Obstacle in Path** | Proactive engine detects high-priority obstacle | Immediate preemption: *"Stop. Obstacle directly ahead."* Navigation pauses until resolved. |

---

### 10. Frontend-to-Backend Communication Design & DataChannel Schemas

#### 10.1 Navigation DataChannel Message Schemas (`vista-control`)
Delivered over the bidirectional SCTP DataChannel:

- **Navigation Command (Client -> Server):**
  ```json
  {
    "type": "NAV_COMMAND",
    "action": "START",
    "destination": "DOORWAY_EXIT",
    "timestamp": 1728740001200
  }
  ```

- **Navigation Guidance Event (Server -> Client):**
  ```json
  {
    "type": "NAV_GUIDANCE",
    "sessionId": "nav_8842",
    "state": "ACTIVE_GUIDANCE",
    "stepNumber": 2,
    "spokenInstruction": "The doorway appears slightly to your left. Move forward two paces cautiously.",
    "hapticPattern": "DIRECTIONAL_CUE",
    "clearanceConfidence": 0.84,
    "targetVisible": true,
    "bearing": "SLIGHT_LEFT"
  }
  ```

- **Navigation State Transition / Clarification Request (Server -> Client):**
  ```json
  {
    "type": "NAV_STATE_CHANGE",
    "sessionId": "nav_8842",
    "state": "UNCERTAIN",
    "reason": "AMBIGUOUS_DESTINATION",
    "spokenInstruction": "I see two doors: one to your left and one straight ahead. Which would you like?",
    "promptClarification": true
  }
  ```

---

### 11. Python Backend and WebRTC Library Selection (`aiortc`)

- **Selected Engine:** `aiortc` (Asyncio WebRTC and ORTC implementation for Python).
- **Video Track Handling:** Custom `MediaStreamTrack` receiver drains PyAV frames into an uncompressed single-capacity buffer (`asyncio.Queue(maxsize=1)`). If the navigation or perception engine is busy, stale frames are discarded automatically, preventing CPU queue bloat and ensuring navigation decisions are based strictly on real-time visual truth.
- **DataChannel Integration:** `aiortc.RTCDataChannel` handles incoming navigation commands and outgoing JSON guidance payloads asynchronously without blocking media transport.

---

### 12. Security, Privacy, and Data Retention

- **Zero Persistent Video Storage:** Video frames used for navigation and obstacle detection reside strictly in volatile RAM/GPU memory and are discarded immediately after inference.
- **Local Network Isolation:** All video, audio, and navigation data flows exclusively within the local Wi-Fi subnet. No live video is pushed to public clouds.
- **Secure Browser Contexts:** Served via local HTTPS (using `mkcert` or trusted local certificates) to satisfy mobile browser `getUserMedia` security constraints.

---

### 13. Technical Risks and Alternatives Considered

| Decision Area | Chosen Approach | Alternative Considered | Trade-off / Why Alternative Rejected |
| :--- | :--- | :--- | :--- |
| **Navigation Loop Architecture** | **Closed-loop iterative perception & reassessment** | Single-shot prompt-and-walk | Single-shot guidance fails immediately when the user drifts, turns, or encounters moving obstacles. |
| **Path Planning Input** | **Structured computer vision + spatial heuristics** | Direct LLM / VLM text routing | LLMs cannot reliably estimate physical ground clearance or metric geometry from unstructured pixels alone. |
| **Navigation Voice Style** | **Short, cautious step-by-step cues** | Verbose conversational narrative | Visually impaired users require quick, unambiguous, actionable auditory cues to maintain orientation. |
| **Media Transport** | **WebRTC RTP media tracks** | HTTP POST frame upload | HTTP POST introduces 400–1200ms of latency, destroying the real-time feedback loop needed for safe walking. |
