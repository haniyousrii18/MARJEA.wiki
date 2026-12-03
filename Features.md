# Features

## What works today

| Area | Status |
|---|---|
| Public landing, workflow page and sign-in, Arabic and English | ✅ Implemented |
| Sign-up, email confirmation, password reset | ✅ Implemented (real email needs SMTP) |
| Today screen, health profile (6 entry kinds), symptoms with undo, timeline | ✅ Implemented |
| Record search in Arabic and English, tolerant of spelling variants and small typos, no AI | ✅ Implemented |
| Document vault: upload or photo, search, filter, links, trash and restore | ✅ Implemented |
| Visit summary built by code from the record, every item sourced, editable, approvable | ✅ Implemented |
| QR sharing: expiry, instant revoke, access history, print | ✅ Implemented |
| Translation of typed text with a local glossary and local models, no AI | ✅ Implemented (models installed once) |
| Settings, in-app notifications, installable app (PWA) | ✅ Implemented |
| Voice input with editable transcript | 🟡 Where the browser supports it |
| AI reading of documents into suggestions | 🟡 Code complete, off until a provider key is set, **never run against a live provider** |
| Assistant chat with citations, AI wording for the summary | 🟡 Code complete, needs a provider key |
| Push notifications, reminders, server-side transcription, external identity provider | ❌ Not implemented |
| Clinical review of the safety wording | ❌ Not done |

Without an AI key, record search, guided symptom capture, the emergency check, visit summaries and sharing still work.

## Who uses it

| User | Access |
|---|---|
| **Patient** | the only signed-in user; owns and manages the record |
| **Clinician** | no account; opens the patient's link, read-only, and sees only what was approved |

## Feature documents

- [Patient record, visit preparation, assistant and sharing](https://github.com/haniyousrii18/MARJEA/blob/main/docs/features/patient-record.md)
- [Accounts and email](https://github.com/haniyousrii18/MARJEA/blob/main/docs/features/accounts.md)
- [Bilingual search](https://github.com/haniyousrii18/MARJEA/blob/main/docs/features/bilingual-search.md)
- [Translation](https://github.com/haniyousrii18/MARJEA/blob/main/docs/features/translation.md)
- [Notifications](https://github.com/haniyousrii18/MARJEA/blob/main/docs/features/notifications.md)
- [Installable app](https://github.com/haniyousrii18/MARJEA/blob/main/docs/features/pwa.md)
