# Getting Started

Windows, using **Command Prompt (cmd)**. Run one line at a time.

## Requirements

| Software | Version | Check |
|---|---|---|
| Git | any recent | `git --version` |
| Node.js | **22.12 or newer** | `node -v` |
| PostgreSQL | 16 or newer | note the `postgres` password and port (default 5432) |

## First-time setup

**1. Download and install**

```bat
cd /d %USERPROFILE%
git clone https://github.com/haniyousrii18/MARJEA.git
cd MARJEA
npm install
```

**2. Configure**

```bat
copy .env.example .env
notepad .env
```

Set `DB_PASSWORD`, and check `DB_NAME=marjea_dev` and `DB_PORT`.

**3. Create the database** (replace `16` with your PostgreSQL version, and `5432` if your port differs)

```bat
set "PATH=%PATH%;C:\Program Files\PostgreSQL\16\bin"
psql -U postgres -p 5432 -c "CREATE DATABASE marjea_dev;"
```

**4. Create the tables and load the demo**

```bat
npm --prefix backend run migrate
npm --prefix backend run seed
```

> **Warning:** `seed` **erases every table** in the database named in `.env` before loading the synthetic demo.

**5. Run**

```bat
npm run dev
```

Open <http://localhost:3000>. The API runs on port 5000.

| Demo account (local, synthetic) | |
|---|---|
| Email | `patient@marjea.health` |
| Password | `Password123!` |

Next time, only `npm run dev` is needed. Stop with `Ctrl + C`.

## You deleted the folder and cloned again

The database lives inside PostgreSQL, so it survives. `.env`, `node_modules`, uploaded files (`backend\storage\protected`) and translation models (`backend\models`) do not.

1. `git clone`, `cd MARJEA`, `npm install`.
2. Recreate `.env` (step 2 above). Do **not** create the database again.
3. `npm --prefix backend run migrate`
4. Demo data only: run `seed`. Your own data: **do not** run `seed`; restore your backup of `backend\storage\protected`, otherwise opening a document fails.
5. `npm run dev`

## Optional

| Feature | How |
|---|---|
| Local Arabic/English translation | `npm --prefix backend run translate:models` (one download, about 225 MB) |
| AI assistant and document reading | set `AI_PROVIDER` and the matching key in `.env`; use synthetic data only |
| Real account email | set the `SMTP_*` values; without them, links are printed in the API window |

## Troubleshooting

| Message | Fix |
|---|---|
| `'psql' is not recognized` | run the `set "PATH=..."` line in the same window |
| `password authentication failed` | wrong `DB_PASSWORD`, or you are on another PostgreSQL version's port |
| `database "marjea_dev" does not exist` | create it (step 3) or fix `DB_NAME` |
| `Connection refused` | start the PostgreSQL service (`services.msc`) or fix `DB_PORT` |
| Port 3000 busy | open the address that Vite prints |

More: [setup guide (Arabic PDF)](https://github.com/haniyousrii18/MARJEA/blob/main/docs/guides/Marjea_Setup_Guide.pdf) · [team guide](https://github.com/haniyousrii18/MARJEA/blob/main/docs/guides/team-guide.md) · [user guide](https://github.com/haniyousrii18/MARJEA/blob/main/docs/guides/user-guide.md)
