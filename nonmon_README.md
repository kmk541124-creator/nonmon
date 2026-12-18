# nonmon

A Spring Boot web service that analyzes Korean documents with a local LLM. Upload a PDF, Word or text file, and the server returns a summary, improvement suggestions, and a list of spelling and spacing errors.

## Features

- **Summary** — 3–4 sentences following the document's flow from start to end
- **Improvement suggestions** — identifies the document type, author and audience, then quotes specific sentences and explains how to improve them from the reader's point of view
- **Spelling check** — two passes (spelling, then spacing) with wrong and corrected expressions shown in a table
- **Multiple formats** — PDF, DOCX and plain text through a single endpoint (text extraction with Apache Tika)
- **Local AI** — runs entirely on a local Ollama model, so documents never leave the machine

## How it works

```
 file upload ──► Spring Boot ──► Apache Tika (text extraction)
                     │
                     ▼
              Ollama /api/generate  (structured prompt, format: "json")
                     │
                     ▼
              Jackson → typed DTO ──► JSON response / web UI
```

- JSON output is enforced twice: by the prompt and by Ollama's `format: "json"` option, with `stream: false` so the server receives one complete response.
- Empty responses or output that cannot be parsed into the DTO become explicit errors that include the raw model output, which makes prompt issues easy to debug.
- The prompt has separate rule sections for each field, forbids inventing content that isn't in the document, and ends with a self-check of every spelling correction.

## Tech stack

Java 25 · Spring Boot 4 · Apache Tika · Ollama (Gemma 3 12B) · Spring `RestClient` · PostgreSQL · Flyway · HTML/CSS/JavaScript

## Getting started

Requirements: Java 25, PostgreSQL, and [Ollama](https://ollama.com).

1. Pull the model:

   ```sh
   ollama pull gemma3:12b
   ```

2. Create the database:

   ```sh
   createdb nonmon
   ```

3. (Optional) Configure with environment variables:

   | Variable | Default |
   | --- | --- |
   | `OLLAMA_URL` | `http://localhost:11434` |
   | `OLLAMA_MODEL` | `gemma3:12b` |
   | `DB_URL` | `jdbc:postgresql://localhost:5432/nonmon` |
   | `DB_USERNAME` | — |
   | `DB_PASSWORD` | — |

4. Run the server and open `http://localhost:8080`:

   ```sh
   ./gradlew bootRun
   ```

## API

`POST /api/documents/analyze` — `multipart/form-data` with a `file` field (max 20MB)

```json
{
  "check": "Summary of the document...",
  "mat": [
    { "wrong": "몇일", "right": "며칠" }
  ],
  "feature": "Improvement suggestions..."
}
```

| Field | Description |
| --- | --- |
| `check` | Summary |
| `mat` | Spelling and spacing errors (`wrong` → `right`) |
| `feature` | Improvement suggestions |
