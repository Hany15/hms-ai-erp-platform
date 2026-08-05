<div align="center">

# HMS — High Med Support

### Enterprise ERP & AI Platform for Medical Equipment Businesses

**Multi-Tenant ERP · Healthcare Operations · Saudi ZATCA · Offline AI · Arabic & English**

<br>

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python\&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-Backend-009688?logo=fastapi\&logoColor=white)](https://fastapi.tiangolo.com/)
[![React](https://img.shields.io/badge/React-Frontend-61DAFB?logo=react\&logoColor=black)](https://react.dev/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?logo=postgresql\&logoColor=white)](https://www.postgresql.org/)
[![Docker](https://img.shields.io/badge/Docker-Deployment-2496ED?logo=docker\&logoColor=white)](https://www.docker.com/)
[![AI](https://img.shields.io/badge/AI-Offline%20%2B%20LLM-8A2BE2)](#ai-capabilities)
[![License](https://img.shields.io/badge/License-Proprietary-red)](#license--source-code)

<br>

> A full-stack, multi-tenant ERP platform designed for companies that sell, maintain, and support medical equipment and healthcare solutions.

**Inventory · Procurement · Sales · Finance · CRM · Maintenance · HR · ZATCA · Analytics · AI**

</div>

---

## 🚀 Project Overview

**HMS — High Med Support** is an enterprise-grade ERP platform built specifically for medical equipment and healthcare-support businesses.

The platform combines essential ERP operations with healthcare-focused workflows, including:

* Medical equipment inventory and warehouse management
* Procurement and supplier operations
* Sales, quotations, invoicing, and receivables
* Maintenance and field-service management
* Customer relationship management
* Employee and attendance management
* Saudi VAT and ZATCA Phase 1 e-invoicing
* Real-time reports and demand forecasting
* Embedded offline AI business insights
* Optional LLM-powered AI agents

Unlike generic ERP systems, HMS treats the complete customer lifecycle as a connected workflow:

```text
Lead
  ↓
Customer
  ↓
Quotation
  ↓
Sales Order
  ↓
Invoice & Payment
  ↓
Medical Device
  ↓
Maintenance & Support
```

---

## ✨ Key Highlights

<table>
<tr>
<td width="50%">

### 🏢 Multi-Tenant by Design

Each company operates in an isolated environment with tenant-aware application logic and PostgreSQL Row-Level Security.

</td>

<td width="50%">

### 🤖 AI That Works Offline

The built-in Smart Advisor provides business insights without requiring an API key, internet connection, or external AI provider.

</td>
</tr>

<tr>
<td width="50%">

### 🏥 Built for Medical Operations

Medical devices, service tickets, technicians, maintenance history, and customer support workflows are first-class features.

</td>

<td width="50%">

### 🇸🇦 Saudi Business Support

Native VAT calculation, ZATCA Phase 1 QR codes, tax invoices, and Zakat estimation.

</td>
</tr>

<tr>
<td width="50%">

### 🌍 Arabic & English

Full bilingual support with automatic RTL/LTR layout switching.

</td>

<td width="50%">

### 🔐 Enterprise Security

JWT authentication, refresh-token rotation, role-based access control, audit logs, and database-level tenant isolation.

</td>
</tr>
</table>

---

# 🧩 Core Modules

## 📦 Inventory & Warehouse

* Medical devices and healthcare solutions
* Product categories, brands, and units
* Multiple warehouses and storage locations
* Barcode support
* Stock movement history
* Inventory adjustments
* Live stock availability
* Low-stock monitoring
* Inventory valuation

> Stock quantities are calculated from transaction history rather than stored as editable static values.

---

## 🛒 Procurement

* Supplier management
* Purchase orders
* Goods receipt workflows
* Purchase returns
* Procurement history
* Reorder recommendations
* Demand-based inventory planning

---

## 💼 Sales & CRM

* Lead management
* Sales pipeline
* Customer conversion
* Customer profiles
* Quotations and offers
* Sales orders
* Delivery tracking
* Customer receivables
* Customer activity history

---

## 💰 Finance & Accounting

* Double-entry accounting
* Automated journal entries
* Configurable account mapping
* Invoice and payment posting
* Customer balances
* Accounts receivable aging
* Financial period closing
* Accounting period protection

---

## 🧾 Invoicing & Saudi ZATCA

* VAT-compliant invoices
* Saudi ZATCA Phase 1 QR code generation
* Seller and VAT information
* VAT-inclusive totals
* Invoice payment tracking
* Outstanding balance calculation
* Zakat estimation based on financial data

> ZATCA Phase 2 integration is intentionally excluded because it requires official credentials from a live Saudi business.

---

## 🛠️ Maintenance & Field Service

* Medical equipment service records
* Maintenance requests
* Service tickets
* Technician assignment
* Priority management
* Status tracking

```text
Pending
   ↓
In Progress
   ↓
On Hold
   ↓
Completed
```

The system connects customers, medical devices, technicians, and service history in one operational workflow.

---

## 👥 Employees & Attendance

* Employee accounts
* Department management
* Role assignment
* Check-in and check-out
* Attendance records
* Administrative account management

---

## 📊 Reports & Analytics

* Sales reports
* Inventory reports
* Inventory valuation
* Low-stock reports
* Customer receivables
* Aging analysis
* Business KPIs
* Product demand forecasting

---

# 🤖 AI Capabilities

HMS uses two separate AI layers to balance reliability, privacy, and advanced automation.

## 1. Smart Advisor — Offline AI

The built-in Smart Advisor is a deterministic, rule-based business intelligence engine.

It can analyze:

* Inventory availability
* Low-stock risks
* Sales activity
* Customer receivables
* Financial indicators
* Operational trends

### Advantages

✅ No API key required
✅ No internet connection required
✅ No external AI service
✅ No vendor lock-in
✅ Predictable and reliable results
✅ Supports English and Arabic

---

## 2. AI Workforce — Optional LLM Agents

An optional provider-agnostic AI layer enables conversational agents that can access approved business tools and services.

Supported providers include:

* OpenAI
* Anthropic
* Google Gemini
* Local Ollama models

Available AI specialists include:

* Inventory Agent
* Sales Agent
* Purchasing Agent

The architecture allows additional specialized agents to be added without changing the ERP core.

---

# 🏗️ Architecture

HMS follows **Clean Architecture** principles to keep business rules independent from frameworks, databases, and UI technologies.

```text
┌──────────────────────────────┐
│       React Frontend         │
│  Responsive · RTL · Themes   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       FastAPI REST API       │
│ Authentication · Validation  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Service Layer          │
│ Business Rules · Permissions │
│ Tenant Validation            │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│       Domain Layer           │
│ Entities · Business Logic    │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│     Repository Layer         │
│ PostgreSQL · Redis           │
└──────────────────────────────┘
```

Business logic, tenant validation, and permission checks are implemented in the service layer rather than being scattered across API endpoints.

---

# 🛠️ Technology Stack

| Layer                   | Technologies                                     |
| ----------------------- | ------------------------------------------------ |
| **Backend**             | Python, FastAPI                                  |
| **Database**            | PostgreSQL                                       |
| **ORM**                 | SQLAlchemy 2.0                                   |
| **Database Migrations** | Alembic                                          |
| **Caching & AI Memory** | Redis                                            |
| **Frontend**            | React, Vite                                      |
| **Authentication**      | JWT, Refresh Token Rotation                      |
| **Architecture**        | Clean Architecture                               |
| **Deployment**          | Docker                                           |
| **Testing**             | Unit Tests, Integration Tests                    |
| **AI**                  | Rule-Based AI, OpenAI, Anthropic, Gemini, Ollama |
| **Localization**        | English, Arabic, RTL                             |
| **Security**            | RBAC, PostgreSQL RLS, Audit Logs                 |

---

# 🔐 Security & Multi-Tenancy

HMS uses multiple layers of protection to isolate company data and enforce access control.

### Tenant Isolation

Each company is isolated using:

1. Tenant-aware application logic
2. PostgreSQL Row-Level Security

This provides defense in depth and reduces the risk of cross-company data exposure.

### Authentication

* JWT access tokens
* Short-lived sessions
* Refresh-token rotation
* Protected API endpoints

### Authorization

* Company-specific roles
* Granular permissions
* Permission validation on every protected operation

### Auditability

Sensitive administrative operations are recorded in an audit trail, including:

* Role changes
* Permission changes
* Administrative actions
* Sensitive record operations

---

# 🖥️ Screenshots

> The screenshots below are portfolio demonstrations based on the real application's structure and workflows. No proprietary source code or customer data is exposed.

## Dashboard

Real-time business KPIs, AI insights, Zakat estimation, and ZATCA compliance information.

![HMS Dashboard](docs/screenshots/dashboard.svg)

---

## Medical Products

Medical devices and healthcare solutions managed through a unified inventory system.

![HMS Products](docs/screenshots/products.svg)

---

## Customer 360° Profile

Customer information, maintenance history, quotations, invoices, and receivables in one view.

![HMS Customer Profile](docs/screenshots/customers.svg)

---

## ZATCA Invoice

VAT-compliant invoicing with an integrated ZATCA Phase 1 QR code.

![HMS ZATCA Invoice](docs/screenshots/invoice-zatca.svg)

---

## Maintenance Management

A visual service workflow for tracking maintenance requests and technician activity.

![HMS Maintenance](docs/screenshots/maintenance.svg)

---

## Smart Advisor

Offline AI-powered business insights based on operational and financial data.

![HMS Smart Advisor](docs/screenshots/advisor.svg)

---

# 🧪 Engineering Quality

The project includes:

* Automated unit tests
* Integration tests using PostgreSQL
* Database security validation
* Migration-chain validation
* Code linting
* Static type checking
* Continuous integration workflows
* Architecture Decision Records

The backend and frontend were designed as maintainable production-oriented systems rather than a single prototype or demonstration application.

---

# 📌 Project Status

| Area                     | Status                     |
| ------------------------ | -------------------------- |
| ERP Core                 | ✅ Complete                 |
| Inventory                | ✅ Complete                 |
| Procurement              | ✅ Complete                 |
| Sales                    | ✅ Complete                 |
| Finance                  | ✅ Complete                 |
| CRM                      | ✅ Complete                 |
| Maintenance              | ✅ Complete                 |
| HR & Attendance          | ✅ Complete                 |
| ZATCA Phase 1            | ✅ Complete                 |
| Arabic & English         | ✅ Complete                 |
| Offline Smart Advisor    | ✅ Complete                 |
| AI Workforce             | 🟡 Core Agents Implemented |
| ZATCA Phase 2            | ⏳ Planned                  |
| Extended AI Agent Roster | ⏳ Planned                  |

---

# 👨‍💻 My Role

**Mohamed Hany Reda**
Software Engineer · AI Solutions Specialist · Product Builder

Responsibilities included:

* Product architecture and technical design
* Backend engineering
* ERP business logic
* Multi-tenant architecture
* Database design
* Security and permission systems
* AI integration
* Frontend development
* API design
* Testing and quality assurance
* Deployment architecture

---

# 🔒 License & Source Code

This repository is a **portfolio showcase**.

HMS is proprietary commercial software. The complete source code, internal architecture documents, database implementation, and production configuration are private and are not distributed through this repository.

The repository is intended to demonstrate:

* Product scope
* Engineering architecture
* Technical capabilities
* User experience
* AI integration
* Enterprise software design

For product demonstrations, licensing, technical discussions, or collaboration opportunities, please contact the project owner.

---

<div align="center">

## Built by Mohamed Hany Reda

**Enterprise Software · ERP Systems · AI Solutions · Full-Stack Development**

<br>

⭐ If this project interests you, feel free to explore the repository and connect.

</div>
