# Terrava

Terrava is a web-based land listing and transaction management system for buyers, sellers, and administrators. It combines property maps, transaction management, notifications, activity logs, and a blockchain ledger.

**Live application:** https://caps-terrava.vercel.app/  
**API health:** https://terrava-api.onrender.com/api/health

## Features and roles

- **Buyer:** browse listings and maps, save properties, send inquiries, and follow transactions.
- **Seller:** manage listings and inquiries, follow transactions, and change a temporary password when required.
- **Administrator:** manage users, listings, branches, transactions, installment accounts, activity logs, and the blockchain ledger.
- **Account security:** email verification, password reset, and role-based access.
- **Operations:** in-app notifications, searchable activity logs, and transaction history. Ethereum integration requires separate network and contract configuration.

Features that send email, store photos, or use blockchain require their respective external services to be configured. Availability depends on those services and the deployed environment.

## Technology

React and Vite, Node.js and Express, PostgreSQL with Sequelize, Supabase Storage, Leaflet, and Ethereum/Sepolia integration. Production uses Vercel for the frontend, Render for the API, and Supabase for the database and storage.

## Repository layout

- `client/` — React frontend.
- `server/` — Express API, models, integration services, and migration scripts.
- `hardhat-deploy/` — smart contract deployment project.
- `DEPLOYMENT.md` — deployment notes.

The submission combines the frontend and API from the two live deployment branches. Publishing this repository does not change the existing deployment configuration.

## Local setup

Requirements: Node.js and npm (use a recent Node.js LTS version), a PostgreSQL database, and optional service accounts for email, storage, and blockchain.

1. Copy `server/.env.example` to `server/.env` and fill in your own values. At minimum configure the database, a strong `JWT_SECRET`, and the local `FRONTEND_URL`. Never commit this file.
2. Copy `client/.env.example` to `client/.env`. For local development, `VITE_API_URL=/api` uses the Vite proxy to the API at port 5000.
3. Install dependencies separately in each folder:

   ```sh
   cd server
   npm install
   cd ../client
   npm install
   ```

4. For a **new, isolated development database**, temporarily set `RUN_DB_MIGRATIONS=true` in the server environment and start the API with `npm start` from `server/`. This invokes Sequelize synchronization and some compatibility changes. Existing deployments require a reviewed migration plan and a backup; keep it `false` in production.
5. In a second terminal, run `npm run dev` from `client/` and open the local Vite URL, usually `http://localhost:5173`.

To build the frontend, run `npm run build` in `client/`. The frontend build is created in `client/dist/`.

`server/scripts/migrate-audit-logs.sql` sets up the audit table and append-only protection for Supabase. Review it before applying it to an existing database; its trigger creation is not safe to repeat without checking the existing trigger. Other migration scripts in `server/scripts/` address specific upgrades and should be reviewed before use.

**Demo data warning:** `npm run seed` in `server/` drops and recreates tables. It is only for a disposable development database, requires `ALLOW_DESTRUCTIVE_SEED=true` and `DEMO_SEED_PASSWORD`, and is disabled when `NODE_ENV=production`. Never run it against live data. The legacy `server/migrate-to-postgres.js` also performs destructive synchronization and is not a routine production migration.

## Configuration and access

- `server/.env.example` documents database, JWT, CORS, Supabase, Brevo, SMTP, Google sign-in, SMS, and Ethereum settings. Configure only integrations you intend to use. For Brevo, use a verified sender and a private API key.
- `client/.env.example` documents the API URL and optional Google client ID. Do not put service-role keys or private credentials in client variables.
- The project team should provide evaluator accounts and credentials privately; credentials are not included in this public repository.
- Free services may sleep, impose delivery restrictions, or require account activation. Test email, password reset, uploads, notifications, and blockchain against the intended deployment before a demonstration.

## Project team

| Member | Role |
| --- | --- |
| Homer J. Batawang | Project Analyst |
| Rodsteven S. Labad | Programmer / Developer |
| Cristian li G. Madrona | Project Manager |

Group number: to be supplied by the project team.
