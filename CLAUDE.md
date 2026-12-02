# Project notes for the AI assistant

## What this is
FinPlan Assistant: a web app for financial experts to plan client budgets,
schedule meetings and summarise the day's itinerary.

## Stack
React front end, Node.js (Express) API, PostgreSQL database.

## Structure (planned)
- client/   React app
- server/   Express API, split into modules: budgets, meetings, itinerary
- db/       schema and migrations

## Conventions
- Store all money as whole cents (integers), never floats.
- Keep each module (budgets, meetings, itinerary) in its own folder.
- Write tests for every new feature, especially money maths and meeting clashes.
- Use made-up sample data only. Never add real client data.
- Keep commits small: one feature or fix per commit.

## How to work
- Propose a plan and wait for approval before writing code.
- Explain your approach briefly and keep diffs small.
- Do not add features outside the current GitHub issue.
