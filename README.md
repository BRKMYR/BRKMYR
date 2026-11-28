# Data & AI Platforms · Spatial Intelligence · Physical AI

### Product leader in B2B deep tech: data & AI platforms for autonomous vehicles, intelligent machines and spatial intelligence, from vision to hands-on execution.

A decade in product management. Here I build independent prototypes with AI coding agents, organized as three platforms and built like products: a problem worth solving, a system that runs, success criteria set before the result, and evals that say whether it works. Personal work, unrelated to my employment.

Most repositories are private; each platform is presented in the **[AI Builder Portfolio](https://brkmyr.com/ai-builder-portfolio/)**.

---

## [Spatial Intelligence & Agentic AI](https://brkmyr.com/ai-builder-portfolio/#spatial)

Ask questions of maps, radar images and 3D cities, and see the evidence behind each answer.

| Reference app | | What it does |
| :--- | :--- | :--- |
| **Kartograf** | [GitHub](https://github.com/BRKMYR/kartograf) | Ask a city map a question. A local language model writes spatial SQL over open map data, shows the answer on a map with the SQL behind it, and a 20-question eval says how often it is right. |
| **SAR Analyst Console** | Case study | Ask a radar image a question, and get a refusal where the physics cannot answer. |
| **Zurich 3D** (Beta) | Case study | A 3D scene of central Zurich from open geodata, changed by plain-language commands, with a detector scorecard for perception robustness. |
| **Semantic Scene Understanding** (Master's thesis, TUM) | [Perception](https://github.com/BRKMYR/icub-visual-recognition) · [Reasoning](https://github.com/BRKMYR/icub-semantic-reasoning) | A humanoid robot recognizes objects it has never seen, combining deep-learning perception with reasoning over an ontology. |

**Stack:** Ollama (Qwen3, Llama 3.1), DuckDB spatial, Overture Maps, kepler.gl, CLIP, Rasterio, GeoPandas, Sentinel-1

## [Reliable AI Systems: Sim & Evals](https://brkmyr.com/ai-builder-portfolio/#evals)

Decide whether a model is ready, with thresholds fixed before the run.

| Reference app | | What it does |
| :--- | :--- | :--- |
| **Assurance Gate** | [GitHub](https://github.com/BRKMYR/assurance-gate) | Eval scores in, release decision out. Thresholds are fixed before the run and every claim links to its evidence. |
| **AV Safety Benchmark** | [GitHub](https://github.com/BRKMYR/av-safety-benchmark) | A vendor-neutral safety scorecard for driving planners: 60 scenarios, one composite score. |
| **World Model Benchmark** | Case study | Six metrics against six failure modes, with baselines that validate the harness itself. |
| **Label Quality Engine** | Case study | Two sensors agree, or a human looks. Makes the line between machine labels and human review a priced decision. |

**Stack:** PyTorch, Inspect, pydantic, numpy, scipy, Clopper Pearson bounds, Grounding DINO, OWLv2, PandaSet, CVAT, UL 4600, SOTIF (ISO 21448)

## [Physical AI Operations](https://brkmyr.com/ai-builder-portfolio/#ops)

One operator, many machines: who needs a human now, and why.

| Reference app | | What it does |
| :--- | :--- | :--- |
| **Fleet Safety Monitor** | [GitHub](https://github.com/BRKMYR/waymax-safety-monitor) | Which vehicle needs a human now, and why. A risk-ranked dashboard for remote operators of driverless fleets. |
| **INTENT Operator Console** | Case study | One human stays accountable for several machines, with authorization nothing can bypass and a log of every decision. |

**Stack:** Waymax (JAX), Waymo Open Motion Dataset, PettingZoo, Gymnasium

---

**Serving:** FastAPI, static HTML on Cloudflare, Hugging Face Spaces

---

## What I Believe

AI is moving into the physical world, and the key enablers are platforms: the data machines learn from, the evals that check them, the release that puts them to work, and the operational data flywheel that feeds field data back into the next model.
