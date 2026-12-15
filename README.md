# Dwane Kimbrough (`dwfirst`)

**Systems Architect · DSP & Local-AI Builder · Speculative Hardware Designer**

I design system architectures, build working software on constrained hardware, and write detailed engineering specifications for autonomous compute and physical-world interfaces.

My background spans music production, audio engineering, and hands-on electronics repair. That shapes how I build: every system—whether a zero-latency C++17 audio plugin, a tick-level trading terminal, or a cold-climate compute habitat—is defined by hard physical, thermal, and latency budgets before a single abstraction is added.

I work in a human-directed, AI-assisted engineering loop: I define the architecture, constraints, failure modes, and acceptance criteria; LLM tools accelerate implementation and documentation; everything that ships is compiled, stress-tested, and validated by me on real hardware and live data.

---

### 1. Shipped Software & Active Builds

| Project | What It Is | Stack & Status |
| :--- | :--- | :--- |
| **[HitHand-Audio](https://github.com)** | Boutique zero-latency VST3 audio suite (`Hithand1` channel strip, `Hithand2` vocal reverb, `Hithand3` psychoacoustic master/translation analyzer). Zero runtime bloat, no DRM. | C++17, CMake, Win x64 VST3 · **Active Release (`v1.0`, MIT)** |
| **[bybit-hft-impulse-bot](https://github.com)** | Semi-automated HFT scalping terminal for Bybit perpetual futures catching micro-rebounds after liquidation cascades. Includes `RiskGuard`, throttled REST proxy, and server-side SL. | Python 3.11+, `asyncio`, `PyQt6`, `pybit` V5 · **Working Prototype (MIT)** |
| **IRIS (`v4.4`)** *(Private)* | Portable local-first AI brain running strictly on CPU without cloud dependencies. Features multi-layer memory (`rubert-tiny2` + Chroma), KV-cache rollback dream cycles, and sandboxed code self-inspection. | Python 3.12, `llama.cpp` (GGUF), Chroma, Native HTTP/SSE · **Active Private System** |

---

### 2. Engineering Specifications & Hardware Blueprints

*Full architectural specs, component topologies, power/thermal budgets, and maturity tags (`[COTS]`, `[PROTO]`, `[CONCEPT]`). No implementation code.*

| Repository | Scope | Maturity |
| :--- | :--- | :--- |
| **[daxsi-explorer](https://github.com/dwfirst/daxsi-explorer)** | Kinetic field-science lab on Cybertruck: 448 GB VRAM edge NVIDIA cluster, snapshot hyperspectral sensors, Starlink orbital validation. | Engineering Spec · **TRL 2–3** |
| **[simbiosis_homes](https://github.com)** | Modular cold-climate residential habitat heated by waste heat from a hot-swappable AI compute spine with greenhouse integration. | Architectural Spec · **Concept** |
| **[mobile_server_book](https://github.com/dwfirst/mobile_server_book)** | Portable, fanless, off-grid server node for local hosting and storage. Includes BOM, thermal limits, and trade-offs. | Hardware Spec · **Concept** |
| **[law_nod](https://github.com)** | Air-gapped local multi-tier LLM cluster (`14B` → `70B` → `120B`) with Qdrant RAG and Firecracker MicroVM airlock for confidential legal/domain auditing. | System Spec · **TRL 1–2** |
| **[cascade](https://github.com)** | Self-correcting multi-agent Telegram debate orchestration engine (`Decomposer` → `Advocate`/`Critic` → `Judge` → `Strategy Memory`). | Architecture Spec · **Concept** |
| **[strato_eye](https://github.com)** | High-altitude stratospheric HAPS platform with 360° edge NPU vision cluster and air-gapped local SLM core. | Aerospace Spec · **TRL 2** |
| **[cryo_quantum_node](https://github.com)** | Mobile, radiation-shielded 77 K NV-diamond hybrid compute and optical DC bridge unit. | Hardware Spec · **TRL 2** |
| **[Camera_multiverse](https://github.com)** | 5-layer concentric cryogenic sensor array (77 K LN2 veto + solid-state CEvNS recoil core) for physical entropy harvesting. | Applied Physics Spec · **TRL 1–2** |
| **[quantum_sim](https://github.com)** | Dual-track sim-to-real robotics curriculum and four-cluster entropy calibration blueprint for embodied AI. | System Spec · **TRL 1–2** |
| **[ai_module_cyberpunk](https://github.com)** | Industrial and brand concept for a luxury 4-smartphone local compute swarm dock aimed at flagship OEM R&D (Google, Apple, Samsung). | Brand / HW Concept · **v0.1** |

---

### 3. Umbrella Architectures, Design Fiction & Hypotheses

| Repository | Scope | Maturity |
| :--- | :--- | :--- |
| **[COGNITIVE_HAVEN](https://github.com)** | Umbrella topology for grid-independent distributed operator nodes across four passport jurisdictions ("Matrices"). | Umbrella Blueprint · **TRL 1–2** |
| **[ARCH-MONOLITH](https://github.com)** | EMP-proof, self-powered underground computing bunker using passive mechanics, cryostat core, and FSOC laser uplinks. | Speculative Design · **Concept** |
| **[hexacore-monolith](https://github.com)** | Six heterogeneous chiplets (`CPU`, `GPU`, `2× NPU`, `2× DDR7`) in hexagonal symmetry around a shared UCIe/L4 central hub. | Processor Concept · **Design Fiction** |
| **[AI-NATIVE-OS](https://github.com)** | Model-agnostic OS architecture separating an immutable Linux host, root-isolated container sandboxes, and an ephemeral Wayland UI. | OS Concept · **Outline** |
| **[matrix_v01](https://github.com/dwfirst/matrix_v01)** | Structured philosophical and economic hypothesis examining biological cognitive diversity as a binding constraint on ASI scaling. | Analytical Essay · **Hypothesis** |
| **[H-r](https://github.com)** | Exploratory repository in active development. | **WIP** |
$readme = "D:\done_it_project\dwfirst\README.md"; $u = "https://shields.io"; $block = @"
---

### Stack & Tooling

**Audio DSP & Native Systems**  
![C++17]($u/C%2B%2B17-00599C?style=flat-square&logo=cplusplus&logoColor=white) ![CMake]($u/CMake-064F8C?style=flat-square&logo=cmake&logoColor=white) ![VST3]($u/VST3-18181B?style=flat-square&logo=steinberg&logoColor=white)

**Local AI & Memory Engines**  
![Python]($u/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![llama.cpp]($u/llama.cpp-18181B?style=flat-square&logo=meta&logoColor=white) ![Chroma]($u/Chroma-FF6B35?style=flat-square&logo=databricks&logoColor=white)

**Execution, UI & Tooling**  
![asyncio]($u/asyncio-2B5B84?style=flat-square&logo=python&logoColor=white) ![PyQt6]($u/PyQt6-41CD52?style=flat-square&logo=qt&logoColor=white) ![Bybit]($u/Bybit-F7A600?style=flat-square&logo=bitcoin&logoColor=black) ![Git]($u/Git-F05032?style=flat-square&logo=git&logoColor=white)

---
"@; $text = Get-Content $readme -Encoding UTF8 -Raw; $text = [regex]::Replace($text, '(?s)---\s*### Stack & Tooling.*?---', $block); Set-Content $readme -Value $text -Encoding UTF8; Select-String -Path $readme -Pattern "shields.io"



### How I Work

* **Generative framing, diagnostic debugging:** I start from system topology, physical metaphors, and hard constraints—and switch to strict causal root-cause analysis when testing or breaking a build.
* **No hidden maturity:** Every repository explicitly separates what is `[COTS]` (buildable today), `[PROTO]` (lab-validated), and `[CONCEPT]` (speculative architecture).
* **Hardware-first realism:** Thermal dissipation, power envelopes, latency, and offline autonomy take priority over cloud abstractions.

---

### Licensing & Contact

* **Open-Source Software (`HitHand-Audio`, `bybit-hft-impulse-bot`):** Licensed under **MIT**.
* **Architectural Specifications & Design Fiction:** Licensed under **CC BY-NC-SA 4.0** (free for non-commercial study and prototyping with attribution; commercial deployment requires a separate agreement).
* **Contact:** Open an issue on any repository if you are working on low-latency audio DSP, local-first AI memory systems, or edge compute hardware.
