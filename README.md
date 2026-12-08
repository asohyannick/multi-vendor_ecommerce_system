# 🛒 Multi-Vendor E-Commerce Platform

> A modern, secure, AI-assisted **multi-vendor marketplace** built with **Java 25**, **Spring Boot 4.2.x** and **Angular 22**.
> Vendors sell, customers shop, admins govern: all in one platform. 🚀

👨‍💻 **Created and authored by [Asoh Yannick](#-author)**, Full Stack Java Developer (Spring Boot, Angular & Flutter).

![Java](https://img.shields.io/badge/Java-25-orange?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.x-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16+-336791?logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-Cache-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Ready-2496ED?logo=docker&logoColor=white)
![Angular](https://img.shields.io/badge/Angular-22-DD0031?logo=angular&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Payments-635BFF?logo=stripe&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue)

---

## 📑 Table of Contents

1. [📖 Overview](#-overview)
2. [🎯 Business Requirements](#-business-requirements)
3. [🧰 Tech Stack](#-tech-stack)
4. [🏗️ Architecture](#️-architecture)
5. [📂 Project Structure](#-project-structure)
6. [⚙️ Getting Started](#️-getting-started)
7. [🔧 Configuration](#-configuration)
8. [🗄️ Database Migrations (Flyway)](#️-database-migrations-flyway)
9. [🔐 Security](#-security)
10. [💳 Payments (Stripe)](#-payments-stripe)
11. [🤖 AI Features (Spring AI)](#-ai-features-spring-ai)
12. [📚 API Documentation](#-api-documentation)
13. [🧪 Testing](#-testing)
14. [🐳 Docker](#-docker)
15. [🤝 Developer Onboarding & Contribution Guide](#-developer-onboarding--contribution-guide)
16. [🩹 Troubleshooting](#-troubleshooting)
17. [🗺️ Roadmap](#️-roadmap)
18. [👨‍💻 Author](#-author)
19. [📄 License](#-license)

---

## 📖 Overview

This platform lets **multiple independent vendors** open stores, list products and fulfil orders, while **customers** browse, buy and review across all stores in a single checkout experience. A **platform admin** controls vendor approval, commissions, disputes and global settings.

| Actor | 🎭 What they do |
|---|---|
| 🛍️ **Customer** | Browse, search, add to cart, pay, track orders, review products |
| 🏪 **Vendor** | Manage store, products, inventory, orders, payouts and analytics |
| 🛡️ **Admin** | Approve vendors, manage catalogue & users, handle disputes, view platform analytics |
| 🧑‍💼 **Support** *(optional)* | Handle tickets, refunds and moderation |

---

## 🎯 Business Requirements

> 📝 This section is the **source of truth** for the product scope. Each module maps to a package/feature in the backend and a feature area in the Angular app. Mark items with ✅ when done. More modules will be added later.

### 🔐 1. Authentication & Authorization
- [ ] Email/password registration with email verification (via Resend) 📧
- [ ] Login with **JWT** access + refresh tokens 🔑
- [ ] **Google sign-in** through Firebase Authentication 🔵
- [ ] Forgot / reset password flow
- [ ] **Role-based access control (RBAC)**: `CUSTOMER`, `VENDOR`, `ADMIN`, `SUPPORT`
- [ ] Method-level security (`@PreAuthorize`) and resource ownership checks (a vendor only edits **their own** products)
- [ ] Token revocation / logout, account lock after repeated failed logins
- [ ] Optional 2FA (future)

### 👤 2. User & Profile Management
- [ ] Profile (name, phone, avatar stored in MinIO)
- [ ] Multiple shipping / billing addresses
- [ ] Account deactivation and GDPR-style data export/deletion
- [ ] Admin: list, search, block/unblock users

### 🏪 3. Vendor (Seller) Management
- [ ] Vendor onboarding & KYC document upload (MinIO) 📄
- [ ] Admin approval / rejection workflow with email notification
- [ ] Store profile: name, logo, banner, description, policies
- [ ] Vendor dashboard: sales, orders, top products, revenue
- [ ] Commission rules per vendor/category and **payout tracking** 💰
- [ ] Vendor suspension and reinstatement

### 📦 4. Product Catalogue
- [ ] CRUD for products (title, description, price, SKU, brand, status)
- [ ] Categories and sub-categories (tree), tags and attributes
- [ ] Product **variants** (size, colour…) with their own price/stock
- [ ] Multiple images per product (MinIO) 🖼️
- [ ] Draft → Pending review → Published → Archived lifecycle
- [ ] Search, filtering, sorting and pagination 🔎
- [ ] **Cached** product listing & detail (Redis) ⚡
- [ ] Bulk import/export (CSV) for vendors

### 🏬 5. Inventory Management
- [ ] Stock per product/variant
- [ ] Stock reservation during checkout, release on failure/expiry
- [ ] Low-stock alerts to vendors 🔔
- [ ] Inventory movement history (audit trail)

### 🛒 6. Cart & Wishlist
- [ ] Persistent cart (guest + logged-in, merged on login)
- [ ] Multi-vendor cart grouped by vendor
- [ ] Price & stock re-validation at checkout
- [ ] Wishlist / favourites ❤️

### 🏷️ 7. Pricing, Coupons & Promotions
- [ ] Discount codes (percentage / fixed / free shipping)
- [ ] Vendor-level and platform-level promotions
- [ ] Usage limits, validity windows, minimum order value
- [ ] Taxes (configurable by region)

### 🧾 8. Orders
- [ ] Checkout creating a **parent order** split into **vendor sub-orders** 🧩
- [ ] Order lifecycle: `PENDING → PAID → PROCESSING → SHIPPED → DELIVERED → COMPLETED` (plus `CANCELLED`, `REFUNDED`)
- [ ] Order history and details for customers
- [ ] Vendor order handling (accept, pack, ship, add tracking number) 🚚
- [ ] Cancellation and return/refund requests
- [ ] Email notifications at every status change

### 💳 9. Payments
- [ ] Secure card payments with **Stripe** (PaymentIntents) 🔒
- [ ] Stripe **webhooks** for payment confirmation (idempotent processing)
- [ ] Refunds (full / partial)
- [ ] Marketplace split payments / vendor payouts (Stripe Connect)
- [ ] Payment & transaction history, invoices / receipts (PDF stored in MinIO)
- [ ] Never store raw card data (PCI-DSS friendly)

### 🚚 10. Shipping & Delivery
- [ ] Shipping methods and rates (per vendor, per region)
- [ ] Tracking number & carrier on shipment
- [ ] Delivery status updates

### ⭐ 11. Reviews & Ratings
- [ ] Verified-purchase reviews with 1–5 star rating and text
- [ ] Review images (MinIO)
- [ ] Vendor replies to reviews
- [ ] Moderation (report / hide / delete) by admin
- [ ] Aggregated product & vendor ratings (cached)

### 🔔 12. Notifications
- [ ] Transactional emails via **Resend** (welcome, verify, order confirmation, shipping, refund, vendor approval)
- [ ] In-app notifications
- [ ] User notification preferences

### 🤖 13. AI-Powered Features (Spring AI)
- [ ] Smart product description generator for vendors ✍️
- [ ] Semantic search / recommendations
- [ ] Review summarisation
- [ ] Customer support chatbot assistant 💬

### 🛠️ 14. Administration & Management
- [ ] Admin dashboard (GMV, orders, users, vendors, revenue)
- [ ] Manage categories, brands, coupons, banners
- [ ] Dispute & refund management
- [ ] Platform settings (commission %, currency, maintenance mode)
- [ ] **Audit logs** of sensitive actions 📜

### 📊 15. Reporting & Analytics
- [ ] Sales reports by vendor / category / date range
- [ ] Export to CSV / PDF
- [ ] Top-selling products, conversion funnels

### 🧱 16. Non-Functional Requirements
- [ ] **Security**: OWASP Top 10, input validation, rate limiting, CORS, secrets from environment
- [ ] **Performance**: Redis caching, pagination, indexed queries
- [ ] **Reliability**: idempotent payments/webhooks, transactional integrity
- [ ] **Observability**: structured logging, Actuator health & metrics
- [ ] **Quality**: ≥ 80 % unit-test coverage on services
- [ ] **Scalability**: stateless API, horizontally scalable via Docker

### ➕ 17. Future Modules *(to be added)*
- [ ] _Reserved for upcoming business requirements_

---

## 🧰 Tech Stack

| Layer | 🔧 Technology | 🎯 Purpose |
|---|---|---|
| ☕ Language | **Java 25** | Core language |
| 🌱 Framework | **Spring Boot 4.2.x** | Application framework |
| 🛡️ Security | **Spring Security + JWT** | AuthN / AuthZ |
| 🔵 Social login | **Firebase** | Google authentication |
| 🐘 Database | **PostgreSQL** | Primary datastore |
| 🛫 Migrations | **Flyway** | Versioned schema changes |
| ⚡ Cache | **Redis** | Caching & rate-limit counters |
| 🗂️ Storage | **MinIO** (S3-compatible) | Images, documents, invoices |
| 💳 Payments | **Stripe API** | Payments, refunds, payouts |
| 📧 Email | **Resend API** | Transactional email |
| 🤖 AI | **Spring AI** | LLM-powered features |
| 📘 API docs | **OpenAPI / Swagger UI** (springdoc) | Interactive documentation |
| ✂️ Boilerplate | **Lombok** | Reduce getters/setters/builders |
| 🧪 Testing | **JUnit 6 + Mockito** | Unit & slice tests |
| 🐳 DevOps | **Docker / Docker Compose** | Local & deployment environments |
| 🅰️ Frontend | **Angular 22** | Customer, vendor & admin UIs |
| 🔨 Build | **Maven** (wrapper included) | Build & dependencies |

---

## 🏗️ Architecture

```
                    ┌─────────────────────────┐
                    │      Angular 22 SPA     │
                    │  (Customer/Vendor/Admin)│
                    └────────────┬────────────┘
                                 │ HTTPS + JWT
                    ┌────────────▼────────────┐
                    │  Spring Boot 4.2 API    │
                    │ Controller → Service →  │
                    │ Repository  (+ DTO/Mapper)
                    └───┬─────┬─────┬─────┬───┘
        ┌───────────────┘     │     │     └───────────────┐
 ┌──────▼─────┐  ┌────────────▼┐ ┌──▼─────────┐   ┌───────▼────────┐
 │ PostgreSQL │  │    Redis    │ │   MinIO    │   │ External APIs  │
 │  + Flyway  │  │   (cache)   │ │  (files)   │   │ Stripe·Resend· │
 └────────────┘  └─────────────┘ └────────────┘   │ Firebase·AI LLM│
                                                  └────────────────┘
```

**Layered design:** `controller` (HTTP) → `service` (business rules, transactions) → `repository` (Spring Data JPA) → `entity` (database). Data crosses the API boundary only as `dto` objects, converted by `mapper` classes.

---

## 📂 Project Structure

```
ecommerce/
├── 📁 .mvn/                          # Maven wrapper config
├── 📁 src/
│   ├── 📁 main/
│   │   ├── 📁 java/com/asohComplex/ecommerce/
│   │   │   ├── 📁 config/            # Security, CORS, Redis, MinIO, Stripe, OpenAPI, AI beans
│   │   │   ├── 📁 constant/          # Enums & constants (roles, order status, etc.)
│   │   │   ├── 📁 controller/        # REST controllers (thin, no business logic)
│   │   │   ├── 📁 dto/               # Request / response objects
│   │   │   ├── 📁 entity/            # JPA entities
│   │   │   ├── 📁 exception/         # Custom exceptions + global exception handler
│   │   │   ├── 📁 mapper/            # Entity ⇄ DTO mappers
│   │   │   ├── 📁 repository/        # Spring Data JPA repositories
│   │   │   ├── 📁 service/           # Business logic (interfaces + implementations)
│   │   │   ├── 📁 utils/             # Helpers (JWT, slug, file, date utilities…)
│   │   │   └── 📄 EcommerceApplication.java
│   │   └── 📁 resources/
│   │       ├── 📁 db/migration/      # Flyway SQL scripts (V1__init.sql, ...)
│   │       ├── 📁 static/
│   │       ├── 📁 templates/         # Email templates (Thymeleaf)
│   │       ├── 📄 application.yaml           # Shared config
│   │       ├── 📄 application-local.yaml     # Developer machine
│   │       ├── 📄 application-dev.yaml       # Shared dev server
│   │       ├── 📄 application-test.yaml      # Automated tests
│   │       └── 📄 application-prod.yaml      # Production
│   └── 📁 test/                      # JUnit 6 + Mockito tests (mirrors main packages)
├── 📄 pom.xml
├── 📄 mvnw / mvnw.cmd
└── 📄 README.md
```

> 🅰️ The Angular app lives in its **own folder/repository** (for example `ecommerce-ui/`) and talks to this API over REST.

---

## ⚙️ Getting Started

### ✅ Prerequisites

| Tool | Version | Check |
|---|---|---|
| ☕ JDK | **25** | `java -version` |
| 🔨 Maven | 3.9+ (or use `./mvnw`) | `mvn -v` |
| 🐳 Docker & Compose | latest | `docker -v` |
| 🌿 Node.js (frontend) | version required by Angular 22 | `node -v` |
| 🔧 Git | latest | `git --version` |
| 💡 IDE | IntelliJ IDEA (Lombok plugin + annotation processing **enabled**) | |

### 🚀 Quick Start

```bash
# 1️⃣ Clone
git clone <your-repository-url>
cd ecommerce

# 2️⃣ Start infrastructure (PostgreSQL, Redis, MinIO)
docker compose up -d postgres redis minio

# 3️⃣ Create your local env file
cp .env.example .env        # then fill in the values (see Configuration)

# 4️⃣ Run the API with the "local" profile
./mvnw spring-boot:run -Dspring-boot.run.profiles=local
```

Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run "-Dspring-boot.run.profiles=local"
```

The API starts on **http://localhost:8080** 🎉

| 🔗 Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger-ui.html |
| OpenAPI JSON | http://localhost:8080/v3/api-docs |
| MinIO Console | http://localhost:9001 |

### 🅰️ Run the Frontend

```bash
cd ecommerce-ui
npm install
ng serve          # http://localhost:4200
```

### ▶️ Running from IntelliJ
1. Open **Run → Edit Configurations → EcommerceApplication**
2. Set **Active profiles** to `local`
3. Load environment variables from your `.env` (EnvFile plugin) or paste them into **Environment variables**

---

## 🔧 Configuration

Configuration is driven by **Spring profiles** and **environment variables**. 🔒 **Never commit secrets.**

### 🌍 Profiles

| Profile | Use |
|---|---|
| `local` | Your laptop with Docker services |
| `dev` | Shared development server |
| `test` | Automated tests |
| `prod` | Production |

> ⚠️ If the app stops with *"Failed to determine a suitable driver class"*, no datasource was configured. Activate a profile (for example `local`) or set the `DB_*` variables below.

### 🔑 Environment Variables

```dotenv
# 🐘 Database
DB_HOST=localhost
DB_PORT=5432
DB_NAME=ecommerce
DB_USER=postgres
DB_PASSWORD=change_me

# ⚡ Redis
REDIS_HOST=localhost
REDIS_PORT=6379
REDIS_PASSWORD=

# 🗂️ MinIO
MINIO_ENDPOINT=http://localhost:9000
MINIO_ACCESS_KEY=minioadmin
MINIO_SECRET_KEY=change_me
MINIO_BUCKET=ecommerce-files

# 🔐 JWT
JWT_SECRET=use_a_long_random_base64_secret
JWT_ACCESS_EXPIRATION_MS=900000
JWT_REFRESH_EXPIRATION_MS=604800000

# 💳 Stripe
STRIPE_SECRET_KEY=sk_test_xxx
STRIPE_WEBHOOK_SECRET=whsec_xxx

# 📧 Resend
RESEND_API_KEY=re_xxx
MAIL_FROM=no-reply@yourdomain.com

# 🔵 Firebase (service account JSON path)
FIREBASE_CREDENTIALS_PATH=./secrets/firebase-service-account.json

# 🤖 Spring AI (example: OpenAI-compatible provider)
SPRING_AI_API_KEY=xxx
```

> 💡 Add `.env` and `secrets/` to `.gitignore`. Commit only `.env.example` with fake values.

---

## 🗄️ Database Migrations (Flyway)

- Scripts live in `src/main/resources/db/migration`
- Naming: `V<version>__<description>.sql` → e.g. `V1__create_users_table.sql`
- ✅ **Never edit** a migration that has been merged; create a new version instead
- ✅ Hibernate DDL should be `validate` (or `none`), never `update`, outside throw-away experiments
- ✅ One logical change per migration; include indexes and constraints

```sql
-- V1__create_users_table.sql
CREATE TABLE users (
    id            BIGSERIAL PRIMARY KEY,
    email         VARCHAR(255) NOT NULL UNIQUE,
    password_hash VARCHAR(255),
    role          VARCHAR(30)  NOT NULL,
    enabled       BOOLEAN      NOT NULL DEFAULT TRUE,
    created_at    TIMESTAMP    NOT NULL DEFAULT NOW()
);
```

---

## 🔐 Security

- 🔑 **JWT**: short-lived access token + long-lived refresh token; stateless sessions
- 🔵 **Firebase**: the Angular app obtains a Google ID token; the API verifies it with the Firebase Admin SDK and issues its own JWT
- 🛡️ **RBAC**: roles `CUSTOMER`, `VENDOR`, `ADMIN`, `SUPPORT`, enforced with `@PreAuthorize`
- 🔒 Passwords hashed with **BCrypt**
- 🌐 CORS restricted to the known frontend origins
- ✅ Bean Validation on every request DTO
- 🚫 Never log tokens, passwords or card data
- 🧯 Rate limiting on login, registration and password-reset endpoints (Redis counters)

---

## 💳 Payments (Stripe)

1. Customer checks out → API creates a **PaymentIntent** and returns the `client_secret`
2. Angular confirms the payment with **Stripe.js** (card data never touches our server)
3. Stripe calls our **webhook** (`/api/v1/payments/webhook`) → order moves to `PAID`
4. Webhooks are **signature-verified** and **idempotent** (store processed event IDs)

Test locally with the Stripe CLI:

```bash
stripe listen --forward-to localhost:8080/api/v1/payments/webhook
```

Use Stripe test cards, for example `4242 4242 4242 4242`. 🧪

---

## 🤖 AI Features (Spring AI)

- Provider and model are configured through `spring.ai.*` properties and environment variables
- Keep prompts in dedicated classes/resources, not scattered in services
- ⚠️ Never send secrets or unnecessary personal data to the model
- Wrap AI calls with timeouts and graceful fallbacks, since AI must never block checkout

---

## 📚 API Documentation

Interactive docs are generated automatically by **springdoc OpenAPI**:

- 🌐 Swagger UI → `http://localhost:8080/swagger-ui.html`
- 📄 OpenAPI spec → `http://localhost:8080/v3/api-docs`

Annotate controllers with `@Tag`, `@Operation` and `@ApiResponse` so every endpoint is documented. Click **Authorize** in Swagger UI and paste your JWT to test protected endpoints. 🔓

---

## 🧪 Testing

```bash
./mvnw test                 # run all unit tests
./mvnw verify               # tests + packaging checks
./mvnw test -Dtest=OrderServiceTest   # a single class
```

**Guidelines**
- 🧱 Unit-test the **service layer** with **JUnit 6 + Mockito** (`@ExtendWith(MockitoExtension.class)`, `@Mock`, `@InjectMocks`)
- 🧾 Name tests clearly: `shouldReturnOrder_whenIdExists()`
- 📐 Follow **Arrange → Act → Assert**
- 🚫 No real network calls (Stripe, Resend, Firebase, AI must be mocked)
- 🎯 Target **≥ 80 %** coverage on services
- 🌐 Use `application-test.yaml` for test configuration

---

## 🐳 Docker

Example `docker-compose.yml` for the local infrastructure:

```yaml
services:
  postgres:
    image: postgres:16
    environment:
      POSTGRES_DB: ecommerce
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: change_me
    ports: ["5432:5432"]
    volumes: [pgdata:/var/lib/postgresql/data]

  redis:
    image: redis:7
    ports: ["6379:6379"]

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    environment:
      MINIO_ROOT_USER: minioadmin
      MINIO_ROOT_PASSWORD: change_me
    ports: ["9000:9000", "9001:9001"]
    volumes: [miniodata:/data]

volumes:
  pgdata:
  miniodata:
```

Build the API image:

```bash
./mvnw clean package -DskipTests
docker build -t ecommerce-api .
```

---

## 🤝 Developer Onboarding & Contribution Guide

Welcome to the team! 🎉 Follow this guide to get productive quickly.

### 🗓️ Your First Day Checklist

- [ ] ☕ Install JDK 25, Docker, Git, IntelliJ IDEA
- [ ] 🔌 Install IntelliJ plugins: **Lombok**, **EnvFile**, **Docker**
- [ ] 🔓 Enable **Annotation Processing** (*Settings → Build → Compiler → Annotation Processors*)
- [ ] 📥 Clone the repository and start Docker services
- [ ] 🔑 Ask a teammate for your `.env` values (Stripe **test** keys, Resend key, Firebase service account…)
- [ ] ▶️ Run the app with the `local` profile and open Swagger UI
- [ ] 🧪 Run `./mvnw test` and make sure everything is green
- [ ] 📖 Read the [Business Requirements](#-business-requirements) and this guide
- [ ] 🐞 Pick a ticket labelled `good first issue`

### 🌿 Branching Strategy

| Branch | Purpose |
|---|---|
| `main` | Production-ready code 🚦 |
| `develop` | Integration branch |
| `feature/<ticket>-short-name` | New features, e.g. `feature/ECOM-12-product-reviews` |
| `bugfix/<ticket>-short-name` | Bug fixes |
| `hotfix/<ticket>-short-name` | Urgent production fixes |

### 💬 Commit Convention ([Conventional Commits](https://www.conventionalcommits.org))

```
feat(order): add vendor sub-order splitting
fix(auth): refresh token not rotated on login
docs(readme): update setup guide
test(payment): cover Stripe webhook idempotency
refactor(product): extract price calculation
chore(deps): bump springdoc version
```

### 🔄 Contribution Workflow

1. 🍴 Create a branch from `develop`
2. 💻 Implement the change, following the standards below
3. 🧪 Add or update **unit tests**
4. 🗄️ Add a **new Flyway migration** if the schema changes
5. 📚 Update Swagger annotations and this README if behaviour changes
6. ✅ Run `./mvnw clean verify` locally
7. 📤 Push and open a **Pull Request** into `develop`
8. 👀 Get at least **1–2 approvals**, resolve comments
9. 🔀 Squash-merge once CI is green

### 🧑‍💻 Coding Standards

- 🧱 **Layering**: controllers stay thin; business logic belongs in `service`; no repositories in controllers
- 📦 **Never expose entities** in API responses; always use DTOs
- ✂️ Use Lombok (`@Getter`, `@Builder`, `@RequiredArgsConstructor`); avoid `@Data` on JPA entities
- 💉 Prefer **constructor injection** (`@RequiredArgsConstructor`), never field `@Autowired`
- 🚨 Throw **custom exceptions** handled by the global `@RestControllerAdvice`
- ✅ Validate input with `@Valid` and Bean Validation annotations
- 🔄 Use `@Transactional` on service methods that modify data
- 🧮 Use `BigDecimal` for money, never `double`
- 🌍 Store timestamps in UTC
- 🏷️ Naming: classes `PascalCase`, methods/variables `camelCase`, constants `UPPER_SNAKE_CASE`, tables `snake_case`
- 📝 Keep methods small and meaningful; comment the *why*, not the *what*
- 🔒 Never hard-code secrets or commit credentials

### 🌐 API Conventions

- Base path: `/api/v1/...`
- Nouns, plural resources: `/api/v1/products`, `/api/v1/orders/{id}`
- Correct HTTP verbs and status codes (`201` on create, `204` on delete, `404`, `409`, `422`)
- Paginate lists: `?page=0&size=20&sort=createdAt,desc`
- Consistent error body:

```json
{
  "timestamp": "2026-12-08T17:00:00Z",
  "status": 404,
  "error": "Not Found",
  "message": "Product with id 42 not found",
  "path": "/api/v1/products/42"
}
```

### ⚡ Caching Rules (Redis)

- Cache **read-heavy** data (catalogue, categories, ratings)
- Always set a **TTL**
- **Evict** the cache when the underlying data changes (`@CacheEvict` / `@CachePut`)
- Never cache user-specific sensitive data without a user-scoped key

### 🗂️ File Upload Rules (MinIO)

- Validate content type and size before upload
- Store files under structured keys: `products/{productId}/{uuid}.jpg`
- Save only the object key/URL in the database
- Serve private documents (KYC, invoices) through **pre-signed URLs** with short expiry

### ✅ Pull Request Checklist

- [ ] The code compiles and `./mvnw clean verify` passes
- [ ] Unit tests added or updated
- [ ] No secrets, debug prints or commented-out code
- [ ] Flyway migration added (if the schema changed)
- [ ] Swagger documentation updated
- [ ] README or docs updated (if needed)
- [ ] PR description explains **what** and **why**, with linked ticket

### 🏁 Definition of Done

A task is done when it is **implemented**, **tested**, **documented**, **reviewed**, **merged**, and the acceptance criteria in its ticket are met. ✅

### 🆘 Getting Help

- 💬 Ask in the team chat channel before being blocked for more than 30 minutes
- 🐞 Report bugs with: steps to reproduce, expected vs actual result, logs
- 🔐 Report security issues **privately** to the maintainers, not in public issues

---

## 🩹 Troubleshooting

| ❗ Problem | 💡 Fix |
|---|---|
| `Failed to configure a DataSource` / app exits with code 1 | No active profile or missing DB variables. Run with `-Dspring-boot.run.profiles=local` and check `DB_*` values |
| Maven cannot resolve dependencies / HTTP 500 from a corporate Nexus | Build with a Central-only settings file: `mvn -s %USERPROFILE%\.m2\settings-central.xml clean install -U` |
| `[WARNING] ... failed to transfer ... HTTP Status: 401` for Flyway/GitHub/Red Gate feeds | Harmless; Maven falls back to Maven Central |
| Lombok getters/builders not found | Install the Lombok plugin and enable annotation processing |
| Flyway checksum mismatch | A merged migration was edited. Restore it and add a new migration instead |
| Port 5432/6379/9000 already in use | Stop the conflicting service or change the mapped port in `docker-compose.yml` |
| 401 on Swagger requests | Click **Authorize** and paste a valid JWT |

---

## 🗺️ Roadmap

- [ ] 🧱 Foundation: security, users, roles, global error handling
- [ ] 📦 Catalogue, inventory, categories
- [ ] 🛒 Cart, checkout, orders
- [ ] 💳 Stripe payments & webhooks
- [ ] 🏪 Vendor onboarding & dashboards
- [ ] ⭐ Reviews & notifications
- [ ] 🤖 AI features
- [ ] 📊 Analytics & admin reporting
- [ ] 🚢 CI/CD pipeline & production deployment
- [ ] ➕ _More business requirements to be added_

---

## 👨‍💻 Author

**Asoh Yannick**: Full Stack Java Developer (Spring Boot, Angular and Flutter), creator and author of this project. 🌟

| 🔗 | Details |
|---|---|
| 🧑‍💻 Role | Creator, author & lead developer |
| 🛠️ Expertise | Spring Boot · Angular · Flutter |
| 🐙 GitHub | `https://github.com/asohyannick/` |
| 💼 LinkedIn | `https://www.linkedin.com/in/asohyannick/` |
| 📧 Contact | `<keepcoding200@gmail.com>` |

> 🙌 Contributions are welcome. Follow the [contribution guide](#-developer-onboarding--contribution-guide) to join the project.

---

## 📄 License

Distributed under the **MIT License**. See `LICENSE` for details.

---

<p align="center">Built with ❤️ by <strong>Asoh Yannick</strong> using Spring Boot & Angular · Happy coding! 🚀</p>