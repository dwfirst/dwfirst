# Dwane Kimbrough (`dwfirst`)

**Systems Architect · Technical Specifier · R&D Prototyper**

I design system architectures, write engineering specifications, and build working prototypes using AI-assisted development workflows. My background is outside traditional software engineering (music, media, hardware repair), which shapes how I approach problems: I focus on system topology, failure modes, and physical constraints before looking at implementation details.

I do not position myself as a traditional line-by-line software engineer. My role is **architectural direction, constraint definition, and validation**: I define what a system needs to do, orchestrate LLM agents to generate the implementation, and test the output against real APIs, hardware limits, and edge cases.

---

### Work Modes & Repository Index

This profile contains four distinct types of work. Every repository is labeled with its actual maturity level and Technology Readiness Level (TRL).

#### 1. Working Code & Prototypes
*Functional codebases built via human-AI co-development, validated with test suites (`pytest`) or live telemetry.*

| Repository | Description | Stack / Status |
| :--- | :--- | :--- |
| **[bybit-hft-impulse-bot](https://github.com/dwfirst/bybit-hft-impulse-bot)** | Semi-automated terminal for scalping Bybit perpetual futures on tick-level liquidation rebounds. Includes RiskGuard, rate-limiting, and server-side SL. | Python 3.11, `asyncio`, `PyQt6`, `pybit` V5 · **Prototype (MIT)** |
| **IRIS** *(Private)* | Local-first AI companion with three-layer memory (working / vector / long-term), compaction, and reflection loops running on constrained hardware (2-core CPU). | Python, `llama-cpp`, `Chroma` · **Active Private Build** |

#### 2. Engineering Specifications & System Blueprints
*Detailed architectural documents, BOMs, power/thermal budgets, and trade-off analyses. No implementation code.*

| Repository | Domain | Maturity |
| :--- | :--- | :--- |
| **[daxsi-explorer](https://github.com/dwfirst/daxsi-explorer)** | Kinetic field-science laboratory on Cybertruck: edge NVIDIA cluster (448 GB VRAM baseline), hyperspectral sensor matrix, Starlink orbital validation. | Spec · **TRL 2–3** |
| **[simbiosis_homes](https://github.com/dwfirst/simbiosis_homes)** | Modular cold-climate residential habitat heated by waste heat from an embedded, swappable AI compute spine with greenhouse integration. | Spec · **Concept** |
| **[mobile_server_book](https://github.com/dwfirst/mobile_server_book)** | Portable, fanless, off-grid server node for local hosting and storage without cloud dependencies. Includes BOM and thermal trade-offs. | Spec · **Concept** |
| **[cascade](https://github.com/dwfirst/cascade)** | Orchestration layer for a self-correcting Telegram debate engine (Decomposer → Advocate/Critic → Judge → Strategy Memory). | Spec · **Concept** |
| **[ai_module_cyberpunk](https://github.com/dwfirst/ai_module_cyberpunk)** | Industrial & brand concept for a 4-smartphone local compute swarm dock aimed at flagship OEM R&D (Google, Apple, Samsung). | Brand / HW Spec · **v0.1** |
| **[quantum_sim](https://github.com/dwfirst/quantum_sim)** | Dual-track curriculum and habitat blueprint for embodied AI sim-to-real calibration across four entropy regimes. | Spec · **TRL 1–2** |
| **[cryo_quantum_node](https://github.com/dwfirst/cryo_quantum_node)** | Mobile, radiation-shielded 77 K NV-diamond hybrid compute and optical DC bridge specification. | Spec · **TRL 2** |
| **[Camera_multiverse](https://github.com/dwfirst/Camera_multiverse)** | 5-layer concentric cryogenic sensor array (LN2 veto, CEvNS recoil core) for physical entropy harvesting. | Spec · **TRL 1–2** |
| **[strato_eye](https://github.com/dwfirst/strato_eye)** | High-altitude stratospheric persistent observation and relay platform specification. | Spec · **Concept** |

#### 3. Umbrella Architectures & Speculative Design
*Long-horizon system topologies combining COTS hardware with speculative physics and design fiction.*

| Repository | Scope | Maturity |
| :--- | :--- | :--- |
| **[COGNITIVE_HAVEN](https://github.com/dwfirst/COGNITIVE_HAVEN)** | Umbrella architecture for distributed, grid-independent operator nodes across four passport jurisdictions ("Matrices"). | Blueprint · **TRL 1–2** |
| **[ARCH-MONOLITH](https://github.com/dwfirst/ARCH-MONOLITH)** | EMP-shielded, self-powered underground computing bunker blueprint using passive mechanics and FSOC uplinks. | Design Fiction · **Concept** |
| **[hexacore-monolith](https://github.com/dwfirst/hexacore-monolith)** | Speculative hexagonal chiplet architecture around a shared central hub. | Design Fiction · **Concept** |
| **[AI-NATIVE-OS](https://github.com/dwfirst/AI-NATIVE-OS)** | Conceptual OS with isolated agent execution sandboxes and a model-agnostic cognitive core. | Design Fiction · **Concept** |

#### 4. Structured Hypotheses & Domain Notes
*Analytical essays and exploratory repositories.*

* **[matrix_v01](https://github.com/dwfirst/matrix_v01)** — Structured hypothesis examining whether large-scale AI systems face a binding constraint in biological cognitive diversity rather than raw compute.
* Other repositories in progress: **[H-r](https://github.com/dwfirst/H-r)**, **[law_nod](https://github.com/dwfirst/law_nod)**, **[HitHand-Audio](https://github.com/dwfirst/HitHand-Audio)**.

---

### Engineering Methodology

My workflow separates architectural thinking from code generation:

1. **System Framing & Constraints:** Define the topology, interfaces, failure modes, and physical/financial limits before any code is written.
2. **AI-Assisted Execution:** Use frontier LLMs (Gemini, DeepSeek, Cursor) as implementation engines to draft modules, write documentation, and explore edge cases.
3. **Diagnostic Auditing:** Verify generated systems through root-cause analysis ("why did this break under load?") rather than blind prompt iteration.
4. **Hardware Grounding:** Practical experience with soldering, wiring, and physical electronics repair informs all hardware and thermal budgets.

---

### Prototype Tooling

Technologies used across working prototypes and test environments:

![Python](https://shields.io)
![asyncio](https://shields.io)
![PyQt6](https://shields.io)
![llama-cpp](https://shields.io)
![Chroma](https://shields.io)
![Streamlit](https://shields.io)
![Bybit](https://shields.io)
![Git](https://shields.io)

---

### Licensing & Collaboration

* **Software Prototypes:** Released under **MIT** (see individual repositories).
* **Architectural Specifications & Concepts:** Released under **CC BY-NC-SA 4.0** (free for non-commercial study and prototyping with attribution). Commercial deployment or integration requires a separate licensing agreement.
* **Contact:** Open an issue in any relevant repository if you are working on local-first AI, edge compute hardware, or multi-agent orchestration.
