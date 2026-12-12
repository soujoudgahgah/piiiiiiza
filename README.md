# PizzaAI — Multilingual Ordering Assistant for Batna Pizzerias

**An AI-assisted multilingual restaurant ordering system integrating RAG, conversational AI, and a validated ordering workflow.**

PizzaAI is a conversational assistant designed for three pizzerias in Batna, Algeria:

- **Mo Pizza**
- **Fifty Fifty**
- **Fratelli Food & Lounge**

It supports French, Arabic, Darija, Arabizi, and mixed-language messages. Users can ask questions about menus, explore products, create orders, modify their baskets, and confirm their orders through a conversational interface.

---

## 1. Project Objectives

The project aims to provide a unified multilingual ordering experience while ensuring that restaurant information and order calculations remain reliable.

Its main objectives are:

1. Answer questions about restaurant menus, ingredients, prices, and available products.
2. Support multilingual interactions in French, Arabic, Darija, and Arabizi.
3. Manage multi-turn ordering conversations.
4. Collect missing order information, such as product size and quantity.
5. Handle order modifications, including adding, removing, and changing products.
6. Validate basket contents and reject unavailable menu items.
7. Calculate prices and totals programmatically rather than relying on LLM-generated calculations.
8. Present an order summary and require explicit customer confirmation.

---

## 2. System Overview and Architecture

PizzaAI combines the original backend with a redesigned Streamlit interface.

The **Phase 6 interface** is built on top of the original PizzaAI backend. The backend components were preserved rather than replaced during the interface integration.

### Main architecture

```text
                 USER
                   |
                   v
          Streamlit Interface
             (Phase 6 UI)
                   |
                   v
       SaraIntegratedAssistant
                   |
          +--------+--------+
          |                 |
          v                 v
   Multilingual       Conversation
    Processing          Engine
          |                 |
          v                 v
       RAG Pipeline     Order Management
          |                 |
          v                 v
   Hybrid Retrieval    Basket Construction
          |                 |
     +----+----+            v
     |    |    |       Pydantic Validation
     v    v    v            |
   Name BM25 Dense          v
 Matching       Python Price Calculation
     |    |    |            |
     +----+----+            v
          |            Order Summary
          v                 |
   Grounded Answers         v
                    Explicit Confirmation
```

### Retrieval strategy

The original hybrid retrieval system combines three components:

| Component | Weight |
|---|---:|
| Product-name matching | 0.60 |
| Lexical retrieval (BM25-style) | 0.20 |
| Dense retrieval (ChromaDB) | 0.20 |

An additional exact-name bonus of **0.25** is applied when applicable.

The dense retrieval component uses the multilingual embedding model:

`paraphrase-multilingual-MiniLM-L12-v2`

ChromaDB stores the vector index. If the embedding dependencies or model are unavailable, the application can fall back to lexical retrieval and product-name matching.

### Order processing

The ordering workflow uses the conversation engine to maintain context and collect missing information.

- Pydantic validates the structured basket.
- Python calculates product prices and order totals.
- The assistant rejects products that are not available in the restaurant menu.
- The customer receives an order summary and must explicitly confirm the order.

The language model does not determine the final prices or calculate the basket total.

---

## 3. Technologies

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Streamlit | User interface |
| BM25-style lexical retrieval | Menu information retrieval |
| Sentence Transformers | Multilingual embeddings |
| ChromaDB | Vector storage |
| Pydantic | Order structure validation |
| Ollama | Optional local LLM execution |
| Llama 3.2 | Optional natural-language understanding and responses |
| Pytest | Automated testing |

The application can operate without Ollama using the rule-based conversation mode.

---

## 4. Knowledge Base

The project covers three restaurants in Batna:

| Restaurant | Product Documents |
|---|---:|
| Mo Pizza | 37 |
| Fifty Fifty | 17 |
| Fratelli Food & Lounge | 32 |
| **Total** | **86** |

The knowledge base contains **106 documents**:

- 86 product documents.
- 17 FAQ documents.
- 3 restaurant information documents.

The information covers available products and restaurant-related questions, including menu details, ingredients, prices, opening hours, and delivery information where available in the collected data.

---

## 5. Installation and Execution

### Requirements

- Python 3.10 or newer.
- Internet access for the initial dependency and embedding-model downloads.
- Windows or Linux.
- Ollama is optional.

### Windows — Quick Start

1. Install Python and enable **Add Python to PATH**.
2. Extract the project archive.
3. Open the `PizzaAI_Final_Integrated` folder.
4. Double-click:

   `run_pizzaai.bat`

The launcher installs the required packages, checks Ollama, and starts the Streamlit application.

Open:

`http://localhost:8501`

### Manual Installation

Run the following commands from the project directory:

```powershell
py -m pip install -r requirements-ui.txt
py -m streamlit run streamlit_app.py
```

### Linux

Install the dependencies and launch the application:

```bash
python3 -m pip install -r requirements-ui.txt
python3 -m streamlit run streamlit_app.py
```

---

## 6. Ollama Configuration (Optional)

PizzaAI supports optional local LLM execution through Ollama.

Install Ollama from:

https://ollama.com/download

Download the model:

```bash
ollama pull llama3.2:latest
```

Start Ollama and launch PizzaAI.

The application supports two operating modes:

- **Automatic / AI mode:** Uses Llama 3.2 when Ollama is available and falls back to rule-based processing when it is unavailable.
- **Rules mode:** Uses deterministic rule-based processing without the LLM.

Ollama is optional; the application remains usable without it.

---

## 7. Testing and Evaluation

Testing is an essential part of the project. The repository includes automated tests and evaluation datasets.

### Running the test suite

On Windows:

```powershell
run_tests.bat
```

Or manually:

```bash
python -m pytest -q
```

### Test coverage

The project includes several evaluation groups:

| Evaluation Group | Test Cases |
|---|---:|
| Menu question answering | 18 |
| Ordering conversations | 15 |
| Modified ordering conversations | 6 included within the 15 |
| Retrieval benchmark | 93 |
| Multilingual understanding | 40 |

The ordering test set includes conversations that modify an existing order, such as adding or removing products.

The test datasets are provided in machine-readable JSON format. They include:

- `tests/data/menu_qa_test_set.json`
- `tests/data/ordering_conversations_test_set.json`
- `tests/data/unified_test_set.json`
- `evaluation/retrieval_test_cases.json`

### Evaluation metrics

The project uses the following evaluation criteria:

**1. Answer Accuracy**

Measures whether answers to menu-related questions match the expected information.

**2. Exact Orders**

Measures whether the generated structured order matches the expected order, including products, sizes, quantities, and options.

**3. Invented Prices**

Counts answers that contain prices not supported by the restaurant data. The target is zero invented prices.

Additional evaluations examine retrieval quality, multilingual intent recognition, and product extraction.

### Reported test results

The Results Sheet presents the measured performance of the evaluated components, including:

- Menu question-answering comparison.
- Retrieval benchmark results.
- Multilingual intent and item extraction.
- Exact order validation and modified conversations.
- Error analysis and system limitations.

For detailed numerical results and interpretation, see:

`Results_Sheet.pdf`

### Test execution status

In the Linux development environment, the integration test suite produced:

- **566 passed**
- **12 failed**

The 12 failures were identified as pre-existing failures in the original conversation engine. They also occurred when testing the untouched original project and were not introduced by the Phase 6 interface integration.

See `INTEGRATION_REPORT.md`, Section 8, for details.

---

## 8. Project Structure

```text
PizzaAI_Final_Integrated/
│
├── streamlit_app.py
├── run_pizzaai.bat
├── run_tests.bat
├── requirements.txt
├── requirements-ui.txt
│
├── ui/
│   ├── theme.py
│   ├── pages.py
│   ├── components.py
│   ├── assets.py
│   ├── i18n.py
│   ├── state.py
│   └── icons.py
│
├── src/
│   ├── sara_integration.py
│   ├── rag_pipeline.py
│   └── ...
│
├── ordering/
├── conversation_module/
├── data/
├── chroma_db/
│
├── tests/
│   └── data/
│
├── evaluation/
├── results/
├── docs/
│
├── INTEGRATION_REPORT.md
├── Results_Sheet.pdf
├── photo_sources.md
└── README.md
```

The original backend documentation and integration details are available in:

- `docs/README_BACKEND_ORIGINAL.md`
- `INTEGRATION_REPORT.md`
- `docs/UI_REDESIGN_PHASE6.md`

---

## 9. Integration and Platform Verification

The Phase 6 interface was developed and tested in a Linux environment using:

- Python 3.12
- Streamlit 1.68

**Windows execution has not yet been verified.**

The Windows launcher and installation instructions are provided, but successful execution on Windows should not be considered confirmed until tested on a Windows machine.

The integration report documents what was verified, what was not verified, and which tests were already failing in the original backend.

See `INTEGRATION_REPORT.md`, Section 9.

---

## 10. Illustrative Product Photographs

The interface can display downloaded illustrative photographs, Phase 6 illustrations, or neutral placeholders.

The optional downloader uses the Wikimedia Commons public API and accepts files under compatible licenses, including CC0, public domain, CC BY, and CC BY-SA.

These images are generic illustrations of similar dishes. They are **not photographs of the restaurants' actual products** and are labelled accordingly.

To download available photographs:

```powershell
download_photos.bat
```

The download process is optional and does not affect the core ordering functionality.

---

## 11. AI-Assisted Development Disclosure

AI-assisted tools were used during the development of this project to support programming and documentation tasks.

**ChatGPT and Claude** were used as development assistants for activities such as:

- Supporting code implementation and debugging.
- Explaining programming concepts and technical errors.
- Assisting with code organization and integration.
- Helping prepare technical documentation and presentation materials.

These tools served as assistance during development. The project implementation, integration decisions, evaluation, and final deliverables remain the responsibility of the student team.

AI-generated suggestions were reviewed and adapted to the project requirements. The team is responsible for understanding and explaining the submitted source code and technical decisions.

---

## 12. Deliverables

The project repository includes or is intended to include:

- Complete application source code.
- Restaurant knowledge base and supporting data.
- Machine-readable test datasets (JSON).
- Automated tests and evaluation scripts.
- Integration and technical documentation.
- Final Results Sheet.
- Project presentation.

The repository is shared with the course instructor for review and evaluation.

---

## 13. Limitations

The current implementation has several limitations:

- Windows execution has not yet been verified.
- The local LLM depends on Ollama availability and local system resources.
- Dense retrieval requires downloading the embedding model.
- The test datasets cover a finite number of scenarios and cannot represent every possible dialect expression.
- Some Arabic and Darija interface wording has not yet undergone native-speaker review.
- Illustrative product photographs may not correspond to the restaurants' actual dishes.
- Twelve pre-existing backend test failures remain documented in the integration report.

---

## 14. Conclusion

PizzaAI demonstrates the integration of multilingual conversational processing, hybrid menu retrieval, and structured restaurant ordering in a single application.

By combining the original backend with the Phase 6 interface, the project provides a unified experience for three Batna restaurants. It supports multilingual interactions, manages order modifications, validates basket contents, and calculates prices programmatically.

The project emphasizes reliable information retrieval, structured order handling, transparent evaluation, and clear documentation of implementation limitations.

**PizzaAI — Multilingual Ordering Assistant for Batna Pizzerias.**