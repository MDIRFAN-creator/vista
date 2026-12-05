# Product Requirements Document (PRD)
## VISTA: Visual Intelligence & Support Technology Assistant

---

### Document Information
- **Project Name:** VISTA (Visual Intelligence & Support Technology Assistant)
- **Phase:** Phase 0 — Product & Technical Documentation (Navigation Requirements Update)
- **Status:** Draft / Ready for Review
- **Target Prototype:** Software-Only Hackathon Prototype
- **Hardware Profile:** Smartphone (Client / PWA) + Laptop (Processing Backend: 16 GB RAM, 4 GB VRAM)

---

### 1. Product Overview and Vision

VISTA is an assistive AI system designed to empower people with visual impairments by providing **proactive, context-aware environmental understanding, hazard avoidance, and indoor camera-assisted navigation**. Traditional visual assistance tools are largely reactive—the user must explicitly tap a button, take a picture, or formulate a voice query every time they encounter an ambiguity or hurdle. VISTA changes this paradigm: by continuously analyzing real-time camera video and sensor context over WebRTC, VISTA acts as an ambient co-pilot that speaks up when it notices hazards, readable signage, or navigation landmarks relevant to the user's immediate situation, while remaining quiet and non-intrusive when no action is needed.

A core planned pillar of VISTA is **indoor, camera-assisted, step-by-step navigation**. When a user requests help navigating an unfamiliar indoor space (e.g., *"Guide me on how to exit this room"*), VISTA does not simply act as a static scene-description chatbot. Instead, it enters an active, closed-loop navigation workflow: interpreting the destination intent, locating candidate exits and environmental landmarks in the live camera feed, estimating candidate traversable floor paths, detecting obstructing furniture, and issuing short, cautious, iterative voice instructions that reassess the scene as the user moves.

For the initial hackathon demonstration, VISTA is developed strictly as a **software-only prototype** running across a standard smartphone (held, chest-mounted, or lanyard-mounted via phone pouch) and a consumer laptop processing host interconnected over a local area network (LAN).

---

### 2. Problem Statement

Visually impaired individuals face cognitive overload, disorientation, and physical safety friction when navigating unfamiliar or dynamic indoor environments:
1. **Lack of Dynamic Step-by-Step Guidance:** Existing visual apps describe scenes statically ("I see a doorway, two chairs, and a table") without synthesizing structured spatial steps, candidate traversable corridors, or directional progress toward an exit.
2. **Latency and Friction of Reactive Tools:** Existing mobile apps often require holding the device still, snapping a photo, and waiting for cloud round-trips, which breaks the real-time feedback loop required for walking.
3. **Notification Fatigue & Clutter:** Continuous raw detection systems that blurt out every detected object overwhelm auditory perception, which blind and low-vision users rely on heavily for spatial orientation.
4. **Bandwidth & Connectivity Vulnerabilities:** Streaming high-definition video continuously to commercial cloud APIs produces high latency, high cloud billing, and fails under unstable network conditions.
5. **Physical Safety & Trust:** Over-promising navigation capabilities creates severe safety hazards. Users need clear, honest, predictable feedback regarding what the system perceives and immediate, explicit communication when confidence is low or a route is blocked.

---

### 3. Target Users and Usage Environment

#### 3.1 Target Users
- **Primary Users:** Individuals who are blind or have low vision seeking ambient environmental awareness and cautious indoor room navigation in controlled indoor locations.
- **Secondary Users / Stakeholders:** Accessibility researchers, orientation & mobility (O&M) specialists, hackathon evaluators, and caregivers observing prototype telemetries.

#### 3.2 Usage Environment
- **Operational Scope for MVP:** Controlled indoor settings (hackathon venue, office floor, meeting room, or hallway corridor).
- **Environmental Constraints:** Even lighting (avoiding complete darkness or blinding glare), level flooring, standard indoor obstacles (chairs, tables, closed/open doors, trash bins, people).
- **Operational Exclusions:** Outdoor traffic, active road crossings, descending stairwells, escalators, construction zones, and rapid transit environments are strictly out of scope.

---

### 4. User Needs and Primary User Journeys

#### 4.1 User Needs
- **Hands-Free / Minimal Touch Operation:** The user should not be required to tap small on-screen buttons once the session begins.
- **Step-by-Step Iterative Navigation:** Cautious, incremental verbal cues that progress with the user's actual physical steps rather than long, overwhelming paragraphs of directions.
- **Auditory Clarity & Conciseness:** Spoken guidance must be brief, urgent when necessary, and conversational only when prompted.
- **Zero Hallucination of Safety Guarantees:** Clear auditory indication of connection health, scene reassessment pauses, and low system confidence.
- **Immediate Interactivity:** Seamless transition between ambient monitoring, proactive hazard avoidance, and asking explicit navigation or Q&A requests.

#### 4.2 Primary User Journeys

##### Journey 1: Session Initiation & Proactive Obstacle Alert
1. The user launches the VISTA mobile web application in their phone browser.
2. The phone announces connection status ("Connecting to VISTA laptop... Connected").
3. The user mounts the phone or holds it chest-height facing forward; video streams via WebRTC to the laptop.
4. As the user walks toward a corridor where a misplaced chair blocks the path:
   - The laptop perception engine identifies the obstacle and distance trend.
   - The proactive assistance engine prioritizes the obstacle over background items.
   - A short alert is vocalized on the phone: *"Caution: chair directly ahead, two steps."*
5. The user steps around the chair; the alert suppresses redundant announcements of the same chair.

##### Journey 2: Proactive Text / Signage Identification & Reading
1. As the user approaches an office door with a nameplate, the system detects textual content.
2. Rather than reading the entire text unprompted, VISTA delivers a succinct contextual cue: *"Sign detected: Room 302, Conference Room."*
3. If the user stops, VISTA offers an optional deep read or summarizes key signage information.

##### Journey 3: Conversational Voice Q&A (Ad-Hoc Inspection)
1. The user pauses and asks: *"What is on the table to my right?"*
2. Microphone audio or speech-to-text transcript is processed alongside the latest visual context frame.
3. VISTA responds through the phone speaker: *"There is an open laptop and a water bottle on your right."*

##### Journey 4: Indoor Room-Exit Navigation (Step-by-Step Guidance Loop)
1. The user stands in an unfamiliar room and states: *"Guide me on how to exit this room."*
2. **Intent Parsing:** VISTA's conversational module detects navigation intent with destination `exit/doorway`.
3. **Scene Scan & Target Acquisition:** The perception engine analyzes incoming WebRTC video frames, identifying a doorway opening located at 11 o'clock and a visible reference landmark (a water cooler next to the frame).
4. **Traversability & Path Estimation:** The spatial module estimates a candidate floor path between a table on the left and a filing cabinet on the right.
5. **Initial Cautious Instruction:** VISTA speaks: *"The doorway appears slightly to your left. Move forward two paces cautiously."*
6. **Iterative Reassessment:** As the user takes two steps, newly arrived WebRTC frames confirm progress. A previously unseen trash can comes into view near the right leg:
   - Guidance updates: *"Slightly adjust path to your left to clear a small bin. Move forward three paces."*
7. **Destination Reached:** The user reaches the doorway frame: *"You are at the doorway. Please proceed cautiously."* Session transitions to completed.

##### Journey 5: Navigation Target Loss & Recovery
1. During active navigation, the user turns sharply to the right; the target doorway leaves the camera's field of view.
2. VISTA detects target loss from the current observation frame and immediately instructs: *"Doorway is no longer in view. Please pause and pan the camera slowly back to your left."*
3. The user slowly turns left; the doorway is re-acquired.
4. VISTA confirms: *"Doorway re-acquired straight ahead. Resume forward cautiously."*

##### Journey 6: Connection Drop and Recovery
1. The user walks into a weak Wi-Fi dead-zone; the WebRTC connection drops during active navigation.
2. The smartphone interface detects the `disconnected` or `failed` state immediately.
3. An explicit auditory tone and speech alert sounds: *"Connection lost. Please stop moving. Attempting to reconnect..."*
4. All navigation instructions are immediately suspended to prevent blind movement.
5. Once the connection re-establishes, the phone announces: *"Reconnected. Re-evaluating surroundings..."*

---

### 5. Scope and Phased Feature Roadmap

| Phase | Milestone Name | Scope & Deliverables | Status |
| :--- | :--- | :--- | :--- |
| **Phase 0** | **Documentation & System Design** | Architectural blueprints, PRD with navigation requirements, directory structure, WebRTC contract specification. | **Current Phase** |
| **Phase 1** | **WebRTC Connectivity & Baseline Pipeline** | Mobile-first React frontend, FastAPI backend with `aiortc`, WebRTC signaling via WebSocket, bidirectional data channel, audio/video streaming, local HTTPS setup, connection status UI. | Planned |
| **Phase 2** | **Perception Engine & Frame Extraction** | Frame sampling, lightweight object/obstacle detector, doorway & landmark identification, OCR reader, spatial heuristics pipeline. | Planned |
| **Phase 3** | **Spatial/Path Estimation & Navigation Engine** | Traversability heuristics, candidate route selector, navigation state machine, step-by-step guidance generator. | Planned |
| **Phase 4** | **Proactive Assistance & Alert Prioritization** | Alert triage, priority queue, spatial deduplication, cooldown timers, suppression matrix, speech synthesizer dispatch. | Planned |
| **Phase 5** | **Conversational Voice & Intent Fusion** | Voice query transcription, destination intent parsing, visual question answering (VQA) context fusion, audio response delivery. | Planned |
| **Phase 6** | **Field Polish, Evaluation & Demo Hardening** | Latency profiling, controlled indoor room-exit evaluations, UX accessibility audits, demo script rehearsal. | Planned |

---

### 6. Functional Requirements (FR)

#### 6.1 WebRTC Streaming & Device Connectivity
- **FR-001:** The smartphone frontend must capture the user's rear-facing camera stream via standard `getUserMedia` APIs.
- **FR-002:** The frontend must establish a WebRTC PeerConnection with the laptop backend using a WebSocket signaling channel.
- **FR-003:** The frontend must send video frames to the backend over a WebRTC MediaStreamTrack at a configurable target resolution and frame rate.
- **FR-004:** The frontend and backend must establish a WebRTC DataChannel (`vista-control`) for bidirectional exchange of control messages, alerts, telemetry, and heartbeats.
- **FR-005:** The backend must handle client disconnections gracefully, tearing down media tracks, freeing video decode buffers, and resetting session state.
- **FR-006:** The frontend must detect disconnections within 2.5 seconds and attempt automatic reconnection with exponential backoff.

#### 6.2 Proactive Assistance Engine (Planned)
- **FR-007:** The assistance engine must categorize environmental events into priority levels: `CRITICAL_HAZARD` (Priority 1), `NAVIGATION_OBSTACLE` (Priority 2), `INFORMATIONAL_TEXT` (Priority 3), and `BACKGROUND_CONTEXT` (Priority 4).
- **FR-008:** The engine must enforce cooldown periods (configurable, default 5–10s) to prevent repeated announcements for stationary or tracked objects.
- **FR-009:** Higher-priority alerts must preempt queued lower-priority alerts.
- **FR-010:** When the scene is stable and clear of obstacles, the system must remain silent (ambient zero-chatter mode).

#### 6.3 Perception & Environmental Understanding (Planned)
- **FR-011:** The perception engine must ingest video frames at a sustainable rate (e.g., 2–5 FPS for heavy inference, up to 10 FPS for lightweight tracking) without exceeding laptop CPU/GPU thermal limits.
- **FR-012:** The system must estimate relative object bounding boxes and approximate lateral position (left, center, right).
- **FR-013:** The OCR sub-pipeline must identify text regions and extract concise text lines when user orientation stabilizes.

#### 6.4 Conversational Voice Interaction (Planned)
- **FR-014:** The user must be able to initiate a voice query via microphone capture or push-to-talk button.
- **FR-015:** The conversational module must formulate answers conditioned on recent perception cache frames and user speech transcripts.

#### 6.5 Audio Output & Speech Playback
- **FR-016:** The system must support speech delivery either via backend-synthesized audio streams or via structured text payloads delivered over the WebRTC DataChannel to the browser Web Speech API.
- **FR-017:** Immediate audio interruptions must be supported if a `CRITICAL_HAZARD` alert arrives while a lower-priority message is reading.

#### 6.6 Indoor Step-by-Step Navigation (Planned)
- **FR-018 (Navigation Intent & Destination Interpretation):** The system must parse user voice queries to identify navigation requests (e.g., "how to exit", "find the door", "guide me out") and extract the intended target destination.
- **FR-019 (Doorway, Exit & Landmark Recognition):** The perception engine must detect open doorways, closed doors with handles, exit signage, and adjacent prominent landmarks from live camera video frames.
- **FR-020 (Candidate Path & Traversability Estimation):** The spatial estimation module must identify unobstructed floor regions and estimate a candidate traversable path between visible obstacles leading toward the target doorway.
- **FR-021 (Visible Obstacle Identification along Candidate Path):** The system must correlate detected objects (e.g., chairs, tables, bins) with the candidate path corridor and flag conflicts that obstruct passage.
- **FR-022 (Incremental Cautious Voice Guidance):** The guidance generator must synthesize short, directional, cautious voice instructions (e.g., *"The doorway appears slightly to your left. Move forward two paces cautiously."*) rather than large monolithic directions.
- **FR-023 (Continuous Scene Reassessment & Guidance Correction):** The navigation engine must iteratively reassess the scene using newly arrived WebRTC camera frames as the user moves, updating or correcting instructions when relative orientation changes.
- **FR-024 (Target Loss Handling):** If the target exit leaves the camera's field of view, the system must pause path progression and instruct the user to pause and re-orient (e.g., *"Doorway no longer in view. Stop and pan slowly to your right."*).
- **FR-025 (Ambiguous Destination Handling):** When multiple plausible exits are visible, the system must pause and ask a clarifying question before selecting a candidate route (e.g., *"Two doors visible: one on your left, one straight ahead. Which would you like?"*).
- **FR-026 (Observation Freshness & Stale Frame Invalidation):** If fresh video frames are delayed beyond a freshness threshold (configurable, default >1,000 ms), navigation guidance must pause immediately with an advisory: *"Checking the path ahead. Please pause for a moment."*
- **FR-027 (Uncertainty Reporting & Safe Failure):** When scene confidence is low, lighting is inadequate, or path traversability is ambiguous, the system must state uncertainty clearly and instruct the user to stop (e.g., *"Path unclear. Please pause while I check."*), rather than inventing a route.
- **FR-028 (Navigation Session Lifecycle Control):** The navigation engine must support distinct session states (`IDLE`, `NAVIGATING`, `PAUSED_REASSESSING`, `UNCERTAIN`, `ARRIVED`, `STOPPED`), allowing the user to start, pause, resume, or abort navigation at any time via voice or UI.

---

### 7. Non-Functional Requirements (NFR)

- **NFR-001 (Hardware Footprint):** The backend must execute on a laptop with 16 GB unified/system RAM and 4 GB discrete VRAM without triggering out-of-memory crashes.
- **NFR-002 (Modularity):** The WebRTC transport layer must be decoupled from the AI perception, proactive reasoning, and navigation modules through explicit Python interfaces/event queues.
- **NFR-003 (Transport Integrity):** Live video frames must flow exclusively over WebRTC media tracks; HTTP POST frame-upload polling is strictly prohibited as the primary media transport.
- **NFR-004 (Network Resilience):** The system must tolerate transient Wi-Fi packet drops and jitter without crashing the Python backend service.
- **NFR-005 (Auditability & Logging):** All signaling states, WebRTC peer connection states, navigation state transitions, and alert dispatch logs must be recorded with sub-second timestamps.
- **NFR-006 (Zero Hardcoded Credentials):** All port numbers, server bind addresses, model weights paths, and third-party API keys must be loaded from environment variables (`.env`).

---

### 8. Accessibility Requirements (Phone Interface)

- **AC-001 (Screen Reader Compatibility):** All interactive DOM elements must have semantic ARIA labels (`aria-live`, `aria-atomic`, role definitions) compatible with iOS VoiceOver and Android TalkBack.
- **AC-002 (High-Contrast / Large-Target UI):** The interface must use a dark, high-contrast palette (minimum WCAG AAA 7:1 contrast ratio) with massive touch targets (minimum 64x64 px).
- **AC-003 (Auditory Status Feedback):** Critical connection states and navigation state transitions (`connecting`, `connected`, `navigation_started`, `paused`, `re-evaluating`, `arrived`, `disconnected`) must provide distinct auditory earcons or spoken affirmations.
- **AC-004 (Haptic Feedback):** On supported mobile browsers, physical haptic pulses (`navigator.vibrate`) must accompany priority safety alerts and navigation turns (e.g., sharp vibration pattern for obstacle in path).
- **AC-005 (Screen Wake Lock):** The client must acquire a Screen Wake Lock (`navigator.wakeLock`) to prevent the phone display from sleeping while active.

---

### 9. Latency, Reliability, and Connection Targets

> [!IMPORTANT]
> The figures below represent **engineering targets** for the hackathon MVP, not benchmarked or verified production metrics. Verification will occur during Phase 6 testing.

| Metric | Target Specification | Measurement Method |
| :--- | :--- | :--- |
| **Signaling Handshake Latency** | < 1,000 ms | Timestamp between WebSocket connect and WebRTC `connected` state |
| **Glass-to-Processing Video Latency** | < 250 ms | NTP-synced timestamp comparison of camera capture vs backend ingest |
| **Hazard Alert Delivery Latency** | < 800 ms (Target) | Frame arrival at laptop to alert emission over DataChannel |
| **Navigation Step Guidance Turnaround** | < 1,200 ms (Target) | Camera observation to updated navigation step vocalization |
| **Conversational Q&A Turnaround** | < 2,500 ms (Target) | User speech completion to first audio chunk playback |
| **Reconnection Recovery Time** | < 3,000 ms | Network drop to active WebRTC media resumption |
| **Signaling Message Loss** | 0% over WebSocket | Sequence-numbered WebSocket acknowledgment |

---

### 10. Acceptance Criteria for Initial WebRTC Connectivity Milestone (Phase 1)

1. **Signaling Handshake:**
   - Laptop runs FastAPI backend with WebSocket signaling endpoint at `/ws/signaling`.
   - Smartphone connects over local Wi-Fi via browser to laptop IP (via secure HTTPS/TLS).
   - SDP Offer from phone is received, parsed, answered with SDP Answer from `aiortc`, and returned within 1,500 ms.
   - ICE connection transitions through `checking` to `connected` or `completed`.
2. **Media Streaming:**
   - Smartphone rear camera stream (720p @ 15–30 FPS or 480p @ 30 FPS) is successfully received by `aiortc` MediaStreamTrack receiver on the backend.
   - Backend logs confirm received frames (frame count, dimensions, timestamp increments) without unhandled exceptions.
3. **Bidirectional DataChannel:**
   - WebRTC DataChannel `vista-control` opens successfully.
   - Phone sends ping message; backend echoes pong with latency metric.
   - Backend sends test alert; phone UI renders and speaks alert.
4. **Connection State & Error UI:**
   - UI clearly shows `Disconnected`, `Connecting`, `Connected`, or `Reconnecting`.
   - Actionable diagnostics displayed on screen if camera permissions are denied or signaling times out.
   - Clean shutdown: closing phone tab cleans up `aiortc` peer connection without orphan threads or locked camera resources on phone.

---

### 11. Acceptance Criteria for Controlled Indoor Room-Exit Demonstration (Phase 6)

The following test scenarios specify expected system behavior and safe failure behavior during controlled indoor navigation evaluations:

#### Scenario 1: Clearly Visible Doorway
- **Test Condition:** User stands 4–6 meters from an unobstructed, clearly visible open or closed door. User states: *"Guide me on how to exit this room."*
- **Expected Behavior:** System identifies doorway, estimates unobstructed floor corridor, issues initial instruction (e.g., *"Doorway visible straight ahead. Move forward three paces cautiously."*), reassesses at each step, and vocalizes arrival when within 1 meter.
- **Safe Failure Behavior:** If door recognition score < 0.60, system does not fabricate a path; prompts user to pan camera or approach cautiously.

#### Scenario 2: Doorway Partially Obscured by Furniture
- **Test Condition:** Doorway visible in background, but a chair or coffee table partially encroaches on the direct line of sight.
- **Expected Behavior:** System recognizes doorway header/frame, identifies furniture bounding box, estimates an offset traversable corridor, and guides user around obstacle (e.g., *"Doorway ahead. Bear slightly right to clear a chair."*).
- **Safe Failure Behavior:** If clearance between furniture and wall is narrower than estimated body width, system stops the user: *"Passage blocked by furniture. Please pause while I evaluate alternatives."*

#### Scenario 3: Obstacle Appears in Candidate Path
- **Test Condition:** While user is actively following a guidance step, a dynamic obstacle (e.g., person walks into corridor, or an object is placed in path).
- **Expected Behavior:** System's proactive hazard logic triggers immediate preemption: *"Stop. Obstacle detected in path."* Navigation session transitions to `PAUSED_REASSESSING`. Path estimator recalculates.
- **Safe Failure Behavior:** If no alternative traversable path exists, user is told to remain stationary.

#### Scenario 4: Doorway Disappears from View
- **Test Condition:** User pans phone away from target exit (>45° off-axis) during walking.
- **Expected Behavior:** Navigation engine flags `destination_lost`, suppresses forward progress instructions, and instructs: *"Doorway is no longer in view. Stop and pan slowly to your [left/right]."*
- **Safe Failure Behavior:** Never assumes destination position blindly without visual confirmation.

#### Scenario 5: Ambiguous Room with Multiple Exits
- **Test Condition:** Room contains two distinct exit doors (e.g., hallway door and closet door).
- **Expected Behavior:** System identifies both candidates, suppresses immediate navigation, and asks clarifying question: *"I see two doors: one to your left and one straight ahead. Which exit would you like?"*
- **Safe Failure Behavior:** If user response is unclear, system holds navigation in `UNCERTAIN` state.

#### Scenario 6: Poor Lighting or Unusable Camera View
- **Test Condition:** Lights dimmed or camera view obscured by hand/fabric.
- **Expected Behavior:** System immediately detects low brightness / extreme blur, pauses guidance, and announces: *"Visual clarity too low for navigation. Please pause and check lighting or camera lens."*
- **Safe Failure Behavior:** Total refusal to issue movement vectors in degraded visual conditions.

#### Scenario 7: WebRTC Interruption During Guidance
- **Test Condition:** Wi-Fi drops or WebRTC peer connection transitions to `disconnected` mid-navigation.
- **Expected Behavior:** Smartphone client catches connection drop within 2.5 seconds, sounds urgent disconnect chime, and announces: *"Connection lost. Please stop moving immediately."*
- **Safe Failure Behavior:** Client halts all active audio directions and refuses user movement cues until connection is fully restored.

> [!CAUTION]
> Passing these controlled indoor evaluation scenarios demonstrates algorithmic prototype feasibility. **It does NOT prove that the system is safe for independent, unguided real-world mobility.**

---

### 12. Privacy and Security Requirements

- **SEC-001 (Local-Only Data Residency):** For the hackathon prototype, camera feeds and microphone streams must be processed locally on the laptop; raw video frames must never be saved to public cloud storage or unencrypted third-party disks.
- **SEC-002 (Browser Secure Contexts):** Mobile browsers block `getUserMedia` camera/microphone access on non-localhost origins unless served over HTTPS. The laptop must serve the frontend and signaling over local TLS (e.g., self-signed certificates or local root CA via `mkcert`).
- **SEC-003 (Access Control on Local LAN):** The signaling server should reject unknown origin headers and require an optional pre-shared session token or PIN to prevent unauthorized devices on the local Wi-Fi from tapping the feed.
- **SEC-004 (Transient Frame Retention):** Captured video frames must reside strictly in volatile memory (RAM/GPU buffers) for inference and immediately discarded. No continuous disk recording of bystander imagery.

---

### 13. Safety Limitations and Failure Scenarios

> [!CAUTION]
> **Experimental Prototype Disclaimer:**
> VISTA is an assistive technology demonstration developed for research and hackathon evaluation. **It is NOT a certified medical device, mobility aid, or safety apparatus.**
> - It must NEVER be used as a replacement for a white cane, guide dog, or trained human guide.
> - It does NOT guarantee obstacle detection, drop-off detection (curbs/stairs), collision avoidance, or spatial safety.
> - Monocular smartphone cameras cannot provide certified metric depth or guarantee detection of floor-level drop-offs or transparent glass hazards.

#### Identified Failure Modes & Handlers:
1. **Low Light / Motion Blur:** Camera frames degrade. *Behavior:* System emits an auditory advisory: *"Visual confidence low due to low lighting or motion. Please pause."*
2. **Wi-Fi Packet Loss / Congestion:** Video stalls. *Behavior:* Backend detects delayed frames; DataChannel heartbeat fails; frontend notifies user immediately to halt.
3. **Thermal / Compute Throttling:** Laptop throttles, frame processing drops below 1 FPS. *Behavior:* Navigation engine increases pausing intervals: *"Checking path ahead; please pause a moment."*
4. **False Negatives (Missed Obstacle):** Transparent glass doors or low-contrast obstacles may not register. *User expectation must be reinforced by onboarding documentation and disclaimer.*

---

### 14. Dependencies, Assumptions, and External Services

#### Dependencies
- **Client Runtime:** Modern mobile browser (Chrome for Android v115+, Safari for iOS v16+) with WebRTC, WebSockets, and Web Audio/Speech synthesis support.
- **Server Runtime:** Python 3.10+ on Windows 11 / Linux with `fastapi`, `uvicorn`, `aiortc`, `av` (PyAV), and `websockets`.
- **Hardware Resources:** Laptop with minimum 16 GB RAM and 4 GB VRAM (e.g., NVIDIA RTX 3050/4050 or equivalent) or modern multi-core CPU.

#### Assumptions
- Phone and laptop are associated with the same Wi-Fi SSID / subnet allowing direct peer-to-peer UDP/TCP communication.
- Camera access will be granted by the user upon browser prompt.
- No heavy commercial cloud dependencies are strictly required for baseline WebRTC connectivity and local processing. If external LLM/VLM APIs are integrated later (e.g., OpenAI, Google Gemini, Anthropic), an active Internet gateway will be needed on the laptop.

---

### 15. Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **Local Wi-Fi AP Client Isolation** | High (Blocks WebRTC peer connection) | Medium | Use a dedicated mobile hotspot or travel router without client isolation enabled. |
| **Mobile Browser HTTPS Requirement** | High (Blocks camera access) | High | Generate local trusted certificates with `mkcert` or configure reverse proxy with TLS. |
| **VRAM Overflow during AI Inference** | High (Process crash) | Medium | Enforce strict batch size of 1, quantize local models (INT8/FP16), or separate lightweight obstacle models from heavier VLM queries. |
| **Audio Playback Autoplay Restriction** | Medium (Browser mutes alert) | High | Require single tap / "Start VISTA" gesture at app launch to unlock Web Audio API context. |
| **Stale Video Frames Leading to Inaccurate Guidance** | High (Guiding user on outdated view) | Medium | Implement strict frame timestamp checks; invalidate guidance if frame latency >1,000 ms. |

---

### 16. Explicit Out-of-Scope Features (Hackathon Prototype)

The following features are **explicitly out-of-scope** for the current prototype:
1. Custom hardware, smart glasses, or embedded microcontrollers (Raspberry Pi/ESP32).
2. Outdoor GPS-based turn-by-turn navigation and street crossing assistance.
3. Rapid drop-off / staircase descent detection (requires depth sensors/LiDAR).
4. Multi-user collaborative sessions or cloud fleet management.
5. Biometric facial recognition or personal identification databases.
6. Offline model training or on-device mobile training.

---

### 17. Hackathon Demonstration Success Criteria

The prototype will be considered an unqualified success at the hackathon if:
1. **Live WebRTC Pipeline:** The smartphone browser establishes an instantaneous WebRTC link to the laptop backend over local Wi-Fi without manual IP/port tweaking during the demo.
2. **Real-Time Video Ingest:** Clean rear-camera video is continuously received and monitored on the backend dashboard.
3. **Proactive Hazard Alert:** Placing an obstacle (e.g., chair/box) in the walking path triggers a spoken verbal alert on the phone in under 1.5 seconds with proper cooldown deduplication.
4. **Controlled Room-Exit Navigation:** When asked *"Guide me on how to exit this room"*, VISTA identifies a visible doorway, estimates a traversable path around a placed obstacle, and provides incremental, cautious voice guidance with real-time scene reassessment.
5. **Interactive Inquiry:** Asking a spoken question (e.g., *"What is on the table to my right?"*) produces a coherent contextual response played back on the smartphone.
6. **Robust Recovery:** Intentionally toggling Airplane mode on the phone produces an immediate audio disconnect notification, and toggling it back recovers the session automatically.
