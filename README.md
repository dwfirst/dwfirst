# Dwane Kimbrough (dwfirst)
### Systems Architect · Speculative Designer · AI Workflow Engineer

I build interconnected system architectures, local-first AI runtimes, and speculative engineering blueprints. 

My work spans two parallel tracks: **working software** built under strict hardware constraints, and **structured architectural lore**—a unified ecosystem of engineering specifications and design fiction exploring autonomous compute, embodied AI, and human-machine symbiosis.

Rather than treating AI models as black-box generators, I use a disciplined, multi-model workflow: I define the topology, physical constraints, and failure modes, while using LLMs as specialized tools for decomposition, stress-testing, and implementation. Every line of shipped code and every architectural claim is audited against real-world limits.

---

### Ecosystem & Repository Map

All repositories in this profile are parts of a single connected topology (**COGNITIVE_HAVEN**) and are explicitly tagged by maturity (`[COTS]`, `[PROTO]`, `[CONCEPT]`, TRL):

#### 1. Working Software & Prototypes
* **[bybit-hft-impulse-bot](https://github.com/dwfirst/bybit-hft-impulse-bot)** — Semi-automated HFT scalping terminal for Bybit V5 (`Python`, `asyncio`, `PyQt6`, `websockets`). Features tick-level momentum detection, twin order execution, persistent `RiskGuard`, and REST throttling.
* **Private Local AI Runtime (v4.4)** *(Unpublished personal system)* — A fully portable, offline-first cognitive assistant engineered to run smoothly on constrained 2-core CPU hardware without a discrete GPU. Key engineering highlights:
  * **Zero-Waste Reflection Loop:** Background memory consolidation using CPU cosine-similarity filtering (`rubert-tiny2-onnx`), low-level `llama.eval` token probing, `P_top1` early-exit gates, and direct KV-cache rollback (`kv_cache_seq_rm`).
  * **Multi-Tier Memory & Compaction:** Automated context window summarization paired with hybrid vector/weight retrieval.
  * **Isolated Tooling:** AST-validated local code execution sandbox with strict timeouts and a scriptless, one-way web search gateway.

#### 2. Cognitive & Software Architectures (`[CONCEPT]` / `[PROTO]`)
* **[cascade](https://github.com/dwfirst/cascade)** — Orchestration blueprint for a self-correcting Socratic debate engine (*Decomposer → Advocate/Critic → Judge*) with outcome-based strategy memory.
* **[AI-NATIVE-OS](https://github.com/dwfirst/AI-NATIVE-OS)** — Conceptual specification for a sandboxed, model-agnostic operating environment.

#### 3. Speculative Hardware, Habitats & Field Systems (`TRL 1–3`)
* **[COGNITIVE_HAVEN](https://github.com/dwfirst/COGNITIVE_HAVEN)** — The umbrella architecture linking autonomous operator nodes, jurisdictional neutrality ("The Four Matrices"), and human-AI coordination protocols.
* **[daxsi-explorer](https://github.com/dwfirst/daxsi-explorer)** — Engineering spec for a mobile, sensor-dense field laboratory (hyperspectral, LiDAR, edge NVIDIA cluster, thermal harvesting, orbital uplink).
* **[simbiosis_homes](https://github.com/dwfirst/simbiosis_homes)** — Modular cold-climate residential architecture heated by waste energy from embedded compute clusters.
* **[quantum_sim](https://github.com/dwfirst/quantum_sim)** — Dual-track curriculum and calibration blueprint for embodied AI transitioning from deterministic environments to high-entropy physical reality.
* **[mobile_server_book](https://github.com/dwfirst/mobile_server_book)** & **[ai_module_cyberpunk](https://github.com/dwfirst/ai_module_cyberpunk)** — Fanless portable node designs and industrial brand concepts for local multi-device compute.
* **[ARCH-MONOLITH](https://github.com/dwfirst/ARCH-MONOLITH)**, **[hexacore-monolith](https://github.com/dwfirst/hexacore-monolith)**, **[cryo_quantum_node](https://github.com/dwfirst/cryo_quantum_node)**, **[Camera_multiverse](https://github.com/dwfirst/Camera_multiverse)**, **[strato_eye](https://github.com/dwfirst/strato_eye)** — Hardened infrastructure, cryogenic sensor arrays, and high-altitude relay concepts.

#### 4. Structured Hypotheses
* **[matrix_v01](https://github.com/dwfirst/matrix_v01)** — Analytical inquiry into biological cognitive diversity as a potential bottleneck for future superintelligence, complete with ethical hard stops and counter-arguments.

---

### Engineering Principles

* **Honest Maturity & Limits:** Every concept repository separates commercially available tech (`[COTS]`) from speculative placeholders (`[CONCEPT]`) and includes explicit `LIMITATIONS.md` or `OPEN_QUESTIONS.md` sections.
* **Constraints First:** Real architecture emerges from limits—whether it is a 2-core CPU thermal envelope, exchange rate limits, or off-grid power budgets.
* **Symbiotic Co-Creation:** Full transparency on human-AI collaboration. Ideas, system topology, and final verification belong to the author; models serve as structured sparring partners and code generators.
* **Dual Licensing:** Public specifications are open for non-commercial study and prototyping under **CC BY-NC-SA 4.0**, while commercial integration requires a separate agreement.

---

### Technical Stack

* **Core & Async:** Python 3.11/3.12, `asyncio`, `websockets`, native HTTP/SSE servers
* **Local Inference & RAG:** `llama.cpp` (low-level eval & KV-cache control), `ONNX Runtime`, `ChromaDB`
* **UI & Trading:** `PyQt6`, `qasync`, `pybit` (Bybit V5 API), custom HTML/JS interfaces
* **Systems & Hardware:** Portable Windows/Linux environments, WMI telemetry, physical prototyping & electronics repair

---

### Contact

Open to thoughtful discussions on local-first AI memory architectures, constrained-hardware inference, and speculative systems design. Feel free to open an issue in any repository or reach out directly via `[твой контакт]`.
