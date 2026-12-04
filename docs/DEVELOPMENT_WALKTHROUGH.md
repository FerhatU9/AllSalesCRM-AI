# Development walkthrough

This guide follows the authenticated synthetic CRM on the draft feature branch. It explains the development commands and the important boundaries between the technologies. It is not a production deployment guide.

## The application in four journeys

| User action | Flow | Outcome |
| --- | --- | --- |
| Sign in | Next.js → Auth0 → Next.js server → FastAPI → SQLAlchemy → PostgreSQL membership | Authorized organization workspace |
| Preview a qualification | Next.js form → FastAPI validation → LangGraph → deterministic Python rules → optionally Dify and Gemini/Claude | Read-only recommendation and optional advisory explanation |
| Save the reviewed qualification | Next.js → FastAPI permission check and recalculation → SQLAlchemy → PostgreSQL | Historical derived decision; no model call or follow-up approval |
| Run a manual follow-up demonstration | n8n → FastAPI with restricted machine token → pending request → human approval → n8n → FastAPI execution | Database-only execution of the specific approved request |

Auth0 establishes who is calling. FastAPI checks what that caller may do in the organization. Neither a browser control, AI answer, nor n8n node substitutes for server authorization. The current development workflow uses synthetic information only.

## Resume work on an existing Windows checkout

Open the existing repository in VS Code and use PowerShell in its root. Keep the existing root and web environment files, the local PostgreSQL database and the n8n credentials; these are not part of Git. Do not copy example environment files over working configuration.

```powershell
git status --short --branch
git pull --ff-only origin feature/followup-approval
python -m alembic current
python -m pytest -q
```

| Command | What it does and why |
| --- | --- |
| `git status --short --branch` | Shows the branch and local file changes. Before pulling, preserve any uncommitted changes you need. If the branch is not `feature/followup-approval`, stop and check before pulling. |
| `git pull --ff-only origin feature/followup-approval` | Downloads and applies new commits only when the local branch can advance without an unexpected merge. It does not retrieve local secrets. |
| `python -m alembic current` | Displays the database revision currently applied. `-m` runs an installed Python module. Migration 006 is the qualification-history schema. |
| `python -m pytest -q` | Runs automated tests in the active virtual environment; quiet mode summarizes the test results. The disposable PostgreSQL case normally skips outside CI. |

Use the activated `.venv` as before. If the database revision is behind the repository's migration head, stop FastAPI and apply `python -m alembic upgrade head` against the dedicated local development database. The December dashboard reliability improvement does not introduce a migration.

Restart the existing services in separate terminals with your existing configuration. The demonstrated CRM used:

```powershell
python -m uvicorn backend.api:app --host 127.0.0.1 --port 8001
```

`uvicorn` runs the API server; `backend.api:app` means the `app` object in `backend/api.py`. The host restricts listening to the local computer and the port must agree with the web server's backend URL.

```powershell
cd web
npm run dev
```

`cd` changes the directory; `npm run dev` runs the development script in `web/package.json`, which starts Next.js. The demonstrated browser origin was `http://127.0.0.1:3000`. Use the exact configured Auth0 callback origin.

## Read actual application code

| File | Look for | What you learn |
| --- | --- | --- |
| [backend/lead_routes.py](../backend/lead_routes.py) | `qualification_preview` | A POST API endpoint validating an authorized lead and returning a preview without writing it. |
| [allsales/qualification_graph.py](../allsales/qualification_graph.py) | `evaluate_facts`, `route_explanation` | A LangGraph node computes a decision; conditional routing selects a model explanation only for complete facts and an explicit provider selection. |
| [backend/qualification_routes.py](../backend/qualification_routes.py) | `save_qualification` | The backend recalculates the result, checks the review digest and uses a unique request key to avoid duplicate retry writes. |
| [backend/qualification_routes.py](../backend/qualification_routes.py) | `qualification_dashboard` | SQLAlchemy builds a single SQL query for coherent aggregate and paginated data. |
| [migrations/versions/006_qualification_records.py](../migrations/versions/006_qualification_records.py) | `upgrade` | Alembic adds a database table, constraints and index. A migration changes the database structure; it does not calculate the score. |
| [tests/test_qualification_history.py](../tests/test_qualification_history.py) | `assert` | Automated assertions verify explicit save, authorization, idempotency, latest decision and pagination. |
| [.github/workflows/postgres.yml](../.github/workflows/postgres.yml) | Disposable PostgreSQL service | CI starts an isolated test database and executes real PostgreSQL integration checks. |

### Why the dashboard uses one database statement

Imagine one active lead with Tier A. An earlier dashboard implementation ran a count query followed by a list query. If a separate reviewer archived the lead between those queries, it could show **1 active lead** and an empty list. PostgreSQL's usual read-committed isolation supplies a snapshot per SQL statement, so these two queries could each be correct but disagree with one another.

A Common Table Expression (CTE) is a named temporary result used within a single SQL statement. Our dashboard now uses named results for the active leads and their latest saved evaluation, counts and requested page. The API reads them together. The equivalent simplified SQL pattern is:

```sql
WITH active_leads AS (
    SELECT id, company_name
    FROM leads
    WHERE status IN ('new', 'qualified')
),
metrics AS (
    SELECT COUNT(*) AS total FROM active_leads
),
page AS (
    SELECT * FROM active_leads ORDER BY company_name, id LIMIT 50
)
SELECT metrics.total, page.*
FROM metrics LEFT JOIN page ON TRUE;
```

The example omits tenant filtering and evaluation joins to focus on the query pattern; never use it as an authorization-complete CRM query. The real endpoint restricts organization membership and lead records before counting them, selects the latest snapshot per lead, and keeps metrics even when the page contains no records.

This is a reliability correction, not a feature that calls AI or creates new data. The PostgreSQL regression uses a separate transaction to simulate the concurrent archive and verifies the old, coherent view for the in-flight response and the new view on the next request.

## Next validation

After restarting the services, open AllSales Demo → Nordvale Technologies → View qualification. Load the fictional example, select local rules, confirm synthetic data, preview (85/100, Tier A), explicitly save, refresh history and open Sales intelligence dashboard. Check the lead appears once in the latest-decision metrics. If you have existing decisions already, do not erase them or assume the organization has exactly one lead. No Dify credits or real customer information are required.

The [project status](PROJECT_STATUS.md) distinguishes demonstrated functionality, automated checks and outstanding release gates. This is a local-development prototype, not a commercially ready deployment.
