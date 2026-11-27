# Tenga Inventory POS

Tenga Inventory POS is an inventory and point-of-sale application under active development. It combines a React/TypeScript interface with a Python API and relational database.

## Scope

The repository includes organization setup, user and role support, product and inventory workflows, point-of-sale routes, sale and stock movements, cash/till sessions, migrations, backup scripts, Docker Compose configuration, and API documentation. The README reports completed verification for an isolated source checkout and a browser sign-in screen, but it explicitly marks full production acceptance as pending.

## Technology

- React 19 and TypeScript frontend
- Vite and Tailwind CSS
- FastAPI and SQLAlchemy backend
- PostgreSQL with Alembic migrations
- Docker Compose and Nginx
- Zustand, TanStack Query, and Axios

## Status and verification

Customer and supplier returns are out of scope for the current release. Native network-offline and inventory synchronization scenarios, representative populated-database upgrade testing, and live Paynow/FDMS/ZIMRA provider behavior remain unverified.

The live URL at [tenga.alvinphiri.online](https://tenga.alvinphiri.online) responded with HTTP 200 and exposed the “Tenga Inventory POS” title. Repository documentation reports environment and existing-deployment caveats that remain relevant to production use.

- [Source repository](https://github.com/Shadow-Layer/tenga)
- [API documentation](https://github.com/Shadow-Layer/tenga/blob/main/API_DOCS.md)
