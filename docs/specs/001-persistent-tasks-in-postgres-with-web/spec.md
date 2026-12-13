---
spec_id: 001-persistent-tasks-in-postgres-with-web
title: Persistent tasks in Postgres with web task list and create
status: done
priority: P1
shape: gitops-app
---

# 001 — Persistent tasks in Postgres with web task list and create

## Problem

The Task API of taskboard43 keeps tasks only in memory: every restart or redeploy of the API loses all tasks, and two running instances of it would each hold their own tasks. People also cannot use the taskboard without an HTTP client, because the website is still the bare template and is not connected to the API. Now that creating and listing tasks works, tasks have to survive deploys and be usable from the browser for the taskboard to be of any use.

## Stories

As a taskboard user, I want the tasks I create to still be there after the system is restarted or redeployed, so that I can rely on the taskboard as my list of things to do.
**Repos:** taskboard43-api, taskboard43-gitops

As a taskboard user, I want to see all tasks in the website, so that I do not need an HTTP client to read my list.
**Repos:** taskboard43-web, taskboard43-gitops

As a taskboard user, I want to create a task with a title and an optional due date in the website, so that I can write down what I have to do from the browser.
**Repos:** taskboard43-web, taskboard43-api

## Acceptance criteria

- **AC-001.1** Given a task "Buy milk" with due date `2027-01-15` was created with `POST /tasks`, when every instance of the Task API is restarted or redeployed, then `GET /tasks` still returns that task with the same `id`, `title` and `due_date`.
- **AC-001.2** Given two instances of the Task API run at the same time, when a task is created through one of them, then a `GET /tasks` answered by the other one contains that task.
- **AC-001.3** Given the Task API stores tasks in the database, when clients call `POST /tasks` and `GET /tasks`, then the request and response fields, the oldest-first order, the 422 validation errors for `title` (missing, blank, over 200 characters) and `due_date` (not `YYYY-MM-DD`), and the 409 at 10,000 tasks behave exactly as they did with in-memory storage. (guard)
- **AC-001.4** Given the database cannot be reached, when a client calls `GET /tasks` or `POST /tasks`, then the response is 503 with a message saying the task storage is unavailable, no task is created, the readiness check answers 503 while the liveness check keeps answering 200, and once the database is reachable again both task calls work without restarting the API.
- **AC-001.5** Given tasks "A" (due `2027-01-15`), "B" (no due date) and "C" exist, when a person opens the website's start page, then it lists exactly those three tasks oldest first, each showing its title and its due date as `2027-01-15`, or "No due date" when it has none.
- **AC-001.6** Given no task exists, when a person opens the website's start page, then it shows the text "No tasks yet" and the form to create a task.
- **AC-001.7** Given the start page is open, when a person enters the title "Call Bob" and the due date `2027-02-01` and submits the form, then the task appears at the end of the list without the person reloading the page, the form is cleared, and the task is still listed after a reload of the page.
- **AC-001.8** Given the start page is open, when a person submits the form with an empty or whitespace-only title, a title over 200 characters, or a due date that is not a calendar date, then the page shows an error message next to the offending field, keeps the entered values, and no task is created.
- **AC-001.9** Given the Task API or its database is unavailable, when a person opens the start page or submits the form, then the page still loads and shows the message "Tasks are unavailable right now. Please try again later." instead of the list or the created task, and no error page or stack trace is shown.

## Non-goals

- Authentication, users and ownership of tasks: anyone who can open the website (or reach the API) sees and creates all tasks without logging in; authentication comes with a later spec (decided 2026-12-13).
- Editing, completing or deleting tasks, in the API or in the website.
- Filtering, search, sorting options and pagination of the list.
- Further task fields (description, status, priority, tags).
- Carrying over tasks that the in-memory API holds at the moment of the switch: they are discarded as test data, with no migration (decided 2026-12-13).
- Backups and restore of the database; a later spec decides them.
- Reaching staging or prod: the components run in dev today; promotion is separate and this spec does not restrict it.

## Assumptions

- **A1** The existing task API stays unchanged: same endpoints, fields, validation rules and order; only where tasks are kept changes (other option: extend the API in the same spec; affects AC-001.3).
- **A2** The limit of 10,000 tasks is kept, answering 409 as before, so that storage stays bounded (other option: drop the limit now that tasks are not in memory; affects AC-001.3).
- **A3** A single Postgres database inside the system's own cluster, declared as the system's resource and used only by the Task API, holds the tasks; it is available in every environment the API runs in (other option: an external managed database; affects AC-001.1, AC-001.2).
- **A4** When the database is unreachable the task endpoints answer 503 and readiness reports not ready, while liveness stays healthy so that the API is not restarted in a loop (other option: keep readiness independent of the database; affects AC-001.4).
- **A5** The website shows list and create form on its start page, one page, no navigation (other option: separate pages for list and create; affects AC-001.5 to AC-001.9).
- **A6** The website checks title (1 to 200 characters after trimming) and due date before sending, using the same rules as the API, and also shows the API's 422 field errors next to the field (other option: rely on the API's errors only; affects AC-001.8).
- **A7** A new task is added to the visible list from the create response, without reloading the whole list (other option: reload the list after each create; affects AC-001.7).
- **A8** Due dates are shown as `YYYY-MM-DD`, the API's own form, and a missing one as "No due date" (other option: a localized date format; affects AC-001.5).
- **A9** All website texts are in English, with the wording in AC-001.6, AC-001.8 and AC-001.9 (other option: German; affects AC-001.6, AC-001.8, AC-001.9).

## Notes for the architect

- The website can reach the Task API by its service name inside the environment; the wiring belongs in `system.yaml` as configuration of the system, not in the website's image.
- Whether the browser calls the API directly or through the website's server is the architect's choice; calling through the website's server avoids cross-origin setup.

## Open questions

- ~~May anyone who can open the website see and create all tasks without logging in, as the API already allows today? (suggested: yes, no authentication in this slice, a later spec adds it; affects AC-001.5, AC-001.7, Non-goals)~~ Answered 2026-12-13: yes, no login in this slice; authentication is a later spec; listed under Non-goals.
- ~~Tasks currently held in memory by the running API in dev are lost at the switch to the database and not migrated. Is that acceptable? (suggested: yes, discard them, they are test data; affects Non-goals)~~ Answered 2026-12-13: yes, they are discarded as test data, no migration; listed under Non-goals.

<!-- Priority levels (spec 196) for the product-manager's PRIORITY line: P0 an outage, data loss, a security problem, or something that blocks all other work; P1 a normal bug or feature; the fallback when nothing signals urgency; P2 cosmetic, a convenience, or something with an easy workaround. A reason is "P<n>: <phrase>", one of: P0: outage, data loss, security problem, blocks all other work; P1: normal bug or feature; P2: cosmetic, convenience, easy workaround. -->

## Changelog

- 2026-12-13 created
- 2026-12-13 priority P1 proposed: P1: normal bug or feature
- 2026-12-13 amended: open questions answered (no login in this slice; in-memory tasks discarded, no migration), folded into Non-goals
- 2026-12-13 approved
- 2026-12-13 building
- 2026-12-13 done
