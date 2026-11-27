# LoanApp

LoanApp is a field-first loan-processing platform for microfinance institutions. It models a centralized application workflow for loan officers, verification teams, credit committees, branch managers, and system administrators.

## Implemented scope

The repository documents role-based access, loan application drafts and submission, Team Leader verification, Credit Committee approval, branch isolation, audit events, SLA tracking, in-app notifications, and document attachment support. The application lifecycle includes draft, submitted, verification, credit review, approved or rejected, and disbursed states.

## Technology

- React and TypeScript frontend
- Express.js and TypeScript backend
- Prisma ORM and PostgreSQL
- JWT authentication and role-based authorization
- REST API, OpenAPI documentation, Docker deployment configuration

## Status and verification

The repository identifies application workflow and verification as the current development milestone. Branch Manager disbursement authorization, advanced SLA dashboards, ODK integration, offline-first support, and mobile applications are listed as in progress or deferred.

The live URL at [loanapp.alvinphiri.online](https://loanapp.alvinphiri.online) returned HTTP 200, but the inspected page title identifies “OurStory — Conversation Archive.” Its association with the LoanApp repository could not be verified.

- [Source repository](https://github.com/Shadow-Layer/LoanApp)
- [Architecture documentation](https://github.com/Shadow-Layer/LoanApp/blob/docker/containerize/ARCHITECTURE.md)
