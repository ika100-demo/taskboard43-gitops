---
plan_id: 001-persistent-tasks-in-postgres-with-web
spec: 001-persistent-tasks-in-postgres-with-web
feature: Persistent tasks in Postgres with web task list and create
gitops_app: ika100-demo/taskboard43-gitops
status: draft
repos:
  - id: taskboard43-gitops
    shape: gitops-app
    summary: Declare the system's Postgres database, give it to the Task API and wire the website to the Task API
    acs: [AC-001.1, AC-001.2, AC-001.5, AC-001.7]
    order: before-merge
    gitops:
      - {resource: postgres}
      - {uses: postgres, component: taskboard43-api}
      - {env: {TASK_API_URL: 'http://taskboard43-api'}, component: taskboard43-web}
    arguments: |
      Both components are already exposed in dev; no expose, replicas or resources change. The env value is the
      in-cluster Service address (port 80), never the container port.
    depends_on: []
    done: false
  - id: taskboard43-api
    shape: service-python
    summary: Keep tasks in Postgres instead of memory
    acs: [AC-001.1, AC-001.2, AC-001.3, AC-001.4]
    criteria:
      - "Given a task \"Buy milk\" with due_date 2027-01-15 was created with POST /tasks, when the API process is stopped and a new one is started against the same database, then GET /tasks returns that task with the same id, title and due_date (system AC-001.1)"
      - "Given two API processes run at the same time against one database, when a task is created with POST /tasks through one of them, then GET /tasks answered by the other one contains that task with the same id, and tasks created through both are listed oldest first in creation order (system AC-001.2)"
      - "Given an empty database, when the API starts, then it creates its task table itself and GET /tasks answers 200 with [] (replaces AC-001.4) (system AC-001.3)"
      - "Given the API stores tasks in the database, when clients call POST /tasks and GET /tasks, then fields (id string, title trimmed, due_date YYYY-MM-DD or null), status codes 201/200, the oldest-first order and the 422 errors for title (missing, blank after trimming, over 200 characters) and due_date (not a calendar date in YYYY-MM-DD form) are exactly as in the contract (system AC-001.3)"
      - "Given 10,000 tasks exist in the database, when a client sends a valid POST /tasks, then the response is 409 with detail \"Task limit of 10000 reached\" and GET /tasks still lists 10,000 tasks (system AC-001.3)"
      - "Given the database cannot be reached, when a client calls GET /tasks or POST /tasks, then the response arrives within 5 seconds as 503 with detail \"Task storage is unavailable\", and after the database is back GET /tasks does not contain a task from that POST (system AC-001.4)"
      - "Given the database cannot be reached, when the probes are called, then GET /ready answers 503 and GET /health answers 200; once the database is reachable again GET /ready answers 200 and GET /tasks and POST /tasks work without restarting the API (system AC-001.4)"
    arguments: |
      Config only from the injected DATABASE_URL (and PG* variables). Order by a database-generated sequence, not by
      timestamps, so that oldest-first holds across instances. Count and insert for the 10,000 limit in one transaction
      under a lock so that two instances cannot pass it together. Tasks of the in-memory store are not migrated.
    depends_on: []
    done: false
  - id: taskboard43-web
    shape: web-nextjs
    summary: Task list and create form on the start page
    acs: [AC-001.5, AC-001.6, AC-001.7, AC-001.8, AC-001.9]
    criteria:
      - "Given GET /tasks of the Task API returns A (due_date 2027-01-15), B (due_date null) and C in that order, when a person opens the start page, then it lists exactly A, B, C in that order, each with its title and its due date as 2027-01-15, or \"No due date\" when it is null (system AC-001.5)"
      - "Given GET /tasks of the Task API returns [], when a person opens the start page, then it shows the text \"No tasks yet\" and the create form with a title field and a due date field (system AC-001.6)"
      - "Given the start page is open, when a person enters the title \"Call Bob\" and the due date 2027-02-01 and submits, then the website sends POST /tasks with {\"title\": \"Call Bob\", \"due_date\": \"2027-02-01\"} (an empty due date is sent as null), adds the task from the 201 response at the end of the list without a page reload, clears the form, and a reload lists it from GET /tasks (system AC-001.7)"
      - "Given the start page is open, when the Task API answers POST /tasks with 409, then the page shows the response's detail above the form, keeps the entered values and adds no task to the list (system AC-001.7)"
      - "Given the start page is open, when a person submits an empty or whitespace-only title, a title over 200 characters after trimming, or a due date that is not a calendar date in YYYY-MM-DD form, then the page shows an error message next to that field, keeps the entered values and sends no POST /tasks (system AC-001.8)"
      - "Given the start page is open, when the Task API answers POST /tasks with 422 and a detail entry whose loc ends in title or due_date, then the page shows that entry's msg next to that field and keeps the entered values (system AC-001.8)"
      - "Given the Task API answers 503 or a status the contract does not list, refuses the connection or does not answer within 10 seconds, when a person opens the start page or submits the form, then the page still loads and shows \"Tasks are unavailable right now. Please try again later.\" in place of the list or the created task, keeps the entered values, and shows no error page or stack trace (system AC-001.9)"
    arguments: |
      The browser never calls the Task API: the start page reads GET /tasks on the website's server and the form submits
      to the website's server (server action or route handler), which calls POST /tasks. The base URL comes from
      TASK_API_URL at runtime, never from the image. Readiness (/api/ready) does not depend on the Task API.
    depends_on: []
    done: false
gitops_pin:
  - service: taskboard43-api
    overlay: dev
    apply_after: taskboard43-api
    note: the Postgres-backed API runs in dev as soon as it merges; the database and DATABASE_URL arrive with the gitops entry before
  - service: taskboard43-web
    overlay: dev
    apply_after: merge_of_all
    note: the website goes live against the Postgres-backed API, so that what a person sees survives redeploys
---

## taskboard43-gitops — Declare the system's Postgres database, give it to the Task API and wire the website to the Task API

**Shape:** `gitops-app` · **Criteria:** AC-001.1, AC-001.2, AC-001.5, AC-001.7 · **Depends on:** []

No database resource exists yet (A3: one Postgres inside the system's cluster, used only by the Task API). The entry adds
the `postgres` resource (CloudNativePG), lets `taskboard43-api` use it (injects `DATABASE_URL` and `PG*` from the generated
Secret) and gives `taskboard43-web` the address of the Task API as `TASK_API_URL` (the spec's note: wiring is system
configuration, not part of the image). It owns the infrastructure half of AC-001.1 and AC-001.2 (one database outliving
API pods, shared by every instance) and the wiring half of AC-001.5 and AC-001.7 (the website reaches the API in the
environment). It lands before the component PRs merge, so the API's first Postgres build finds its database.

## taskboard43-api — Keep tasks in Postgres instead of memory

**Shape:** `service-python` · **Criteria:** AC-001.1, AC-001.2, AC-001.3, AC-001.4 · **Depends on:** []

The in-memory `TaskStore` is replaced by a Postgres-backed store behind the same routes (A1, A2: API unchanged, 10,000
limit kept). The API owns persistence across restarts and instances (AC-001.1, AC-001.2), the unchanged contract as a
guard (AC-001.3) and the 503 / readiness behaviour when the database is down, recovering without a restart (AC-001.4, A4).
Its own spec 001 criterion AC-001.4 ("since the service started") no longer holds with persistence and is replaced.

## taskboard43-web — Task list and create form on the start page

**Shape:** `web-nextjs` · **Criteria:** AC-001.5, AC-001.6, AC-001.7, AC-001.8, AC-001.9 · **Depends on:** []

The website is still the template. It gets one start page (A5) with the list and the create form, in English (A9),
dates as `YYYY-MM-DD` (A8), the created task appended from the 201 response (A7), checks before sending plus the API's
422 messages at the field (A6), and the unavailable message when the API or its database is down (AC-001.9). It calls the
Task API from its own server, so no cross-origin setup is needed. It needs no build order against the API: the API's
endpoints already exist and the contract below is fixed.

**Decomposition:** three entries, all on one level (no `depends_on`): the gitops entry first (`before-merge`), then API
and web build in parallel against the contract. No shared library: the web and the API share no code, only the HTTP
contract, whose rules the contract check copies into both repos.

## Contract

The Task API (`taskboard43-api`) is reached in the cluster at `http://taskboard43-api` (the website reads it from
`TASK_API_URL`). All bodies are JSON (`Content-Type: application/json`). No authentication (non-goal).

**Task object**

| field | type | notes |
|---|---|---|
| `id` | string | server-generated, opaque, unique across all instances and restarts |
| `title` | string | trimmed of leading and trailing whitespace, 1 to 200 characters |
| `due_date` | string or null | calendar date `YYYY-MM-DD`, past dates accepted; `null` when none (never omitted) |

**`GET /tasks`** → `200` with a JSON array of every task, oldest first (creation order), no pagination; `[]` when none.
→ `503` `{"detail": "Task storage is unavailable"}` when the database cannot be reached.

**`POST /tasks`** request `{"title": string, "due_date": string | null}`; `due_date` may be omitted (= null); unknown extra
fields are ignored.
→ `201` with the created task object.
→ `422` validation error (format under Errors) for `title` (missing, blank after trimming, over 200 characters) or
`due_date` (not a calendar date in `YYYY-MM-DD` form, such as `"2027-02-30"`, `"15.01.2027"`, `"2027-01-15T10:00:00"`); no
task is created.
→ `409` `{"detail": "Task limit of 10000 reached"}` when 10,000 tasks exist; no task is created.
→ `503` `{"detail": "Task storage is unavailable"}` when the database cannot be reached; no task is created.

**Probes of the API:** `GET /health` → `200` always while the process runs; `GET /ready` → `200` when a database query
succeeds, `503` when it does not.

### Rules

```yaml
rules:
  - id: title-required
    endpoint: POST /tasks
    field: title
    kind: required
    value: true
    code: missing
    provider: taskboard43-api
    consumers: [taskboard43-web]
  - id: title-min
    endpoint: POST /tasks
    field: title
    kind: min_length
    value: 1
    code: string_too_short
    provider: taskboard43-api
    consumers: [taskboard43-web]
  - id: title-max
    endpoint: POST /tasks
    field: title
    kind: max_length
    value: 200
    code: string_too_long
    provider: taskboard43-api
    consumers: [taskboard43-web]
```

Rules no tool checks: the title lengths count after trimming leading and trailing whitespace, so a whitespace-only title
violates `title-min` (code `string_too_short`). `due_date` must be `null`, absent, or a string matching `YYYY-MM-DD` that is
a real calendar date; a violation answers 422 with `loc` `["body", "due_date"]` and `type` `value_error`. The website applies
the same checks before sending (A6).

### Errors

`service-python` provider (FastAPI's native 422):

```yaml
errors:
  status: 422
  body: {list: detail, field: loc, rule: type, message: msg}
  unlisted: {message: "Tasks are unavailable right now. Please try again later."}
```

A 422 body is `{"detail": [{"loc": ["body", "<field>"], "msg": "<text>", "type": "<code>"}]}`; the website maps `loc` by its
last part (`title`, `due_date`) and shows `msg` next to that field. `409` and `503` carry `{"detail": "<text>"}`: on 409 the
website shows `detail` above the form; on 503 it shows the unavailable message. Any status the contract does not list
(other 4xx, 500, 502, 504), a body that is not the listed JSON, a refused connection or a timeout is treated like 503: the
website shows "Tasks are unavailable right now. Please try again later.", logs the status, keeps the entered values and
never renders an error page or stack trace.

### Timeouts

- Website server → `GET /tasks`: 10 s total; no retry. On timeout, refused connection or 503 the start page renders with
  the unavailable message in place of the list (the form stays visible).
- Website server → `POST /tasks`: 10 s total; never retried (a retry could create the task twice). On timeout the form
  shows the unavailable message and keeps the values.
- Task API → Postgres: connect timeout 3 s, statement timeout 5 s, connections checked before use (pre-ping) and a failed
  one discarded, so a task call answers 503 within 5 s while the database is down and works again as soon as it is back,
  without a restart. The API answers before the website gives up (5 s < 10 s).
- Task API `/ready` → Postgres: one `SELECT 1` with a 2 s timeout; `/health` never touches the database, so the pod is
  taken out of the Service but not restarted while the database is down.
- Website `/api/ready` does not call the Task API: the website keeps serving its page (AC-001.9) while the API is down.

## gitops-app PR

The gitops entry (`resource postgres`, `uses postgres` for `taskboard43-api`, `TASK_API_URL` for `taskboard43-web`) lands
first. `/system:ship` then pins the API's build in dev after its PR merges and the website's after all merge. After Argo
reconciles dev, verify: the CloudNativePG cluster of `postgres` is ready in `taskboard43-dev`; the API pod has
`DATABASE_URL` and `/ready` answers 200; a task created at `http://taskboard43-api.taskboard43-dev.localhost/tasks`
survives a rollout restart of the API; `http://taskboard43-web.taskboard43-dev.localhost/` lists it and creates a new one.
Staging follows by the existing `after-dev-smoke` promotion, not by this plan.
