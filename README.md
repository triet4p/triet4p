<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:1a1b27,100:2563eb&height=180&section=header&text=Hi%20there,%20I'm%20Triet%20👋&fontSize=38&fontColor=ffffff&fontAlignY=38" width="100%" alt="Header Banner" />
</p>

<p align="center">
  <a href="https://readme-typing-svg.demolab.com">
    <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2800&pause=1000&color=38BDF8&center=true&vCenter=true&width=620&height=40&lines=AI+Engineer+%C2%B7+Physical+AI+%26+Robotics;Autonomous+Multi-Agent+Systems+%26+Memory;High-Throughput+Lakehouse+%26+Knowledge+Graphs;Frontier+AI+Under+Real-World+Physical+Constraints" alt="Typing Subtitle" />
  </a>
</p>

<p align="center">
  <a href="https://trietlm0306portfolio.vercel.app" target="_blank">
    <img src="https://img.shields.io/badge/Portfolio-trietlm0306-blue?style=flat-square&logo=vercel" alt="Portfolio"/>
  </a>
  <a href="mailto:trietlm0306@gmail.com">
    <img src="https://img.shields.io/badge/Email-trietlm0306%40gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white" alt="Email"/>
  </a>
  <a href="https://github.com/triet4p">
    <img src="https://img.shields.io/badge/GitHub-triet4p-181717?style=flat-square&logo=github" alt="GitHub"/>
  </a>
</p>

---

### 🧠 About Me

- 🔭 **Physical AI & Robotics:** Training Vision-Language-Action (VLA) models and Imitation Learning policies (ACT, Diffusion Policy) on physical hardware (**SO-ARM-101**) with synchronized multi-camera pipelines.
- 🧠 **Agentic AI & Cognitive Memory:** Building autonomous Multi-Agent Systems (MAS) with planning-first reasoning, dynamic skill routing, and long-term memory architectures (epistemic integrity, MCP & A2A protocols).
- ⚙️ **High-Performance Data Architecture:** Designing high-throughput data lakes (Databricks Delta Lake, Apache Spark) and semantic Knowledge Graphs (SPARQL, Jena Fuseki).
- 🏆 **Grand Prize Winner:** Microsoft Agent Hackathon (Tokyo Electron Device / Microsoft Enterprise Division) — Multi-sensor robot anomaly diagnostics achieving 0.95 F1-score.
- 🎓 **Background:** Computer Science graduate from Hanoi University of Science and Technology (**HUST K67**) with Distinction (CPA: 3.78/4.0); 2x National Mathematical Olympiad Prize Winner.

---

### 🛠️ Tech Stack Matrix

<p align="center">
  <img src="https://skillicons.dev/icons?i=py,rust,ts,java,cpp,c,postgres,fastapi,docker,kubernetes,linux,git" alt="Core Technologies" /><br/><br/>
  <img src="https://skillicons.dev/icons?i=pytorch,tensorflow,scikitlearn,kafka,dotnet,kotlin,react,tauri,html,css" alt="Frameworks & Tools" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Physical%20AI-SO--ARM--101%20%7C%20LeRobot%20%7C%20VLA-blueviolet?style=flat-square" alt="Physical AI"/>
  <img src="https://img.shields.io/badge/Agentic%20Systems-MCP%20%7C%20A2A%20%7C%20DSPy%20%7C%20LangChain-8A2BE2?style=flat-square" alt="Agents"/>
  <img src="https://img.shields.io/badge/Semantic%20Web-OWL2%20RL%20%7C%20SHACL%20%7C%20SPARQL%20%7C%20Jena-FF6F00?style=flat-square" alt="Semantic Web"/>
  <img src="https://img.shields.io/badge/Data%20Lake-Databricks%20%7C%20Delta%20Lake%20%7C%20Spark-E25A1C?style=flat-square" alt="Data Lake"/>
</p>

---

### 🚀 Featured Projects

Only repositories that are actively maintained are featured here. Archived work is listed separately at the bottom.

#### 🧠 Agentic AI, Memory & Local-First Systems

| Repository | Description | Topics |
|---|---|---|
| [**my-meta-brain**](https://github.com/triet4p/my-meta-brain) | Owner-controlled encrypted second brain for AI agents (.NET 10 / C#): owner-scoped MCP access (26 tools) over single-use tokens and named pipes, DPAPI + AES-256-GCM vault at rest, encrypted backup & restore, selection-scoped export, and content-schema migration with encrypted rollback points. **Released v2.0.1 (Dec 2026): CLI setup + MCP package, `metabrain skills install` with 5 skill packs; no vault/crypto/format change and no Owner UI installer (WPF 1.1.0 is frozen legacy).** | `agent-memory` `mcp` `dotnet` `security` |
| [**mosaic-slm**](https://github.com/triet4p/mosaic-slm) | Research framework for compute-aware multi-agent decision-making on one 16 GB consumer GPU: shared small language model, per-agent private memory (SQLite), and a shared temporal knowledge graph (Kùzu). **Phases 0–2 complete; Phase 3 memory implemented with 0.0% deterministic paired improvement (target ≥5% not met); Phase 4 live vLLM baseline + llama.cpp comparison measured — VRAM above the strict <14.5 GB target, closeout pending; training and RL not started.** | `multi-agent` `slm` `temporal-kg` `research` |

#### 🌐 Knowledge Graphs & Desktop Intelligence

| Repository | Description | Topics |
|---|---|---|
| [**projecta**](https://github.com/triet4p/projecta) | Local-first Windows desktop knowledge workspace (Tauri v2, bundled local services): ontology-backed project graph, source-grounded notes, human-in-the-loop review of AI-extracted candidates, and evidence-backed queries without external runtime dependencies. **Projecta 1.0.1 released Dec 2026 (Windows 10/11 x64), after 1.0.0 in Oct 2026.** | `ontology` `knowledge-graph` `tauri-v2` `local-first` |
| [**codology**](https://github.com/triet4p/codology) | Ontology-as-Code Python framework: entities, relations and business behavior declared once as typed, versioned contracts checked before backend binding; an embedded engine executes policy-checked reads/traversals/Functions/Actions at the host boundary, with approval kept separate from commit. Initial profile is embedded Python + host-owned SQLite (PostgreSQL an optional evaluated lane). **Developer Preview 0.1.0 released (Dec 2026), not yet on PyPI; evidence bounded to local fixtures.** | `ontology` `ontology-as-code` `python` `sqlite` |
| [**evidence-graph**](https://github.com/triet4p/evidence-graph) | Ontology-driven software-engineering intelligence built on Codology: delivery claims traced to verifiable evidence bundles (closed offline bundle, SHA-256 manifest, coverage statement), a deterministic SQLite projection read through typed Codology declarations, and explainable per-task/sprint assessment reports. | `ontology` `knowledge-graph` `evidence-provenance` `python` |

#### 🔬 Latent Space & Representation Learning

| Repository | Description | Topics |
|---|---|---|
| [**latent-anything**](https://github.com/triet4p/latent-anything) | Python framework treating latent space as a first-class object: PCA/UMAP/SAE introspection, steering vectors and activation patching, world-model planning lanes, and bounded-memory streaming pipelines. **v1.0.0 published on PyPI (Sep 2026)**; documented evidence is CPU/synthetic-workload scoped. | `latent-space` `interpretability` `pypi` `python` |
| [**anomaly-representation-learning**](https://github.com/triet4p/anomaly-representation-learning) | Self-supervised representation learning for hard multivariate time-series anomalies: masked prediction, EMA targets, contrastive objectives, and a reproducible benchmark harness. **Sprint 24 closed the synthetic scope (Nov 2026): Sprint 18 verdict UNRESOLVED (no branch met full recovery criteria); few-label head showed no advantage over the no-label population comparator on tested support; supervised RAW readout is a benchmark reference only. Not production-ready; no accuracy/generalization claim for real telemetry.** | `time-series` `anomaly-detection` `self-supervised` `pytorch` |

#### 🛠️ Applied Products & Research Tooling

| Repository | Description | Topics |
|---|---|---|
| [**aegis-f**](https://github.com/triet4p/aegis-f) | Offline-first personal Android expense tracker (Kotlin, Room/SQLite, ONNX): exact whole-dong VND ledger, optional bank-notification review inbox where every bank-derived record needs explicit confirmation, and on-device category suggestions applied only with explicit user acceptance. **Released v1.0.0 (Nov 2026) — privately signed APK + SHA-256 on GitHub Releases; only one notification format parsed, natural bank delivery unverified, no bank-account connection.** | `android` `kotlin` `on-device-ml` `offline-first` |
| [**awesome-swe**](https://github.com/triet4p/awesome-swe) | Policy-gated CLI for Git changes (Rust): verifies a diff against committed policy, approved scope manifests, receipts and rule catalogs — `check` gates, `doctor` lints/replays catalogs, `audit` reports metrics without gating, `receipt capture/verify` freezes evidence, plus a skills-bundle installer. **Released v1.0.3 (Dec 2026) for Windows x64.** | `rust` `cli` `policy-as-code` `developer-tools` |
| [**perlingual**](https://github.com/triet4p/perlingual) | Offline desktop English speaking practice (Tauri + React/TypeScript + Rust): push-to-talk recording transcribed on-device by whisper.cpp, short follow-up questions generated locally by llama.cpp (Qwen2.5-1.5B), and end-of-session assessment grounded in the session's own transcript evidence — no cloud dependency, no pronunciation scoring. | `tauri` `rust` `whisper-cpp` `llama-cpp` `offline-first` |
| lindrax (private) | Private multiproject workspace for a Roblox game ecosystem: submodule index over `general-game-concept` (reusable Roblox/Luau knowledge base) and `first-game` (Schoolverse prototype — Basic/Manual/Automatic Training verified in Studio), with the sculta 3D engine supplying `.glb` assets. | `roblox` `luau` `game-development` |
| [**coding-agent-stacks**](https://github.com/triet4p/coding-agent-stacks) | Reusable rules, skills and subagent definitions for coding-agent workflows, shipped with a PowerShell installer. Configuration payload — not an agent runtime. | `agentic-ai` `developer-tools` `powershell` |
| [**agents-session-explorer**](https://github.com/triet4p/agents-session-explorer) | `ase` — local, read-only index over OMP and Codex session journals (Rust): search hits are unverified pointers until reopened against the same index generation with matching raw-span/block digests; no journal text is sent to a model in the normal flow. **Released v1.0.0 (Dec 2026): unsigned Windows x64 installer (UAC, machine-wide) bundling the CLI + 6 Agent Skills — verify SHA-256 first.** | `rust` `cli` `local-first` `session-search` |
| [**codebase-static-stats**](https://github.com/triet4p/codebase-static-stats) | Rust CLI for static codebase statistics: LOC by language, code-health signals, TODO/FIXME markers, and byte-identical duplicate detection, respecting `.gitignore`; outputs a self-contained auto-opening HTML report, JSON, or text. **Released v0.1.0 (Dec 2026).** Comment counting is a line-prefix heuristic. | `rust` `cli` `static-analysis` `code-metrics` |
| [**ai-incident-commander-databricks**](https://github.com/triet4p/ai-incident-commander-databricks) | SRE study lab on Databricks Free Edition with fully synthetic incident data: reproducible Bronze→Silver→Gold→corpus notebook pipeline plus as-of retrieval evidence contracts, span pinning, and retrieval scoring; doubles as preparation for Databricks GenAI/Context Engineer Associate certifications. **S01–S03 closed; S04 single-agent baseline planned, not yet implemented.** | `databricks` `sre` `incident-response` `rag` |
| [**triet4p.github.io**](https://github.com/triet4p/triet4p.github.io) | Personal portfolio site (React 19, TypeScript, Vite) publishing the projects and write-ups linked from this profile. | `portfolio` `react` `typescript` `vite` |

---

### 📦 Archived Projects

These repositories are archived and no longer maintained. They are kept as a record, not as current work.

<details>
<summary><b>Discontinued experiments & products (archived)</b></summary>

| Repository | What it was |
|---|---|
| [**cogmem**](https://github.com/triet4p/cogmem) | Cognitively grounded long-term memory API with typed memory networks and hybrid retrieval |
| [**ecommerce-agent-databricks**](https://github.com/triet4p/ecommerce-agent-databricks) | Support agent on Databricks Apps with Lakebase, MLflow ResponsesAgent and governed tools |
| [**together-code**](https://github.com/triet4p/together-code) | Agent control plane (Supabase + Go daemon + phone PWA + OMP extension): reached M3 live matrix on Android, then archived — successor continues under a new name/scope |
| [**llm-serving-lab**](https://github.com/triet4p/llm-serving-lab) | vLLM / Ollama / FastAPI serving benchmarks behind an OpenAI-compatible client |
| [**itapia**](https://github.com/triet4p/itapia) | Explainable AI co-pilot for retail investors |
| [**mcp-fin-test**](https://github.com/triet4p/mcp-fin-test) | Financial agent built on the Model Context Protocol |
| [**excel2md**](https://github.com/triet4p/excel2md) | Layout-preserving Excel to Markdown converter for Windows |
| [**magma_obby**](https://github.com/triet4p/magma_obby) | Flutter game deployed to iOS via Codemagic |

</details>

<details>
<summary><b>Earlier study & competition archives (archived)</b></summary>

| Repository | What it was |
|---|---|
| [**app-log-process-k8s**](https://github.com/triet4p/app-log-process-k8s) | Big-data pipeline (Hadoop, Spark, Kafka, Hive, dbt) processing application logs |
| [**KaggleCompetition**](https://github.com/triet4p/KaggleCompetition) | Collection of Kaggle competition solutions |
| [**NoteApp**](https://github.com/triet4p/NoteApp) | Simple desktop app for taking and sharing notes |

</details>

---

### 📈 GitHub Stats & Activity

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api?username=triet4p&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api?username=triet4p&show_icons=true&theme=default&include_all_commits=true" />
    <img alt="Triet's GitHub Stats" src="https://github-stats-extended.vercel.app/api?username=triet4p&show_icons=true&theme=tokyonight&include_all_commits=true" height="165" />
  </picture>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://streak-stats.demolab.com/?user=triet4p&theme=tokyonight&hide_border=true" />
    <source media="(prefers-color-scheme: light)" srcset="https://streak-stats.demolab.com/?user=triet4p&theme=default" />
    <img alt="GitHub Streak" src="https://streak-stats.demolab.com/?user=triet4p&theme=tokyonight" height="165" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=triet4p&layout=compact&theme=tokyonight&hide_border=true&hide=html,tex,makefile" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-stats-extended.vercel.app/api/top-langs/?username=triet4p&layout=compact&theme=default&hide=html,tex,makefile" />
    <img alt="Top Languages" src="https://github-stats-extended.vercel.app/api/top-langs/?username=triet4p&layout=compact&theme=tokyonight&hide_border=true&hide=html,tex,makefile" height="150" />
  </picture>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/triet4p/triet4p/output/github-contribution-grid-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/triet4p/triet4p/output/github-contribution-grid-snake.svg" />
    <img alt="GitHub Contribution Snake" src="https://raw.githubusercontent.com/triet4p/triet4p/output/github-contribution-grid-snake.svg" />
  </picture>
</p>
