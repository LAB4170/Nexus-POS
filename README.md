# Nexus POS

**Point of sale and inventory management for multi-business operations.**

Nexus POS is a business operations application focused on connecting sales, products, inventory, expenses, and customer balances. The repository documents a tenant-aware architecture intended to keep each business's operational records separated.

## Product capabilities

### Business and data separation

- Business-scoped records for products, sales, expenses, and debts.
- Tenant context applied through backend middleware.
- Shared database design using a business identifier to scope records.

### Sales and inventory

- Product catalogue and stock management.
- Support for piece-based and weight/volume-based quantities.
- Validation for whole-number and fractional units.
- Inventory status and operational updates.

### Operational experience

- Real-time update support through Socket.IO.
- Polling fallback for less reliable network environments.
- Dashboard and reporting interfaces using chart components.

### Identity and protection

- Firebase Authentication and Firebase Admin integration.
- Backend access control and tenant-aware request handling.
- Environment-based configuration for sensitive values.

## Technology

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, Vite, Tailwind CSS, Lucide React, Recharts |
| Backend | Node.js, Express |
| Database | PostgreSQL |
| Data access | Knex.js |
| Authentication | Firebase Authentication / Firebase Admin |
| Real-time | Socket.IO |
| Scheduled tasks | Node-cron |

## Architecture at a glance

```text
Browser
  |
  v
React application
  |
  v
Express API
  |-- Authentication and authorisation
  |-- Tenant/business context
  |-- Product, sales and inventory workflows
  |
  v
PostgreSQL
```

## Repository structure

```text
Nexus-POS/
├── backend/
│   ├── config/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   └── server.js
├── frontend-react/
│   └── src/
│       ├── pages/
│       ├── components/
│       └── context/
└── scripts/
```

## Local setup

### Requirements

- Node.js
- PostgreSQL
- Firebase project credentials for authentication

### Backend

```bash
cd backend
npm install
```

Configure the database and Firebase settings in a local `.env` file. Keep real credentials and service-account files out of Git.

The repository currently documents a schema initialisation script:

```bash
node manual_schema.js
npm start
```

Review the backend package scripts and configuration before running commands in a different environment.

### Frontend

```bash
cd frontend-react
npm install
npm run dev
```

## Engineering considerations

A multi-tenant system must enforce business isolation at the API and data-access layers, not only in the interface. Before deploying changes, verify:

- Every read and write is scoped to the authenticated user's business.
- Business identifiers cannot be spoofed by client requests.
- Database constraints and indexes support tenant-scoped access.
- Inventory updates are safe under concurrent sales.
- Financial and stock-changing actions are auditable.
- Authentication and authorisation are tested on protected endpoints.

## Project status

This README describes the architecture and capabilities documented in the repository. It is not a production-readiness certification. Verify current deployment, tests, access controls, and data isolation before using the system with live business records.

## Contributing

Use focused branches, describe the user or business problem being addressed, and include tests or reproducible verification steps. Never commit credentials, production data, or customer information.

## License

The repository's intended license should be confirmed and declared with a LICENSE file before external redistribution.
