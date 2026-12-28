# Week 12 Workshop: LLM × Database

An LLM works with two kinds of database: a **vector database** (ChromaDB) to search documents by meaning, and a **relational database** (SQLite) to keep structured records and query them.

The case: a selection committee at Bank Arunika (fictional) has internal documents and two candidate papers. All data is fictional. The documents are in Indonesian; the code is in English.

The case and data come from the [Workshop-MSI](https://github.com/ratuanf/Workshop-MSI) repository. This version keeps only the part about LLM and databases.

## 1. What you build

```
documents (PDF)  -> chunks + metadata -> ChromaDB -> search -> LLM answer with sources
papers (PDF/DOCX) -> mask identity -> LLM -> JSON -> validate -> SQLite
question in plain language -> LLM writes SQL -> read-only check -> SQLite -> rows
```

## 2. Contents

| Path | Content |
|---|---|
| `llm-database.ipynb` | The workshop notebook. |
| `data/references/` | Assessment form, 3 competency standards (SKJ), strategic plan (Renstra). |
| `data/themes/` | Theme rules for the position. |
| `data/papers/` | The two papers: K-01 (PDF) and K-02 (DOCX). |
| `requirements.txt` | Python packages. |
| `.env.example` | Template for the API settings. |

`chroma_db/` and `workshop.db` are created when you run the notebook.

## 3. Setup (do this before class)

Use Python 3.12. The packages and the embedding model are large, so install them before the session.

**Windows**
```bash
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
```

**macOS or Linux**
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then copy `.env.example` to `.env` and fill it in:

| Variable | Value |
|---|---|
| `LLM_API_KEY` | Your API key |
| `LLM_BASE_URL` | The address of an OpenAI-compatible API |
| `LLM_MODEL` | The model name, as written by the provider |

Never share `.env` or commit it to Git. The documents are sent to the provider: they are fictional, so this is fine for the workshop. Do not use real staff documents.

## 4. Run

Open `llm-database.ipynb` in VS Code, select the kernel `.venv` and run the cells from top to bottom. The notebook calls the LLM about 8 times.

## 5. Troubleshooting

| Problem | What to do |
|---|---|
| `The LLM settings are empty` | Fill in `.env`, then restart the kernel. |
| Error 401 or 403 | The API key is wrong or not active. |
| Error 404 | The model name does not exist at this provider. |
| Error 429 | The limit of the API key is reached. Wait, or use another model. |
| The kernel `.venv` does not appear | Open the project folder itself in VS Code, then reload. |
| `No valid answer` | Run the cell again, or use a stronger model. |
