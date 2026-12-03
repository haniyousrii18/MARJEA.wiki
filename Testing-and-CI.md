# Testing and CI

## Run the tests

```bat
npm --prefix frontend run test
npm --prefix backend run test:unit
npm --prefix backend run test
```

> **Warning:** `npm --prefix backend run test` **changes the database** named in `.env`. Use a throwaway database.

| Suite | Needs | Covers |
|---|---|---|
| Backend unit | nothing | safety rules, AI adapters (stubbed), name transliteration |
| Backend full | PostgreSQL | ownership, sharing, accounts, search, translation, assistant boundary, sign-in limit |
| Frontend | nothing | Arabic/English parity, translated text display, search behaviour |

## Pipeline

```mermaid
flowchart LR
    PR["Pull request"] --> A["Code checks<br/>typecheck, tests, build, audit"]
    PR --> B["Database and API<br/>migrations, rollbacks, API tests"]
    PR --> S["CodeQL analysis"]
    A --> G["CI passed<br/>(required check)"]
    B --> G
```

AI is forced off in tests, so no real provider is called. The pipeline runs on Node 22 with a throwaway PostgreSQL service.

Details: [test plan](https://github.com/haniyousrii18/MARJEA/blob/main/docs/guides/test-plan.md) · [accessibility scan](https://github.com/haniyousrii18/MARJEA/blob/main/docs/reference/accessibility-scan.md) · [ci.yml](https://github.com/haniyousrii18/MARJEA/blob/main/.github/workflows/ci.yml)

## Not yet tested
A live AI provider, physical phones (PWA and camera), clinical review of the safety wording, load with several server instances, and a screen-reader audit.
