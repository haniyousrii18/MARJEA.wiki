# Architecture

```mermaid
flowchart TB
    P["Patient browser<br/>React + TypeScript"] -->|"REST / JSON"| API
    C["Clinician browser<br/>read-only, no account"] -->|"token in request body"| API
    subgraph API["Express API"]
        AU["Auth (JWT) and ownership checks"]
        REC["Record, vault, visit summary, shares"]
        SAFE["Safety rules"]
        TR["Translation: local glossary and models"]
        MAIL["Account email"]
    end
    API --> DB[("PostgreSQL")]
    API --> FS[["Protected file store"]]
    SAFE -.->|"optional, off by default"| AI["External AI provider<br/>Gemini or Anthropic"]
    MAIL -.->|"optional"| SMTP["SMTP server"]
```

## Stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, TypeScript, plain CSS with design tokens, PWA |
| Backend | Node.js, Express 5, TypeScript, `pg` |
| Database | PostgreSQL, plain SQL migrations 001-008 |
| Tests | Vitest and Supertest against a real PostgreSQL |
| CI | GitHub Actions and CodeQL |

## Project layout

```text
backend/    Express API, services, migration runner, seed, tests
frontend/   React app (public site in src/pages, signed-in app in src/app)
database/   migrations/ (with rollbacks) and seeds/
docs/       guides, reference, features, diagrams, product, design, academic
```

## Key decisions

1. **The patient owns the record,** not a clinic. A clinician sees it only through a share.
2. **Code builds the summary; a model only offers wording.** Every item carries its source.
3. **The assistant has no tools.** It returns one structured reply that the server validates; unsafe output is replaced by a fixed refusal.
4. **Shares are frozen snapshots with hashed tokens.** Later edits never leak into an existing share.
5. **AI is provider-agnostic, off by default,** and honest when off.
6. **Translation is not AI:** a local glossary and local models behind a quality check.

## Diagrams

![Context diagram](https://raw.githubusercontent.com/haniyousrii18/MARJEA/main/docs/diagrams/exports/01-context-diagram.png)

All analysis diagrams (context, DFD, activity, use case, sequence, state, class, ERD): [docs/diagrams](https://github.com/haniyousrii18/MARJEA/tree/main/docs/diagrams) · Full text: [architecture.md](https://github.com/haniyousrii18/MARJEA/blob/main/docs/reference/architecture.md)
