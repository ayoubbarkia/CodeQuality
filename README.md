# LLM-Based Functional Size and Code Quality Evaluation

## Project Overview

This academic project compares the generated software implementations of **17 functional processes (FP01–FP17)** across **four Large Language Models (LLMs)**:

- Claude Sonnet 5.5
- GPT-4o
- Gemini 1.5 Pro
- ChatGPT (GPT-6)

The evaluated application is a chatbot-style system. The functional processes cover authentication, user-account management, conversation management, response generation, conversation sharing, and feedback.

The project combines generated source code, prompt documentation, functional-size measurements, and code-quality evaluation data.

## Functional Scope

The 17 functional processes are:

| ID | Functional process |
|---|---|
| FP01 | Login with email |
| FP02 | Login with external app |
| FP03 | Register with email |
| FP04 | Register with external app |
| FP05 | View account details |
| FP06 | Edit account |
| FP07 | Delete account |
| FP08 | View conversations history |
| FP09 | Create conversations |
| FP10 | Rename conversations |
| FP11 | Delete Conversation |
| FP12 | Get conversation |
| FP13 | Generate response |
| FP14 | Regenerate response |
| FP15 | Share conversation |
| FP16 | Get shared conversation |
| FP17 | Add feedback to response |

## Repository Structure

```text
project/
├── Analyse_qualite_code_4_LLM.xlsx        # Comparative synthesis of the four LLMs
├── chat-4/
│   ├── Analyse_de_la_qualite_du_code_GPT-4o.xlsx
│   └── chatbot_17_FP_GPT-4o.py
├── chat-6/
│   ├── Analyse_qualite_code_ChatGPT_complet (1).xlsx
│   └── Code_source_17_processus_ChatGPT.zip
├── claude/
│   ├── Analyse_qualite_code_LLM1_Claude.xlsx
│   └── Code_source_Claude_17FP.md
└── gemini/
    ├── Analyse_de_la_qualite_du_code_Gemini_1.5_Pro.xlsx
    └── chatbot_17_FP_Gemini_1.5_Pro.py
```

Each model directory contains its evaluation workbook and the available source-code deliverable. The ChatGPT source code is provided as a separate ZIP archive.

## Evaluation Workbooks

There is one Excel workbook for each LLM. Each workbook contains four worksheets:

| Worksheet | Purpose |
|---|---|
| `Prompts and sizes` | Records the prompts used to generate the functional-process implementations, the model and language, CFG-related prompts, and COSMIC data-movement counts. |
| `SLC` | Contains the data used to evaluate log-based diagnosis coverage. |
| `DFS` | Contains the required diagnosis functions and their implementation/evaluation data. |
| `DFE` | Contains the implemented diagnosis functions and their evaluation data. |

### Functional Size — COSMIC (ISO 19761)

The `Prompts and sizes` worksheet records COSMIC data movements:

- **Entry (E):** data entering the software.
- **Read (R):** data read from persistent storage.
- **Write (W):** data written to persistent storage.
- **eXit (X):** data leaving the software.

The functional size is based on the data movements identified for each functional process. The workbook also contains prompts intended to support the analysis of control-flow graphs (CFGs).

### Analysability — ISO 25023

The `SLC`, `DFS`, and `DFE` worksheets contain the project data used for the analysability-related evaluation:

- **SLC:** log-related evaluation data.
- **DFS:** diagnosis-function requirements and evaluation data.
- **DFE:** implemented diagnosis functions and evaluation data.

The workbooks include ISO 25023 indicators and corresponding columns labelled as COSMIC-based calculations.

### Code Smells — ISO 5055

The comparative workbook includes a `Code smells total` indicator and derived density indicators (`Smells / KLOC` and `Smells / CFP`) for the four LLMs.

The detailed per-process code-smell findings are not presented as a separate worksheet in the individual workbooks supplied in this archive. The comparative totals are available in the `Synthèse` worksheet.

## Comparative Synthesis

The root workbook, `Analyse_qualite_code_4_LLM.xlsx`, contains a `Synthèse` worksheet that consolidates the reported indicators:

| Indicator | Claude Sonnet 5.5 | GPT-4o | Gemini 1.5 Pro | ChatGPT (GPT-6) |
|---|---:|---:|---:|---:|
| Total CFP | 180 | 152 | 152 | 70 |
| Minimum CMP total | 193 | 85 | 86 | 119 |
| Maximum CMP total | 342 | 203 | 223 | 170 |
| LOC total | 668 | 421 | 532 | 3,417 |
| Total code smells | 9 | 44 | 25 | 68 |
| Smells / KLOC | 13.47 | 104.51 | 46.99 | n/c |
| Smells / CFP | 0.05 | 0.289 | 0.164 | n/c |
| SLC (ISO 25023) | 0.6863 | 0.6667 | 1.0000 | 0 |
| DFS (ISO 25023) | 0.7647 | 0.6353 | 0.8118 | 0.8353 |
| DFE (ISO 25023) | 0.9692 | 1.0000 | 1.0000 | 0.8353 |

**Important:** These values are reproduced from the supplied comparative workbook. They are reported results, not independently recalculated or validated by this README. In particular, `n/c` is retained as recorded in the source workbook.

## Source Code and Technologies

The source-code files show a chatbot application implemented with backend and frontend components. The technologies visible in the supplied files include:

- **Backend:** Python, Flask, FastAPI, MongoDB/PyMongo, JWT.
- **Frontend:** React and Axios.
- **Data storage:** MongoDB in the Flask-based implementations; the ChatGPT source package documents in-memory demo storage.
- **Supporting tools/libraries:** Pydantic, Flask-JWT-Extended, PyMongo, and Uvicorn, depending on the implementation.

The exact stack differs between model deliverables. For example, the ChatGPT source archive contains a FastAPI backend and a React frontend, while the Claude, GPT-4o, and Gemini source files include Flask-oriented implementations.

## Running the ChatGPT Demonstration

The ChatGPT source archive contains its own `README.md` with setup instructions. After extracting `Code_source_17_processus_ChatGPT.zip`, follow these steps.

### Backend

```bash
cd backend
python -m venv .venv
```

Activate the virtual environment, then install the dependencies and start the API:

```bash
pip install -r requirements.txt
uvicorn main:app --reload
```

API documentation:

```text
http://localhost:8000/docs
```

### Frontend

The supplied frontend files are intended to be used in a Vite React application. Copy the provided `src/api.js`, `src/App.jsx`, and `src/styles.css` into the corresponding frontend source directory, import the stylesheet in `main.jsx`, then install dependencies and start the development server:

```bash
npm install
npm run dev
```

Set `VITE_API_BASE_URL=http://localhost:8000` if required.

### Prototype Limitations

The ChatGPT source package explicitly describes the application as an **educational prototype**:

- Data is stored in memory and is reset when the API restarts.
- Password storage is simplified for demonstration purposes.
- External authentication endpoints model a callback after identity verification by a trusted provider; they do not implement the complete OAuth handshake.
- Response generation is deterministic demo logic and does not connect to an actual LLM.

Do not consider this demonstration production-ready without implementing persistent storage, secure password hashing, real OAuth verification, rate limiting, CSRF protections where applicable, and secure secret management.

## Project Objectives

- Compare the functional size of implementations generated by four LLMs.
- Examine COSMIC data movements for the 17 functional processes.
- Evaluate analysability-related indicators using the project’s ISO 25023 worksheets.
- Compare the code-smell totals and density indicators reported in the synthesis workbook.
- Highlight differences between the generated implementations and their measured results.

## Standards Referenced

- **COSMIC — ISO 19761:** Functional size measurement.
- **ISO/IEC 25023:** Measurement of software product quality, including the analysability-related indicators used in this project.
- **ISO/IEC 5055:** Automated source-code quality measurement and structural weakness categories referenced by the project’s code-smell analysis.

## Notes on the Supplied Deliverables

This README documents the files found in the submitted ZIP archive. The individual workbooks contain four worksheets named `Prompts and sizes`, `SLC`, `DFS`, and `DFE`. They do **not** contain a separate worksheet named `Code Smells`; code-smell totals are instead included in the root comparative workbook's `Synthèse` sheet. If detailed ISO 5055 findings are maintained in another file or tool, that deliverable should be added to the repository and documented here.

---

**Academic project — Software Quality Measurement and Analysis**
