# Spring Boot Backend Roadmap — Questionnaire & Ability Mapping System

> **This roadmap is YOUR guide.** You build the code. I provide guidance when you ask.
> I will NOT build everything proactively — you decide what to isolate into separate files.

---

## Domain Summary

### Single-Aspect Questionnaire
- A questionnaire is tied to **exactly one ability** (aspect).
- It has **12 questions**.
- Each question has a **score/weight**.
- **Default behavior**: 12 questions contribute to a default average.
- **Custom mode**: define a total score (e.g., 100) and individual question scores — normalized so the total = 100%.
- Submitting all 12 answers produces **one score** for that single ability.

### 8 Aspects (Abilities)
- 8 predefined aspects (e.g., Logical Reasoning, Verbal Ability, etc.).
- Each questionnaire maps to exactly one ability.

### Ability Mapping Import/Export
- **Import** questionnaires → abilities in 3 modes:
  - **Overwrite**: clear all existing mappings, re-import fully.
  - **Upsert**: merge new mappings, keep existing, update conflicts.
  - **Delete**: remove specific mappings.
- **Export**: dump all current mappings (JSON/CSV).
- Every operation is **logged** (audit trail).

### GUI Testing Environment
- A small internal admin-style GUI (not production UI) to test the API.
- CRUD on questionnaires, manage questions, trigger imports/exports, view logs.

---

## Phase 1 — Foundation

- [ ] **1.1 Scaffold Spring Boot project** (Spring Initializr: Spring Web, Spring Data JPA, Lombok, H2 + PostgreSQL drivers)
- [ ] **1.2 Configure `application.yml`** — datasource, JPA, logging
- [ ] **1.3 Define domain entities:**
  - `Ability` (8 predefined abilities)
  - `Questionnaire` (linked to one Ability via FK)
  - `Question` (12 per questionnaire, each with score/weight)
  - `QuestionnaireResult` (answer snapshot → computed score)
  - `ImportLog` (audit log of import/export operations)
- [ ] **1.4 Database schema** (Flyway or Liquibase migration)
- [ ] **1.5 Repository layer** — JPA repositories for all entities

## Phase 2 — Core Business Logic

- [ ] **2.1 Questionnaire scoring service**
  - Default: simple average of 12 questions
  - Custom: normalize per-question scores to total 100%
- [ ] **2.2 Result computation** — submit answers → compute score → store result
- [ ] **2.3 Ability management** — CRUD for 8 aspects
- [ ] **2.4 Question management** — add/update/delete questions per questionnaire
- [ ] **2.5 Validation** — ensure 12 questions, scores normalize to 100, one ability per questionnaire

## Phase 3 — Import/Export & Audit

- [ ] **3.1 Ability mapping API** (single CRUD endpoint for questionnaire→ability mapping)
- [ ] **3.2 Import service** — supports 3 modes:
  - **Overwrite**: clear all mappings for a questionnaire/ability, re-import
  - **Upsert**: merge new mappings, keep existing, update conflicts
  - **Delete**: remove specific mappings
- [ ] **3.3 Export service** — dump all current mappings (JSON/CSV)
- [ ] **3.4 ImportLog** — auto-create a log entry for every import/export with: user, mode, timestamp, before-state summary, after-state summary
- [ ] **3.5 Import format spec** — define the import schema (what the file/payload looks like)

## Phase 4 — API Layer

- [ ] **4.1 REST controllers** for:
  - `GET/POST /api/abilities`
  - `GET/POST/PUT/DELETE /api/questionnaires`
  - `GET/POST /api/questionnaires/{id}/questions`
  - `POST /api/questionnaires/{id}/submit` (answer → score)
  - `POST/GET /api/ability-mapping/import` (import with mode param)
  - `GET /api/ability-mapping/export`
  - `GET /api/import-logs`
- [ ] **4.2 DTOs** (request/response objects, separate from entities)
- [ ] **4.3 Global exception handling** (`@RestControllerAdvice`)
- [ ] **4.4 Swagger/OpenAPI** for API exploration

## Phase 5 — Internal GUI

- [ ] **5.1 Serve static HTML/JS** from `src/main/resources/static/`
- [ ] **5.2 Simple forms** for:
  - Create/edit questionnaire, manage 12 questions & weights
  - View 8 abilities
  - Trigger import (paste JSON or upload file), choose mode
  - View export preview
  - Browse import logs with filters
- [ ] **5.3 Fetch API calls** — vanilla JS or a tiny framework (htmx recommended for simplicity)
- [ ] **5.4 Basic auth** (spring security with form login, simplest possible)

## Phase 6 — Testing & Polish

- [ ] **6.1 Integration tests** for scoring logic
- [ ] **6.2 Test import/export edge cases** (overwrite vs upsert correctness)
- [ ] **6.3 API documentation** (OpenAPI)
- [ ] **6.4 Seed data** (pre-populate 8 abilities for testing)

---

## Working Agreement

- **You** decide when to isolate code into separate files.
- **You** build. **I** guide.
- Ask me anything — entity design, service structure, API shapes, GUI tech choices.
