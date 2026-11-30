# Hi 👋 My name is Ardra Rai

### AI / ML Research Intern · Controllable RAG Systems, Hallucination Auditing & LLM Evaluation

I’m a final-year Computer Science & Engineering student in Bengaluru focused on designing, instrumenting, and auditing Retrieval-Augmented Generation (RAG) and applied ML systems.

My work centers on understanding how LLM pipelines behave under controlled constraints—isolating retrieval and segmentation bottlenecks, localizing hallucinations at both token-span and claim levels, and replacing ad-hoc prompt tweaking with reproducible evaluation.

Instead of treating generation quality purely as a model property, I focus on:
- **How pipelines fail** (context fragmentation, dilution, numeric/entity fabrication, high-$K$ drift)
- **How to audit grounding** across span-level encoders and claim-level NLI verification
- **How to evaluate systematically** using ablation sweeps and standardized TREC-RAG benchmarks

---

### 🚀 Current Focus

- Engineering **controllable, failure-aware RAG pipelines** with per-stage latency and context telemetry
- Auditing factual grounding via **token-span detection (ModernBERT)** and **atomic-claim NLI fusion (DeBERTa-v3)**
- Running reference-free **TREC-RAG evaluations (`open-rag-eval`)** across retrieval and chunking configurations
- Co-authoring monocular **AR surgical navigation research** and reviewing ML/AI conference submissions (**ICE2CPT 2026**, **IEEE AIEI 2027**)

---

### 🧪 Featured Work

#### 🔹 [PrismRAG — Controllable RAG & Dual-Granularity Hallucination Auditing Workbench](https://github.com/ardrarai/prism-rag) · [Live Demo](https://prismrag.streamlit.app)
`Python` · `PyTorch` · `Transformers (ModernBERT, DeBERTa-v3)` · `FAISS` · `rank-bm25` · `Ollama` · `open-rag-eval` · `Streamlit`
- **Stage-Isolated RAG Pipeline:** Built a modular 4-stage pipeline (`Chunking -> MD5-Cached Embeddings -> Dense + BM25 Hybrid Retrieval -> Context Filtering -> Constrained Generation`) with per-stage latency and utilization logging.
- **100+ Single-Variable Ablation Sweeps:** Evaluated chunk sizes, dense vs. hybrid retrieval, Top-$K$ depths, and prompt modes (`strict`, `cited`, `analytical`), identifying ~600-character chunks with Top-$K$ = 5–8 as the optimal coherence–latency balance and adding gap-sentence filtering + a 2,500-char context cap to mitigate dilution.
- **Dual-Granularity Hallucination Auditing:** Integrated **LettuceDetect** (`ModernBERT` token-span localization) and **VeriGround** (`FAISS IndexFlatIP` + `DeBERTa-v3` 4-signal weighted NLI fusion), flagging controlled numerical substitutions at `0.994` span confidence and `Contradicted` claim verdicts.
- **TREC-RAG Benchmark Export:** Built a CLI exporter generating 6-column `open-rag-eval` CSV datasets across a 20-query suite for **UMBRELA**, **AutoNuggetizer**, and **HHEM** scoring, deployed on Streamlit Cloud with `pytest` smoke suites and deterministic offline fallbacks.

#### 🔹 AR-Guided Dental Implant Navigation *(Research Co-author — Manuscript in Preparation)*
`Python` · `OpenCV` · `NumPy` · `Trimesh` · `Streamlit`
- Contributed to a single-RGB-camera AR guidance prototype tracking a mandibular phantom (HSV segmentation, Hungarian assignment, PnP pose estimation) and a drilling instrument (ArUco marker) in a unified mandibular coordinate frame.
- Implemented real-time angular deviation and trajectory offset computation with sliding-window and EMA jitter filtering plus a 3D mandible video overlay running at ~30 FPS in bench-top tests.

---

### 🛠️ Technical Stack

- **Languages:** Python, SQL, C++, TypeScript
- **GenAI, RAG & Verification:** RAG Architectures, Hybrid Retrieval (Dense + BM25), FAISS, Sentence Transformers (`all-MiniLM-L6-v2`), Hugging Face Transformers, LettuceDetect (ModernBERT), VeriGround (DeBERTa-v3 NLI), spaCy, Ollama, LangChain, Gemini API
- **Evaluation & Testing:** Single-Variable Ablation Sweeps, `open-rag-eval` (TREC-RAG: UMBRELA, HHEM, AutoNuggetizer), Grounding & Failure-Mode Taxonomy, Latency Telemetry, `pytest`
- **ML, Vision & Tools:** PyTorch, Scikit-learn, OpenCV, PnP Pose Estimation, ArUco Tracking, Trimesh, Streamlit, Flask, React, Pandas, NumPy, Matplotlib, Git, GitHub

---

### 📫 Connect

- **Email:** [ardrarai2005@gmail.com](mailto:ardrarai2005@gmail.com)
- **LinkedIn:** [linkedin.com/in/ardra-rai-2005ar297](https://www.linkedin.com/in/ardra-rai-2005ar297)
- **Live Workbench:** [prismrag.streamlit.app](https://prismrag.streamlit.app)

---

### ⚡ Engineering Principle

> Prioritize **verifiable grounding over fluent guesswork**—instrument every pipeline stage, isolate failure modes empirically, and localize unsupported claims before trusting an output.

---

### 📊 GitHub Stats

<a href="https://github.com/ardrarai">
  <img src="https://github-readme-stats.vercel.app/api?username=ardrarai&show_icons=true&hide=stars,contribs&title_color=38bdf8&text_color=94a3b8&icon_color=38bdf8&bg_color=0f172a&hide_border=true" alt="Ardra Rai's GitHub Stats" />
</a>
