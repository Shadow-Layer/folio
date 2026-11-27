# LoanApp

LoanApp is a field-first loan processing platform for microfinance institutions. It organizes application submission, team-leader verification, credit-committee review, and branch-level oversight.

## Architecture and technology

The repository documents a React and TypeScript frontend, an Express and TypeScript REST API, Prisma data access, and PostgreSQL persistence. JWT authentication and role-based access control protect the application workflow.

## Implemented workflow

- Loan officers create and submit loan applications.
- Team leaders verify applications, request corrections, or reject them.
- Credit committees make final approval decisions with assessment notes.
- The system records audit events and tracks service-level events.
- Notifications and document attachments are part of the documented implementation.

The README lists Branch Manager disbursement authorization, advanced SLA dashboards, and ODK form integration as in progress. Offline-first support, advanced analytics, multi-language support, and mobile-native apps are listed as deferred.

## Status and verification

The repository README describes the project as actively developed and identifies its workflow milestone; that status text is dated August 2026. The supplied live URL currently returns page metadata for "OurStory - Conversation Archive", not LoanApp, so the LoanApp deployment and its runtime behavior could not be verified.

## Links

- [Open the supplied application URL](https://loanapp.alvinphiri.online)
- [LoanApp source repository](https://github.com/Shadow-Layer/LoanApp)
- [Repository README](https://github.com/Shadow-Layer/LoanApp/blob/docker/containerize/README.md)
- [Architecture documentation](https://github.com/Shadow-Layer/LoanApp/blob/docker/containerize/ARCHITECTURE.md)
