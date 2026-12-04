# Courtney AI — Proposed Architecture

> **Status: draft.** This document records the current architecture direction. It is not a claim that these components have been implemented or benchmarked.

## 1. Architectural direction

The first version should use a **modular monolith**: one Python application with clear internal boundaries. Separating the UI, model runtime, or voice pipeline into separate processes is deferred until measurements demonstrate a real need.

This keeps installation, debugging, and state management simpler while allowing modules to be replaced independently.

## 2. High-level flow

```text
User input (text / push-to-talk)
              |
              v
        Desktop UI
              |
              v
      Core / Orchestrator
         |          |
         v          v
  Deterministic   AI Provider
    Intent path   (optional)
         |          |
         +-----+----+
               v
        Tool Request
               |
               v
         Policy Engine
               |
       approval required?
          /        \
        yes         no
         |           |
         v           |
   User approval     |
         |           |
         +-----+-----+
               v
         Tool Adapter
               |
               v
       Result + Audit Log
               |
               v
       Assistant Response
```

The UI displays requests and status; it does not make security decisions or invoke privileged tools directly.

## 3. Modules and responsibilities

### Desktop UI
- Proposed first prototype: PySide6.
- Floating widget, system tray, global shortcut, settings, and status.
- Displays microphone state and permission/approval prompts.
- Supports Quiet, Focus, Gaming, and Muted modes.
- Must not bypass the policy engine.

### Core / orchestrator
- Accepts normalized user input.
- Routes known commands through deterministic handlers.
- Invokes an AI provider only when language understanding or generation is useful.
- Tracks task state, failures, retries, and final results.
- Converts model suggestions into validated tool requests.

### Policy engine
- Evaluates tool identity, arguments, scope, risk, and required approval.
- Is the final authority for whether an operation may run.
- Denies unknown tools and out-of-scope requests by default.
- Does not rely on an LLM to decide its own permissions.

### Tool registry and adapters
- Exposes small tools with explicit input/output schemas.
- Starts with low-risk, reversible operations.
- Uses allowlists for applications and file locations.
- Does not expose unrestricted shell access or arbitrary code execution in the initial release.

### AI provider interface
- Hides runtime-specific details behind a replaceable interface.
- Candidate local runtimes for evaluation include llama.cpp and Ollama.
- Model selection and quantization remain open until benchmarks are complete.
- Deterministic commands must not require a model to be loaded.

### Voice layer
- Begins with push-to-talk and replaceable STT/TTS interfaces.
- Persian and English quality must be tested on real target-device recordings.
- Wake-word activation is deferred until accuracy, false activations, latency, and resource use are measured.
- Microphone state must always be visible and immediately controllable.

### Memory and storage
- SQLite is the current first-choice local store.
- Store settings, user-approved preferences, and recoverable task state.
- FTS5 may be added if text search is needed.
- Vector memory and automatic long-term summarization are not required for the first version.
- Export and deletion controls must be part of the design.

### Audit
- Records action time, tool, request summary, permission level, approval, and result.
- Avoids storing passwords, API keys, or unnecessary sensitive content.
- Must be readable by the user.

## 4. Conceptual contracts

The following names describe intended boundaries; concrete schemas will be designed and tested during implementation.

- **UserInput:** text, source, timestamp, conversation/task identifier.
- **Intent:** intent name, extracted parameters, confidence, detection source.
- **ToolRequest:** tool identifier, validated arguments, purpose, requested risk level.
- **ApprovalRequest:** plain-language explanation, exact impact, scope, approve/deny choices.
- **ToolResult:** success/failure, bounded output, audit identifier.
- **AssistantResponse:** user-facing text, task status, actions actually completed.

## 5. Operating modes

- **Active:** normal user-requested interaction.
- **Quiet:** no proactive conversation; manual requests remain available.
- **Focus:** suppress or reduce nonessential prompts.
- **Gaming:** stop proactive behavior and unload or terminate heavy model processes; keep only lightweight deterministic functions where practical.
- **Muted:** stop microphone input and all voice activation.

Muted and Gaming take priority over ordinary behavior. Initial game detection should use manual control or an explicit process allowlist, not continuous screen surveillance.

## 6. Candidate technology choices

| Area | Current direction | Decision status |
|---|---|---|
| Main language | Python | Preferred, not yet validated in implementation |
| Desktop UI | PySide6 | First prototype candidate |
| Architecture | Modular monolith | Preferred for v1 |
| Local storage | SQLite | First-choice candidate |
| Local inference | llama.cpp / Ollama | Benchmark required |
| STT | faster-whisper / Vosk / sherpa-onnx | Compare; not selected |
| TTS | Piper and other licensed Persian options | Availability and quality unverified |
| Wake word | Deferred | Not in initial prototype |

Technology choices may change when tests provide evidence.

## 7. Hardware strategy

The first target class is Windows 11 with approximately 16 GB RAM and 6 GB VRAM. This requires conservative model sizing and explicit resource management.

- Load models only when needed.
- Keep simple commands independent of LLM inference.
- Benchmark CPU-only and GPU-offload configurations.
- Measure RAM, VRAM, first-token latency, generation speed, thermals, and stability.
- In Gaming Mode, unload or terminate model processes rather than merely lowering priority.
- If local inference is too slow or resource-intensive, ship a useful deterministic core first.

## 8. Deferred architecture

The following are intentionally postponed:
- multi-process IPC and service decomposition;
- always-on wake-word activation;
- proactive monitoring;
- automatic external-model delegation;
- iPhone companion application;
- vector memory and complex agent planning.

They should be reconsidered only when a demonstrated user need and a safe implementation path exist.
