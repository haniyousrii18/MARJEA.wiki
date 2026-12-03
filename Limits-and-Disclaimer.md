# Limits and Disclaimer

Marjea is a **graduation prototype**. It is not certified, not clinically validated, not production-ready, and claims no compliance with any healthcare regulation. All names and data are synthetic. It does not diagnose, prescribe or advise treatment.

## Known limits

| Limit | Needed before real use |
|---|---|
| Files stored unencrypted on local disk | encryption at rest |
| Rate limits held in memory | a shared store behind several servers |
| No purge of trashed documents | retention and purge jobs |
| Sign-in token kept in browser storage | review of session handling |
| Safety wording written by engineers | clinical review |
| External AI provider | a data-processing agreement |
| Email sign-up stores real names and addresses | privacy notice, deletion path, log review |
| No backup automation or monitoring | both, with a tested restore |

Source: [patient-record.md](https://github.com/haniyousrii18/MARJEA/blob/main/docs/features/patient-record.md) and [PRODUCT.md](https://github.com/haniyousrii18/MARJEA/blob/main/PRODUCT.md).
