# Universal Business Platform — Complete Development Document

**Version:** 1.0  **Status:** Development Ready  **Date:** 2026-08-18
**Owner:** Product / Engineering Team  **Tech Stack:** Node.js + TypeScript + React + PostgreSQL
**Product:** Tally + Shopify + SaaS fusion — configurable business platform for ANY industry

---

## 1. Project Overview & Vision

### 1.1 Platform Kya Hai?

Ye ek **universal, configurable, multi-tenant business management platform** hai jo kisi bhi business type pe kaam kare — chahe wo pizza delivery ho, insurance company ho, hardware seller ho, ya koi bhi aur business. Tally ki tarah configurable, Shopify ki tarah extensible, aur SaaS ki tarah accessible.

### 1.2 Kyun Ban Raha Hai?

| Problem | Current Solutions | Gap |
|---------|------------------|-----|
| Har business ka alag software chahiye | Tally, QuickBooks, Zoho, Odoo | Ek software sab ke liye nahi hai |
| Configuration nahi hoti | Hardcoded business logic | Industry-specific nahi badal sakta |
| Offline support nahi | Cloud-only SaaS | Internet nahi hai to kaam nahi |
| Plugin system nahi | Monolithic apps | Naya feature add karna mushkil |
| Multi-tenancy expensive | Per-tenant deployment | Chhote businesses afford nahi kar sakte |

### 1.3 Target Users

| User Type | Example | Needs |
|-----------|---------|-------|
| **Small Business Owner** | Pizza shop, hardware store | Simple invoicing, inventory, GST/tax |
| **Insurance Company** | P&C, Life, Health | Policy mgmt, claims, reinsurance, commission |
| **Service Provider** | Consultant, freelancer | Time tracking, project billing, expenses |
| **Retailer** | Multi-location shop | POS, inventory, purchase orders |
| **Manufacturer** | Small factory | BOM, work orders, raw material tracking |
| **Accountant/CA** | Accounting firm | Multi-client management, reporting |

### 1.4 Competitive Landscape

| Feature | Our Platform | Tally | QuickBooks | Xero | Odoo |
|---------|-------------|-------|-----------|------|------|
| **Multi-Industry** | Yes (configurable) | Limited | Limited | Limited | Yes (modules) |
| **Offline First** | Yes (Desktop + PWA) | Yes | No | No | No |
| **Plugin System** | Yes (event-driven) | TDL | Limited | Limited | Yes (Python) |
| **Multi-Tenant SaaS** | Yes | No | Yes | Yes | Yes |
| **Custom Fields** | Yes (dynamic schema) | Limited | Limited | Limited | Yes (Studio) |
| **Indian GST** | Yes | Yes | Yes | Yes | Yes |
| **Insurance Specific** | Yes (template) | No | No | No | Partial |
| **Free Tier** | Yes | No | Trial | Trial | Community |

### 1.5 Key Differentiators

1. **Configuration over Code** — Industry select karo, COA + features auto-configure
2. **Plugin Architecture** — Business-specific features plugins se aate hain
3. **Offline-First** — Desktop app offline chale, sync jab internet aaye
4. **Custom Fields Engine** — Har tenant apne fields add kar sakta hai bina code change
5. **JSON Rule Engine** — Business rules JSON mein define, runtime pe evaluate
6. **Template Marketplace** — Community templates share aur reuse kar sakte hain

### 1.6 Success Metrics

| Metric | Target (6 months) | Target (12 months) |
|--------|-------------------|---------------------|
| Active Tenants | 100 | 1,000 |
| Monthly Transactions | 50,000 | 500,000 |
| Plugin Count | 5 templates | 20 templates |
| API Uptime | 99.5% | 99.9% |
| Page Load Time | < 2s | < 1s |

---

## 2. Architecture & Tech Stack

### 2.1 System Architecture

```
+----------------------------------------------------------+
|                    CLIENT LAYER                           |
|  +------------------+  +------------------+              |
|  | Web App (PWA)    |  | Desktop (Electron)|              |
|  | React + Next.js  |  | Shares web code  |              |
|  | IndexedDB/Dexie  |  | SQLite            |              |
|  +------------------+  +------------------+              |
+----------------------------------------------------------+
                         |
              Offline Sync Queue (Service Worker / Background Process)
                         |
+----------------------------------------------------------+
|                   API GATEWAY                             |
|  JWT Auth + Tenant Context + Rate Limiting + CORS        |
+----------------------------------------------------------+
                         |
+----------------------------------------------------------+
|              APPLICATION LAYER (Node.js + TypeScript)     |
|                                                          |
|  +-----------+ +-----------+ +-----------+ +-----------+ |
|  | Accounting| | Invoicing | | Payments  | | Inventory | |
|  | Engine    | | Billing   | | Gateway   | | Manager   | |
|  +-----------+ +-----------+ +-----------+ +-----------+ |
|                                                          |
|  +-----------+ +-----------+ +-----------+ +-----------+ |
|  | Tax/GST   | | Reporting | | Workflow  | | Custom    | |
|  | Engine    | | Engine    | | Engine    | | Fields    | |
|  +-----------+ +-----------+ +-----------+ +-----------+ |
|                                                          |
|  +-----------------------------------------------+      |
|  |       PLUGIN SYSTEM (Event-driven Bus)         |      |
|  |  Extension Points + Hooks + Lifecycle Mgmt     |      |
|  +-----------------------------------------------+      |
+----------------------------------------------------------+
                         |
+----------------------------------------------------------+
|              DATA LAYER                                   |
|  PostgreSQL (RLS) | Redis (Cache) | S3 (Documents)      |
|  BullMQ (Background Jobs) | MinIO (Local S3)            |
+----------------------------------------------------------+
                         |
+----------------------------------------------------------+
|           CONFIGURATION LAYER                             |
|  COA Templates (JSON) | Tax Rules (JSON) | Features     |
|  Workflows (State Machine) | Custom Fields (Metadata)   |
+----------------------------------------------------------+
```

### 2.2 Tech Stack

| Layer | Technology | Purpose |
|-------|-----------|---------|
| **Frontend** | React 18 + Next.js 14 (App Router) | SSR, fast rendering, SEO |
| **UI Library** | Tailwind CSS + shadcn/ui | Modern, consistent, accessible |
| **State Management** | Zustand + React Query | Client state + server state |
| **Desktop** | Electron 28 | Offline-capable desktop app |
| **Backend** | Node.js 20 + TypeScript 5 | Fast, type-safe, scalable |
| **API Framework** | Fastify 4 | High performance REST API |
| **ORM** | Drizzle ORM | Type-safe, SQL-like, fast |
| **Database** | PostgreSQL 16 | RLS, JSONB, full-text search |
| **Cache** | Redis 7 | Session, rate limiting, cache |
| **Job Queue** | BullMQ | Background jobs, delayed tasks |
| **Local Storage (Web)** | IndexedDB via Dexie.js | Offline-first web storage |
| **Local Storage (Desktop)** | SQLite via better-sqlite3 | Offline-first desktop storage |
| **Object Storage** | MinIO (dev) / S3 (prod) | Documents, backups |
| **Auth** | JWT + refresh tokens | Stateless, scalable |
| **Validation** | Zod | Runtime type validation |
| **Rule Engine** | json-rules-engine | Declarative business rules |
| **Testing** | Vitest + Playwright | Unit + E2E testing |
| **Build** | Turborepo | Monorepo build system |
| **Deployment** | Docker + Docker Compose | Containerized deployment |
| **CI/CD** | GitHub Actions | Automated pipeline |

### 2.3 Monorepo Structure

```
universal-business-platform/
+-- apps/
|   +-- web/                          # Next.js web application
|   |   +-- app/                      # App router (pages)
|   |   |   +-- (auth)/               # Auth pages (login, register)
|   |   |   +-- (dashboard)/          # Dashboard layout
|   |   |   |   +-- page.tsx          # Dashboard home
|   |   |   |   +-- accounting/       # Accounting screens
|   |   |   |   +-- invoicing/        # Invoice screens
|   |   |   |   +-- payments/         # Payment screens
|   |   |   |   +-- inventory/        # Inventory screens
|   |   |   |   +-- reports/          # Report screens
|   |   |   |   +-- settings/         # Settings screens
|   |   |   +-- api/                  # API routes (BFF)
|   |   +-- components/               # Shared UI components
|   |   |   +-- ui/                   # shadcn/ui components
|   |   |   +-- layout/               # Sidebar, Header, etc.
|   |   |   +-- forms/                # Form components
|   |   |   +-- tables/               # Data table components
|   |   |   +-- charts/               # Chart components
|   |   +-- lib/                      # Client utilities
|   |   +-- hooks/                    # Custom React hooks
|   |   +-- stores/                   # Zustand stores
|   |   +-- styles/                   # Global styles
|   |   +-- public/                   # Static assets
|   |   +-- next.config.js
|   |   +-- tailwind.config.ts
|   |   +-- package.json
|   |
|   +-- desktop/                      # Electron wrapper
|   |   +-- electron-main.ts          # Main process
|   |   +-- electron-preload.ts       # Preload script
|   |   +-- electron-builder.yml      # Build config
|   |   +-- package.json
|   |
|   +-- api/                          # Fastify API server
|       +-- src/
|       |   +-- server.ts             # Entry point
|       |   +-- routes/               # API route handlers
|       |   |   +-- auth.routes.ts
|       |   |   +-- accounts.routes.ts
|       |   |   +-- journal.routes.ts
|       |   |   +-- invoices.routes.ts
|       |   |   +-- payments.routes.ts
|       |   |   +-- reports.routes.ts
|       |   |   +-- config.routes.ts
|       |   +-- middleware/            # Auth, tenant, validation
|       |   |   +-- auth.middleware.ts
|       |   |   +-- tenant.middleware.ts
|       |   |   +-- validate.middleware.ts
|       |   +-- services/             # Business logic
|       |   +-- lib/                  # Shared utilities
|       +-- package.json
|
+-- packages/
    +-- db/                           # Database schema & migrations
    |   +-- src/
    |   |   +-- schema.ts             # Drizzle schema (all tables)
    |   |   +-- migrations/           # Versioned migrations
    |   |   +-- seed.ts               # Seed data
    |   |   +-- rls.ts                # Row-Level Security policies
    |   +-- drizzle.config.ts
    |   +-- package.json
    |
    +-- config-engine/                # Configuration system
    |   +-- src/
    |   |   +-- templates/            # Industry COA templates
    |   |   |   +-- food-beverage.json
    |   |   |   +-- insurance.json
    |   |   |   +-- hardware.json
    |   |   |   +-- services.json
    |   |   |   +-- retail.json
    |   |   +-- features/             # Feature flag definitions
    |   |   |   +-- index.ts
    |   |   +-- rules/                # Business rule definitions
    |   |   |   +-- index.ts
    |   |   +-- custom-fields/        # Custom field engine
    |   |   |   +-- index.ts
    |   |   +-- index.ts              # Main export
    |   +-- package.json
    |
    +-- shared/                       # Shared types & utilities
    |   +-- src/
    |   |   +-- types/                # TypeScript type definitions
    |   |   +-- utils/                # Common utilities
    |   |   +-- constants/            # Shared constants
    |   +-- package.json
    |
    +-- sync/                         # Offline sync engine
        +-- src/
        |   +-- local-store/          # IndexedDB/SQLite abstraction
        |   +-- sync-worker/          # Background sync logic
        |   +-- conflict/             # Conflict resolution
        +-- package.json
|
+-- plugins/                          # Business type templates
|   +-- pizza-delivery/               # Pizza business template
|   |   +-- template.json             # Template definition
|   |   +-- coa.json                  # COA template
|   |   +-- features.json             # Feature flags
|   |   +-- custom-fields.json        # Custom fields
|   |   +-- workflows.json            # Custom workflows
|   +-- insurance/                    # Insurance business template
|   |   +-- template.json
|   |   +-- coa.json
|   |   +-- features.json
|   |   +-- custom-fields.json
|   |   +-- workflows.json
|   +-- hardware/                     # Hardware vendor template
|   +-- services/                     # Services/consulting template
|   +-- retail/                       # General retail template
|
+-- docs/                             # Documentation
|   +-- architecture.md
|   +-- api-reference.md
|   +-- configuration-guide.md
|   +-- deployment.md
|
+-- docker/                           # Docker configurations
|   +-- Dockerfile.api
|   +-- Dockerfile.web
|   +-- docker-compose.yml
|   +-- docker-compose.dev.yml
|
+-- package.json                      # Monorepo root
+-- turbo.json                        # Turborepo configuration
+-- tsconfig.base.json                # Base TypeScript config
+-- .github/workflows/                # CI/CD pipelines
|   +-- ci.yml
|   +-- deploy.yml
+-- .env.example                      # Environment variables template
```

---

## 3. Database Schema

### 3.1 ER Diagram (Core Entities)

```
tenants ──────────────┬────────────────────┬──────────────────┬─────────────────
                      |                    |                  |
                 users                  accounts          periods
                      |                    |                  |
                 sessions          journal_entries ───── journal_entry_lines
                                        |
                                   invoices ─────────── invoice_lines
                                        |
                                   payments ─────────── payment_allocations
                                        |
                                   items ────────────── item_prices
                                        |
                               inventory_transactions
                                        |
                                   customers
                                        |
                                   vendors
                                        |
                              custom_field_values
                                        |
                                   audit_log
```

### 3.2 Complete Table Definitions

#### TENANTS (Multi-tenancy root)

```sql
CREATE TABLE tenants (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            TEXT NOT NULL,
    slug            TEXT UNIQUE NOT NULL,
    industry        TEXT,                    -- food_beverage, insurance, hardware, services, retail
    industry_template TEXT,                  -- template name used for COA/features
    features        JSONB DEFAULT '{}',      -- feature flags
    config          JSONB DEFAULT '{}',      -- company configuration
    base_currency   TEXT DEFAULT 'INR',
    fiscal_year_start INTEGER DEFAULT 4,     -- month number (4 = April for India)
    tax_type        TEXT DEFAULT 'GST',      -- GST, VAT, SALES_TAX, NONE
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_tenants_slug ON tenants(slug);
CREATE INDEX idx_tenants_industry ON tenants(industry);
```

#### USERS & SESSIONS

```sql
CREATE TABLE users (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    email           TEXT NOT NULL,
    name            TEXT NOT NULL,
    password_hash   TEXT NOT NULL,
    role            TEXT DEFAULT 'user',     -- owner, admin, accountant, viewer, user
    is_active       BOOLEAN DEFAULT TRUE,
    avatar_url      TEXT,
    last_login_at   TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, email)
);

CREATE TABLE sessions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id         UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    refresh_token   TEXT NOT NULL,
    user_agent      TEXT,
    ip_address      INET,
    expires_at      TIMESTAMPTZ NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_users_tenant ON users(tenant_id);
CREATE INDEX idx_users_email ON users(tenant_id, email);
CREATE INDEX idx_sessions_user ON sessions(user_id);
CREATE INDEX idx_sessions_token ON sessions(refresh_token);
```

#### CHART OF ACCOUNTS

```sql
CREATE TABLE accounts (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    code            TEXT NOT NULL,
    name            TEXT NOT NULL,
    type            TEXT NOT NULL,           -- asset, liability, equity, revenue, expense
    class           TEXT,                    -- current_asset, fixed_asset, current_liability, etc.
    parent_id       UUID REFERENCES accounts(id),
    description     TEXT,
    is_group         BOOLEAN DEFAULT FALSE,  -- group account (has children)
    is_control       BOOLEAN DEFAULT FALSE,  -- control account (AR, AP, Inventory)
    is_active        BOOLEAN DEFAULT TRUE,
    currency         TEXT,
    tax_rate         DECIMAL(5,2),
    opening_balance  DECIMAL(18,2) DEFAULT 0,
    current_balance  DECIMAL(18,2) DEFAULT 0,
    created_at       TIMESTAMPTZ DEFAULT NOW(),
    updated_at       TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, code)
);

CREATE INDEX idx_accounts_tenant ON accounts(tenant_id);
CREATE INDEX idx_accounts_type ON accounts(tenant_id, type);
CREATE INDEX idx_accounts_parent ON accounts(tenant_id, parent_id);
CREATE INDEX idx_accounts_code ON accounts(tenant_id, code);
```

#### JOURNAL ENTRIES & LINES

```sql
CREATE TABLE journal_entries (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    entry_number    TEXT NOT NULL,
    entry_date      DATE NOT NULL,
    period_id       UUID,
    description     TEXT,
    total_debit     DECIMAL(18,2) NOT NULL DEFAULT 0,
    total_credit    DECIMAL(18,2) NOT NULL DEFAULT 0,
    status          TEXT DEFAULT 'draft',    -- draft, posted, voided
    source_type     TEXT,                    -- invoice, payment, manual, adjustment
    source_id       UUID,
    is_reversing    BOOLEAN DEFAULT FALSE,
    reversed_by     UUID,
    created_by      UUID REFERENCES users(id),
    posted_by       UUID REFERENCES users(id),
    posted_at       TIMESTAMPTZ,
    voided_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, entry_number)
);

CREATE TABLE journal_entry_lines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    je_id           UUID NOT NULL REFERENCES journal_entries(id) ON DELETE CASCADE,
    account_id      UUID NOT NULL REFERENCES accounts(id),
    debit           DECIMAL(18,2) DEFAULT 0,
    credit          DECIMAL(18,2) DEFAULT 0,
    narration       TEXT,
    dimension_1     TEXT,                    -- department
    dimension_2     TEXT,                    -- location
    dimension_3     TEXT,                    -- project
    line_number     INTEGER,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_je_tenant ON journal_entries(tenant_id);
CREATE INDEX idx_je_period ON journal_entries(tenant_id, period_id);
CREATE INDEX idx_je_status ON journal_entries(tenant_id, status);
CREATE INDEX idx_je_date ON journal_entries(tenant_id, entry_date);
CREATE INDEX idx_je_source ON journal_entries(tenant_id, source_type, source_id);
CREATE INDEX idx_jel_je ON journal_entry_lines(je_id);
CREATE INDEX idx_jel_account ON journal_entry_lines(account_id);
```

#### PERIODS (Fiscal Periods)

```sql
CREATE TABLE periods (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,           -- "Apr 2026", "Q1 FY2027"
    start_date      DATE NOT NULL,
    end_date        DATE NOT NULL,
    status          TEXT DEFAULT 'open',     -- open, closing, closed
    closed_by       UUID REFERENCES users(id),
    closed_at       TIMESTAMPTZ,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, start_date, end_date)
);

CREATE INDEX idx_periods_tenant ON periods(tenant_id);
```

#### CUSTOMERS

```sql
CREATE TABLE customers (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    email           TEXT,
    phone           TEXT,
    address         JSONB,                   -- {street, city, state, pincode, country}
    tax_id          TEXT,                    -- GSTIN, PAN, etc.
    payment_terms   TEXT DEFAULT 'Net 30',
    credit_limit    DECIMAL(18,2),
    outstanding_balance DECIMAL(18,2) DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE,
    custom_fields   JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_customers_tenant ON customers(tenant_id);
CREATE INDEX idx_customers_name ON customers(tenant_id, name);
```

#### VENDORS

```sql
CREATE TABLE vendors (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    email           TEXT,
    phone           TEXT,
    address         JSONB,
    tax_id          TEXT,
    payment_terms   TEXT DEFAULT 'Net 30',
    outstanding_balance DECIMAL(18,2) DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE,
    custom_fields   JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_vendors_tenant ON vendors(tenant_id);
```

#### INVOICES & LINES

```sql
CREATE TABLE invoices (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    invoice_number  TEXT NOT NULL,
    invoice_date    DATE NOT NULL,
    due_date        DATE,
    customer_id     UUID REFERENCES customers(id),
    customer_name   TEXT,                    -- denormalized for quick display
    billing_address JSONB,
    subtotal        DECIMAL(18,2) DEFAULT 0,
    discount_amount DECIMAL(18,2) DEFAULT 0,
    tax_amount      DECIMAL(18,2) DEFAULT 0,
    total           DECIMAL(18,2) DEFAULT 0,
    amount_paid     DECIMAL(18,2) DEFAULT 0,
    balance_due     DECIMAL(18,2) DEFAULT 0,
    status          TEXT DEFAULT 'draft',    -- draft, sent, viewed, partial, paid, overdue, void
    notes           TEXT,
    terms           TEXT,
    je_id           UUID REFERENCES journal_entries(id),
    custom_fields   JSONB DEFAULT '{}',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, invoice_number)
);

CREATE TABLE invoice_lines (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    invoice_id      UUID NOT NULL REFERENCES invoices(id) ON DELETE CASCADE,
    item_id         UUID,
    description     TEXT NOT NULL,
    quantity        DECIMAL(10,3) DEFAULT 1,
    unit_price      DECIMAL(18,2) DEFAULT 0,
    discount_pct    DECIMAL(5,2) DEFAULT 0,
    tax_rate        DECIMAL(5,2) DEFAULT 0,
    tax_amount      DECIMAL(18,2) DEFAULT 0,
    amount          DECIMAL(18,2) DEFAULT 0,
    account_id      UUID REFERENCES accounts(id),
    line_number     INTEGER,
    custom_fields   JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_invoices_tenant ON invoices(tenant_id);
CREATE INDEX idx_invoices_status ON invoices(tenant_id, status);
CREATE INDEX idx_invoices_date ON invoices(tenant_id, invoice_date);
CREATE INDEX idx_invoices_customer ON invoices(tenant_id, customer_id);
CREATE INDEX idx_inv_lines_invoice ON invoice_lines(invoice_id);
```

#### PAYMENTS & ALLOCATIONS

```sql
CREATE TABLE payments (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    payment_number  TEXT NOT NULL,
    payment_date    DATE NOT NULL,
    amount          DECIMAL(18,2) NOT NULL,
    payment_method  TEXT DEFAULT 'cash',    -- cash, card, upi, bank_transfer, cheque, online
    reference       TEXT,                    -- transaction reference
    bank_account_id UUID REFERENCES accounts(id),
    customer_id     UUID REFERENCES customers(id),
    vendor_id       UUID REFERENCES vendors(id),
    payee_name      TEXT,
    status          TEXT DEFAULT 'completed', -- pending, completed, failed, refunded
    notes           TEXT,
    je_id           UUID REFERENCES journal_entries(id),
    custom_fields   JSONB DEFAULT '{}',
    created_by      UUID REFERENCES users(id),
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, payment_number)
);

CREATE TABLE payment_allocations (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    payment_id      UUID NOT NULL REFERENCES payments(id) ON DELETE CASCADE,
    invoice_id      UUID NOT NULL REFERENCES invoices(id),
    amount          DECIMAL(18,2) NOT NULL,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_payments_tenant ON payments(tenant_id);
CREATE INDEX idx_payments_date ON payments(tenant_id, payment_date);
CREATE INDEX idx_payments_status ON payments(tenant_id, status);
CREATE INDEX idx_pay_alloc_payment ON payment_allocations(payment_id);
CREATE INDEX idx_pay_alloc_invoice ON payment_allocations(invoice_id);
```

#### ITEMS (Products & Services)

```sql
CREATE TABLE items (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    name            TEXT NOT NULL,
    sku             TEXT,
    description     TEXT,
    type            TEXT DEFAULT 'service',  -- product, service, bundle
    unit            TEXT DEFAULT 'piece',    -- piece, kg, hour, etc.
    sales_price     DECIMAL(18,2),
    purchase_price  DECIMAL(18,2),
    tax_rate        DECIMAL(5,2) DEFAULT 0,
    income_account_id UUID REFERENCES accounts(id),
    expense_account_id UUID REFERENCES accounts(id),
    inventory_account_id UUID REFERENCES accounts(id),
    is_tracked      BOOLEAN DEFAULT FALSE,
    current_stock   DECIMAL(10,3) DEFAULT 0,
    reorder_point   DECIMAL(10,3),
    is_active       BOOLEAN DEFAULT TRUE,
    custom_fields   JSONB DEFAULT '{}',
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    updated_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, sku)
);

CREATE INDEX idx_items_tenant ON items(tenant_id);
CREATE INDEX idx_items_type ON items(tenant_id, type);
```

#### INVENTORY TRANSACTIONS

```sql
CREATE TABLE inventory_transactions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    item_id         UUID NOT NULL REFERENCES items(id),
    transaction_type TEXT NOT NULL,          -- purchase, sale, adjustment, transfer
    quantity         DECIMAL(10,3) NOT NULL,
    unit_cost        DECIMAL(18,2),
    total_cost       DECIMAL(18,2),
    reference_type   TEXT,                   -- invoice, bill, adjustment
    reference_id     UUID,
    location         TEXT,
    created_at       TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_inv_txn_item ON inventory_transactions(item_id);
CREATE INDEX idx_inv_txn_tenant ON inventory_transactions(tenant_id);
```

#### CUSTOM FIELDS (Dynamic Schema)

```sql
CREATE TABLE custom_field_definitions (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    entity_type     TEXT NOT NULL,           -- invoice, customer, item, payment, etc.
    field_name      TEXT NOT NULL,
    field_type      TEXT NOT NULL,           -- text, number, date, dropdown, checkbox, url
    field_options   JSONB,                   -- for dropdown: ["option1", "option2"]
    is_required     BOOLEAN DEFAULT FALSE,
    default_value   TEXT,
    display_order   INTEGER DEFAULT 0,
    is_active       BOOLEAN DEFAULT TRUE,
    created_at      TIMESTAMPTZ DEFAULT NOW(),
    UNIQUE(tenant_id, entity_type, field_name)
);

CREATE TABLE custom_field_values (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    field_id        UUID NOT NULL REFERENCES custom_field_definitions(id),
    entity_type     TEXT NOT NULL,
    entity_id       UUID NOT NULL,
    field_value     TEXT,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_cf_def_entity ON custom_field_definitions(tenant_id, entity_type);
CREATE INDEX idx_cf_val_entity ON custom_field_values(tenant_id, entity_type, entity_id);
```

#### AUDIT LOG

```sql
CREATE TABLE audit_log (
    id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
    user_id         UUID REFERENCES users(id),
    user_name       TEXT,
    action          TEXT NOT NULL,           -- create, update, delete, void, post
    entity_type     TEXT NOT NULL,
    entity_id       UUID,
    entity_number   TEXT,
    old_value       JSONB,
    new_value       JSONB,
    ip_address      INET,
    created_at      TIMESTAMPTZ DEFAULT NOW()
);

CREATE INDEX idx_audit_tenant ON audit_log(tenant_id);
CREATE INDEX idx_audit_entity ON audit_log(tenant_id, entity_type, entity_id);
CREATE INDEX idx_audit_date ON audit_log(tenant_id, created_at);
```

### 3.3 Row-Level Security (RLS) Policies

```sql
-- Enable RLS on all tables
ALTER TABLE accounts ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_entries ENABLE ROW LEVEL SECURITY;
ALTER TABLE journal_entry_lines ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoices ENABLE ROW LEVEL SECURITY;
ALTER TABLE invoice_lines ENABLE ROW LEVEL SECURITY;
ALTER TABLE payments ENABLE ROW LEVEL SECURITY;
ALTER TABLE customers ENABLE ROW LEVEL SECURITY;
ALTER TABLE vendors ENABLE ROW LEVEL SECURITY;
ALTER TABLE items ENABLE ROW LEVEL SECURITY;
ALTER TABLE audit_log ENABLE ROW LEVEL SECURITY;
-- (repeat for all tenant-scoped tables)

-- Universal tenant isolation policy
CREATE POLICY tenant_isolation ON accounts
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON journal_entries
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON journal_entry_lines
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON invoices
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON invoice_lines
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON payments
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON customers
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON vendors
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON items
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

CREATE POLICY tenant_isolation ON audit_log
    USING (tenant_id = current_setting('app.current_tenant')::UUID);

-- Application sets tenant context per request:
-- SET app.current_tenant = '<tenant-uuid>';
```
