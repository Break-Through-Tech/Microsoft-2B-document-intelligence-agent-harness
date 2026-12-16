# Document Intelligence Agent Harness | Microsoft 2B

**Break Through Tech AI Studio · Fall 2026 · Microsoft**

A retrieval-augmented generation (RAG) prototype that makes organizational documents searchable through natural-language questions, generates answers with source citations, and refuses to answer when the available evidence is insufficient.

## 👥 Team Members

| Name | GitHub | Contributions |
| --- | --- | --- |
| Diana Trilleras Gomez | [@DataMnk](https://github.com/DataMnk) | Content-hash chunk IDs and deduplication, top-k retrieval and tests, final RAG evaluation, dependency compatibility review. |
| Nihita Soma | [@NihitaSoma](https://github.com/NihitaSoma) | Project framing, goals, business impact and development planning. |
| Tammy Pham | [@tnphammy](https://github.com/tnphammy) | Data preparation, text and metadata extraction, evidence-checking collaboration. |
| Varsha Narayanan | [@varshanarayanann](https://github.com/varshanarayanann) | Chatbot workflow, answer generation, citations and retrieved-evidence display. |

The implementation and integration were collaborative; the table summarizes selected contributions rather than an exhaustive division of work.

## 🎯 Project Highlights

- Integrated document ingestion, semantic retrieval, evidence assessment and cited answer generation in a Streamlit application.
- Used a locally hosted Qwen2.5 3B model with Nomic text embeddings and persistent ChromaDB storage.
- Supported PDF, DOCX and TXT uploads, with content-based chunk IDs and replacement of stale uploaded chunks.
- Passed all 42 existing automated tests in the December 15 evaluation; all three answerable test questions generated responses, and both unsupported questions were refused.
- Achieved mean RAGAS faithfulness of **0.9722** across three scored responses in the final review ([PR #31](https://github.com/Break-Through-Tech/Microsoft-2B-document-intelligence-agent-harness/pull/31)).

## 👩🏽‍💻 Setup and Installation

### Prerequisites

- Git and Python 3.11 (the final review used Python 3.11.9; earlier team work also used Python 3.13).
- [Ollama](https://ollama.com/download), installed and running locally.
- Internet access for initial dependency and model downloads; sufficient local disk space and memory for model inference.

### 1. Clone the repository

```bash
git clone https://github.com/Break-Through-Tech/Microsoft-2B-document-intelligence-agent-harness.git
cd Microsoft-2B-document-intelligence-agent-harness
```

The December 15 dependency updates, evaluation results and final documentation were incorporated into `main` through [PR #31](https://github.com/Break-Through-Tech/Microsoft-2B-document-intelligence-agent-harness/pull/31). The instructions below use the main branch.

### 2. Create a virtual environment

Windows (PowerShell):

```powershell
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
```

macOS/Linux (with Python 3.11 installed):

```bash
python3.11 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies and download the generation model

```bash
python -m pip install -r requirements.txt
ollama pull qwen2.5:3b
ollama list
```

The updated requirements in `main` include RAGAS 0.4.4, datasets 4.0.0, huggingface-hub 0.36.2 and Streamlit 1.68.0. These versions were used in the final local review. A clean installation on every supported platform has not been verified. If Ollama is not running, open the Ollama application or start `ollama serve` in a separate terminal.

The Nomic embedding model is loaded through Sentence Transformers on first use. The repository includes the synthetic documents in `data/` and a prebuilt ChromaDB index in `chroma_db/` (collection `northstar_docs`). Keep the index in place for the initial demo. The initial model loading may take longer than subsequent queries.

### 4. Run the application

From the repository root:

```bash
python -B -m streamlit run frontend/app.py --server.address 127.0.0.1
```

Open <http://127.0.0.1:8501> in a browser.

- Ask a question about the Northstar University documents.
- Expand **View sources and retrieved text** to inspect supporting passages.
- Open the sidebar to upload PDF, DOCX or TXT documents. Re-uploading a changed document with the same filename replaces stale uploaded chunks.
- **Clear All** is designed to remove uploaded documents while preserving the original Northstar corpus. Use caution when managing the local index.

Example questions:

| Question | Expected behavior |
| --- | --- |
| What sanctions can a student receive for academic integrity violations? | Grounded answer with a citation to the 2026 academic integrity policy. |
| What happens when a student disputes an attendance decision? | Grounded answer describing the dispute procedure. |
| What is the university's policy on interplanetary travel? | Insufficient-evidence response. |

### 5. Run tests and evaluation

Use the original Northstar index for comparable evaluation results; additional uploaded documents may affect retrieval. Run from the repository root:

```bash
python -B -m pytest -q
python -B ragas_evaluation.py
```

Alternatively, `python -B run.py` runs the test suite and RAGAS evaluation and writes artifacts into `results/`. The evaluation uses the local model and can take several minutes. The evaluator overwrites its local CSV and JSON output files.

To evaluate the two expected refusals separately:

```python
import json
from workflow import build_workflow

app = build_workflow()
with open("tests/test_questions.json", encoding="utf-8") as f:
    questions = json.load(f)

for item in questions:
    if item["expected_behavior"] == "refuse":
        result = app.invoke({"question": item["question"]})["result"]
        print(item["id"], result)
```

Save the snippet as a Python file in the repository root or run it in a Python session. Expected refusal outputs have `is_sufficient=False`, an empty citations list and an insufficient-information message.

### Repository Structure

| Path | Purpose |
| --- | --- |
| `data/` | Synthetic Northstar University knowledge base |
| `chroma_db/` | Persistent vector index |
| `ingestion.py` | Upload extraction, chunking and indexing |
| `chunk_index.py` | Content-based chunk IDs and index synchronization |
| `retrieval.py` | Semantic top-k search |
| `inspection.py` | Evidence filtering and distance threshold |
| `answer_generation.py` | Local LLM answer generation and citations |
| `workflow.py` | LangGraph answer/refusal routing |
| `frontend/app.py` | Streamlit interface |
| `tests/` | Automated tests and five evaluation questions |
| `ragas_evaluation.py`, `run.py` | Evaluation and test execution |
| `results/` | Test and evaluation artifacts |
| `notebooks/`, `final_workflow.ipynb` | Development and indexing notebooks |

## 🏗️ Project Overview

This project was developed by Microsoft 2B as part of Break Through Tech's Fall 2026 AI Studio program, with Microsoft as the challenge host. The challenge was to make unstructured organizational knowledge easier to discover and use while maintaining traceability to source documents.

Employees and customers often need answers scattered across multiple policies, manuals and guides. A conventional keyword search may return documents without directly answering the question, while a standalone generative model can provide plausible but unsupported information. Our prototype combines semantic search with a local language model and an explicit evidence gate.

Potential benefits include reduced manual search time, improved access to organizational knowledge and more transparent responses. Actual cost savings and productivity improvements were not measured. This is an educational prototype, not a production-ready enterprise deployment.

### Project Milestones

| Month | Milestone | Work |
| --- | --- | --- |
| September | Ingestion | Extract text and metadata, chunk documents, generate embeddings, persist the index and verify repeatable indexing. |
| October | Retrieval | Implement top-k retrieval, evidence inspection, cited answer generation and refusal behavior. |
| November | Integration | Connect the workflow to Streamlit, expose sources and prepare final evaluation and documentation. |

The final evaluation update was completed on December 15, 2026. Tasks were tracked using [GitHub Projects](https://github.com/orgs/Break-Through-Tech/projects/221/views/1), issues, branches, and pull requests.

## 📊 Data Exploration

The Northstar University Knowledge Base is a fully synthetic corpus supplied for this challenge. All institutions, people, policies and contact details are fictional. The challenge overview describes 10 documents totaling 50 pages and approximately 5,200 words of extracted text.

| Dataset characteristic | Description |
| --- | --- |
| Document formats | 7 searchable PDFs and 3 DOCX files |
| Version status | 9 current documents and 1 superseded policy |
| Topics | Academic integrity, exams, admissions, attendance, financial aid, internships, library services, laboratory safety and campus services |
| Location | `data/` |

### Exploratory findings: corpus composition

The following descriptive visualizations are based on the ten original documents in `data/` and the dataset description in the [Challenge Project Overview](Challenge-Project-Overview.md). User-uploaded documents are excluded.

**Figure 1. Document format distribution (n = 10).**

```mermaid
pie showData
    title Original corpus by file format
    "PDF (70%)" : 7
    "DOCX (30%)" : 3
```

**Insight:** Seven of the ten documents are PDFs, while three are Word files. This mixed-format corpus requires format-specific extraction before documents can be processed by a common chunking and embedding pipeline.

**Figure 2. Policy version distribution (n = 10).**

```mermaid
pie showData
    title Original corpus by version status
    "Current 2026 (90%)" : 9
    "Superseded 2025 (10%)" : 1
```

**Insight:** The 2025 examination and grading policy coexists with its 2026 replacement. Semantic similarity alone may retrieve obsolete policy text. This motivates version-aware evidence filtering; the prototype excludes filenames containing `2025`, a corpus-specific rule that should not be generalized without explicit version metadata.

### Preprocessing and assumptions

The main data challenge was unstructured text with different formats and document versions. Preparation focused on extracting text and metadata, preserving source information, chunking, and indexing rather than conventional tabular EDA. The ingestion code uses PyMuPDF/PyMuPDF4LLM for PDFs, MarkItDown and python-docx for Word documents, and a text decoder for TXT uploads. The upload pipeline uses a recursive character splitter with 550-character chunks and 75-character overlap.

Content-hash identifiers and upsert operations make repeated indexing more reliable and help remove stale records. Preserving filenames and available page or section information supports source attribution.

## 🧠 Model Development

Our system uses pretrained models, not a model trained from scratch. There is no supervised train/validation/test split; evaluation is performed on a small set of representative questions.

```mermaid
flowchart TD
    A[PDF / DOCX / TXT] --> B[Extract text and metadata]
    B --> C[Chunk and embed]
    C --> D[(ChromaDB)]
    E[User question] --> F[Question embedding]
    F --> G[Top-k semantic retrieval]
    D --> G
    G --> H{Qualifying evidence?}
    H -->|Yes| I[Qwen2.5 3B via Ollama]
    H -->|No| J[Insufficient-evidence response]
    I --> K[Answer with citations]
    K --> L[Streamlit]
    J --> L
```

| Component | Configuration |
| --- | --- |
| Embeddings | `nomic-ai/nomic-embed-text-v1.5` via Sentence Transformers |
| Vector storage | Persistent ChromaDB, collection `northstar_docs` |
| Retrieval | Top-k semantic search, k = 5 by default |
| Evidence assessment | Exclude filenames containing `2025`; keep chunks with distance ≤ 0.25 |
| Generation | `qwen2.5:3b` via Ollama |
| Orchestration | LangGraph conditional routing |
| User interface | Streamlit |
| Evaluation | pytest, RAGAS faithfulness and qualitative review |

### Rationale for the selected tools

| Method or tool | Why it fits this challenge |
| --- | --- |
| RAG and Nomic embeddings | Retrieve semantically related policy passages instead of relying on keyword matching or the model's pretrained knowledge alone. |
| ChromaDB | Persistent local vector storage supports similarity search and associated source metadata without a separate database service. |
| Qwen2.5 3B and Ollama | A compact pretrained model and local inference meet the challenge's local-only requirement without a paid external model API. |
| PyMuPDF, PyMuPDF4LLM, MarkItDown and python-docx | Handle the corpus's mixed document formats while retaining available source and page metadata. |
| LangGraph and Streamlit | Separate retrieval, evidence checking and answer generation into a conditional workflow, and expose results through an interactive Python interface. |
| pytest and RAGAS | Complement deterministic software checks with an estimate of answer grounding; qualitative review is still needed for relevance and citations. |

These choices align with the recommended challenge stack. They were not established as optimal through a controlled comparison with alternative tools or models.

The evidence gate routes the workflow to answer generation only when qualifying chunks are available. Otherwise, it returns an insufficient-evidence response without generating an unsupported answer through the LLM. The answer and retrieved passages are displayed in the interface for inspection.

## 📈 Results & Key Findings

### December 15, 2026 evaluation update

The final review resolved an import compatibility issue between RAGAS 0.2.15 and the installed LangChain Community environment by upgrading RAGAS to 0.4.4 and datasets to 4.0.0 while retaining the Hugging Face Hub version. All 42 existing pytest checks passed following the change (16.10 seconds in that run).

| Metric | Observed result |
| --- | ---: |
| Automated tests passed | 42/42 |
| Expected answer cases producing responses | 3/3 |
| Expected refusal cases correctly refused | 2/2 |
| Valid RAGAS faithfulness scores | 3/3 |
| Mean RAGAS faithfulness | 0.9722 |

| Test case | Expected behavior | Observed behavior | Faithfulness |
| --- | --- | --- | ---: |
| Q1: Academic integrity sanctions | Answer | Answer | 1.0000 |
| Q2: Reporting academic misconduct | Answer | Answer, but incomplete relevance | 0.9167 |
| Q3: Attendance dispute | Answer | Answer | 1.0000 |
| Q4: Interplanetary travel | Refuse | Refused, no citations | N/A |
| Q5: Professional football contracts | Refuse | Refused, no citations | N/A |

The earlier committed baseline recorded 1.0000 faithfulness for two scored responses. The updated run scored three responses; the means are not directly comparable as the evaluated sets differ. Faithfulness estimates whether claims are supported by retrieved context, not overall answer accuracy or the refusal success rate. The evaluator scores only answerable questions that generated responses; the two refusal cases were checked separately.

### Discussion and reflection

Qualitative review found that Q1 and Q3 addressed their questions and retrieved relevant policy passages. Q2 retrieved relevant academic integrity information, but focused on an instructor's reporting process rather than the student's role. The reference answer for Q2 also describes the instructor's process. This illustrates why grounding alone does not guarantee relevance. The reviewed examples included document and section citations, but exhaustive claim-level citation accuracy was not measured.

The Streamlit demo was also checked with a cited answer about academic integrity sanctions and an insufficient-evidence response about interplanetary travel.

**Artifacts:** the updated `results/ragas-baseline.csv`, `results/ragas-baseline.json`, and `results/task-26-review.md` are available in `main` following the merge of [PR #31](https://github.com/Break-Through-Tech/Microsoft-2B-document-intelligence-agent-harness/pull/31). The original baseline remains available in Git history. Results may vary across runs and environments.

## 🚀 Next Steps

- Replace filename-based year filtering with explicit version/status metadata and robust effective-date handling.
- Expand the benchmark to cover more domains, difficult queries, outdated documents and adversarial inputs; separately measure answer relevance, retrieval quality, citation correctness and refusal behavior.
- Use independent evaluation models or human review to reduce the limitation of using Qwen for both generation and faithfulness judging.
- Improve upload/deletion reliability, verify clean installations and migrate deprecated RAGAS APIs.
- Before enterprise deployment, evaluate latency and scale, add access controls and audit logging, and assess security and privacy. Fairness and production performance were not systematically measured in this prototype.

## 📝 License

This project was developed for educational and research purposes as part of the Break Through Tech AI Studio program in collaboration with Microsoft.

The proposed license is the [MIT License](https://opensource.org/license/mit), subject to approval by the Challenge Advisor and the relevant rights holders. Until approval is obtained, no open-source license is granted.

## 📄 References

- [Challenge Project Overview](Challenge-Project-Overview.md) — project scope, dataset description and success criteria.
- [Retrieval-Augmented Generation (IBM)](https://www.ibm.com/think/topics/retrieval-augmented-generation)
- [Nomic Embed Text v1.5](https://huggingface.co/nomic-ai/nomic-embed-text-v1.5)
- [Qwen2.5 on Ollama](https://ollama.com/library/qwen2.5)
- [Chroma documentation](https://docs.trychroma.com/)
- [LangGraph](https://github.com/langchain-ai/langgraph)
- [RAGAS](https://github.com/explodinggradients/ragas)
- [Streamlit documentation](https://docs.streamlit.io/)
- [pytest documentation](https://docs.pytest.org/)

## 🙏 Acknowledgements

We thank Microsoft and Break Through Tech for the opportunity to work on this challenge, Vikas Goyal (Challenge Advisor) for his technical and professional guidance, Alexandra Ladyzhensky (AI Studio Coach) for her support, and Tyla Daniels (Program Lead) for supporting the AI Studio experience. We also thank our teammates for their collaboration throughout the project.
