# RapidFlo ERP v2

RapidFlo ERP is a multi-tenant Enterprise Resource Planning system for managing CRM, finance, HR, inventory, projects, and related business operations from a single web application.

## Features

Modules can be enabled or disabled per company:

- **Dashboard & Analytics** — KPI overview and chart-based reporting (Recharts)
- **CRM** — Leads, contacts, accounts, and opportunities
- **Finance & Accounting** — Quotes, invoices, expenses, payments, and ledger operations
- **Inventory** — Products, stock, warehouses, categories, and suppliers
- **Procurement** — Purchase orders and vendor management
- **HRMS** — Employee records, attendance, leave, and payroll
- **Project Management** — Projects, tasks, and timesheets
- **Support Desk** — Customer tickets and resolution tracking
- **Document Management** — Upload and retrieval of company documents
- **Workflows & Automation** — Configurable operational workflows
- **Multi-Tenant Architecture** — Central configuration database with per-company SQLite data stores
- **Role-Based Access Control** — Permissions for Super Admin, Company Admin, Manager, and User roles

## Technology Stack

### Frontend
- React 18, Vite
- React Router v6
- Lucide React (icons)
- Recharts (charts)
- Custom CSS

### Backend
- Node.js, Express
- better-sqlite3
- Multer (file uploads)
- jsonwebtoken (JWT authentication)
- helmet, cors, express-rate-limit

## Local Development

### Prerequisites
- Node.js 18+
- Git

### Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/freeatom/RapidfloERP_v2.git
   cd RapidfloERP_v2
