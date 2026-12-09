<img src="assets/banner.svg" width="100%" alt="Case study · AcroLatina. From WhatsApp and Excel to its own system. Bookings · Attendance · Levels · Payments">

Management platform for an acroyoga school in Buenos Aires, in production since October 2026.
· [acrolatina.com.ar](https://acrolatina.com.ar)

> The source code belongs to the client and stays private. This repository explains the problem,
> the decisions and how the system was built.

## The problem

The school ran classes, groups and payments across WhatsApp and Excel: 50–80 students,
several zones and venues, monthly fees and workshops. Knowing who paid, who booked
and how many hours each student had meant asking or searching through chats.

## What was built

Two panels, one for the admin and one for students. Light and dark themes, mobile first.

<p>
  <img src="assets/acro-alumnos-oscuro.jpg" width="49%" alt="Admin: student directory with level, hours, zones and regularity (names blurred)">
  <img src="assets/acro-clases-oscuro.jpg" width="49%" alt="Admin: upcoming classes with venue and capacity">
</p>
<p align="center">
  <img src="assets/mobile-admin-menu.jpg" width="24%" alt="Mobile: admin menu">
  <img src="assets/mobile-admin-clases.jpg" width="24%" alt="Mobile: classes list">
</p>

- **Students:** sign-up with email or Google, class booking with live capacity,
  level progress by hours, payment report with receipt upload.
- **Admin:** student approval and directory with regularity, classes and workshops,
  attendance (present · absent · bonified), payment review queue, CSV exports.
- **Business rules:** 3 levels by hours (0–40 · 41–130 · 131+), monthly fee by zone
  with 5% off for several zones, receipts deleted 6 months after review.

## How it was built

- Scope agreed with the client in a written proposal, with an explicit out-of-scope list.
- MVP: first commit on 20 Sep 2026, in production on 6 Oct 2026.
- After launch, 11 stages requested by the client. Each one starts with a design spec
  approved by the client and a step-by-step plan, before any code.
- Spec-Driven Development with AI agents: spec → plan → implementation → tests →
  manual pass against the real database.

## Architecture

```mermaid
flowchart LR
  FE["Frontend<br/>React · Vite · Tailwind<br/>admin and student panels"]
  AUTH["Supabase Auth<br/>email · Google"]
  subgraph API["API · Node.js + Express"]
    direction TB
    HTTP["Interfaces<br/>routes · controllers · Zod"]
    APP["Application<br/>use cases"]
    DOM["Domain<br/>entities · rules · ports"]
    INF["Infrastructure<br/>Supabase adapters<br/>in-memory adapters (tests)"]
    HTTP --> APP --> DOM
    INF -. implements ports .-> DOM
  end
  DB[("Supabase<br/>PostgreSQL · Storage")]
  FE -- login --> AUTH
  FE -- "HTTPS + JWT" --> HTTP
  INF --> DB
```

- **Hexagonal:** the domain is plain TypeScript, with no Express or Supabase. Supabase
  adapters in production, in-memory adapters in tests.
- **Result&lt;T, E&gt;** instead of exceptions for business errors; **Zod** validates every
  input before it reaches a use case.
- **Atomic operations in PostgreSQL:** booking locks the class row. Tested with
  5 simultaneous bookings against a capacity of 2: exactly 2 succeeded, no overbooking.
  Marking attendance adds hours and recalculates the level in one transaction.
- **Monorepo** with pnpm and Turborepo, with a shared types package for frontend and API.
- **Vercel:** frontend and API as two projects from the same repo, plus a daily cron job.

## Testing

| Layer | How |
|---|---|
| Domain | Unit tests, no mocks |
| Use cases | In-memory repositories |
| HTTP API | Request → response against an ephemeral server |
| Frontend | Pure logic: access rules, forms, formatting |

450+ tests with Vitest. Every new use case ships with a happy-path and an error-path test;
every critical business rule has its own test.

## Working with AI agents

- **AGENTS.md** as the entry point: what the repo is, how to navigate it, and golden rules
  (the domain imports no framework, Result pattern, Zod first, MVP scope).
- **.agentic-rules/**: architecture, coding standards, testing, security and deploy,
  versioned with the code.
- **docs/**: database schema, business rules, flows and a roadmap with every decision.
  Agents read these before assuming anything.

## Lessons learned

- A test with a fixed "future" date broke once that date passed. Rule: dates relative to now.
- Dates without time travel as UTC midnight; tests run in Argentina's time zone
  to catch the one-day shift.
- iPhone Safari zooms into inputs under 16 px, so every mobile input is 16 px.
- In a monorepo, Vercel looked for a `public` folder at the root, so deploys failed
  until each project got its own configuration.

## Stack

React · TypeScript · Vite · Tailwind CSS · React Query · Node.js · Express · Zod ·
Supabase (PostgreSQL, Auth, Storage) · Vitest · pnpm · Turborepo · Vercel

---

Built by Carlos Osmar Cáceres · COC Solución Digital · [LinkedIn](https://www.linkedin.com/in/carlos-osmar-caceres)
