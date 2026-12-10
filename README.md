# Entri

Entri is a full-stack event ticketing platform. Organizers publish events and sell tickets, attendees pay with M-Pesa, door staff check people in by scanning QR codes, and organizers withdraw their earnings from an in-app wallet.

## Features

| Feature | How it works |
| ------- | ------------ |
| **Event management** | Organizers create events with ticket tiers, categories and images (stored in Firebase Storage). Events move through draft, published and cancelled states. Currency is locked once tickets are sold, and a cancelled event can't be republished. |
| **Search and discovery** | A public catalogue with filtering built on JPA Specifications. |
| **Ticket reservations** | Checking out reserves stock under a pessimistic row lock, so two buyers can't oversell the last ticket. A reservation lasts a few minutes. A scheduled job releases expired ones, and ShedLock makes sure only one instance runs it. |
| **Payments** | M-Pesa checkout through IntaSend. The app never trusts a webhook payload on its own: each webhook needs a challenge secret (compared in constant time), and the payment is re-checked against IntaSend's status API before a reservation is confirmed. A payment that arrives after its reservation expired is still honoured if stock is left. Otherwise the reservation is flagged for a refund. |
| **Async processing** | Webhooks, ticket issuing, wallet credits and notifications go through RabbitMQ queues. Failed messages go to dead-letter queues and IntaSend retries, so a payment is never silently dropped. |
| **Wallet and payouts** | Each sale is split between the organizer's wallet and the platform wallet in a ledger of credit and debit transactions. Organizers withdraw to M-Pesa through IntaSend payouts. |
| **Check-in** | The organizer generates a short check-in code for an event. Door staff enter it in the web app and scan attendees' ticket QR codes with the camera (jsQR). Each ticket can be used only once. |
| **Notifications** | Ticket confirmations, password resets and similar emails are sent through Novu, driven by queue events. |
| **Auth and security** | Short-lived JWT access tokens plus opaque refresh tokens that rotate on every use. Refresh tokens are stored hashed, and reusing an old one revokes all of the user's sessions. Access is role-based (organizer, admin), with ownership checks on events, media and check-in codes. |
| **Analytics** | Organizer and admin dashboards show sales, revenue and attendance. |
| **Observability** | Spring Actuator with Prometheus metrics. OpenAPI/Swagger docs can be turned on with a flag. |

## Tech stack

| Layer | Tech |
| ----- | ---- |
| Frontend | Angular 21 (standalone components, signals), Angular Material, Tailwind CSS 4, RxJS |
| Backend | Java 21, Spring Boot 4 (Web MVC, Security, Data JPA, Validation, AMQP), OpenFeign, MapStruct, Lombok |
| Database | MySQL 8.4, with Liquibase migrations |
| Messaging | RabbitMQ (direct exchanges, dead-letter queues) |
| Scheduling | Spring Scheduling + ShedLock |
| Integrations | IntaSend (M-Pesa payments and payouts), Novu (notifications), Firebase Storage (media) |
| Infra | Docker Compose, Nginx (web container), Vercel (frontend), Renovate (dependency updates) |
| Testing | JUnit 5 + Mockito (API), Vitest (web) |

## Architecture

```
 Angular SPA ──HTTP/JWT──▶ Spring Boot API ──▶ MySQL
                              │   ▲
                   publish    ▼   │ consume
                           RabbitMQ  (payments, tickets, wallet, notifications, DLQs)
                              │
          IntaSend (M-Pesa) ◀─┴─▶ Novu · Firebase Storage
```

The API is a modular monolith. Each domain has its own package with controller, service, repository, entity, DTO and mapper layers, and domains talk to each other through RabbitMQ events wherever the work can happen asynchronously.

## Project structure

```
api/                     Spring Boot API
  src/main/java/com/entri/
    auth/                login, registration, refresh-token rotation, password reset
    users/               user accounts and roles
    events/              events, ticket tiers, search specs, reservation-expiry job
    tickets/             reservations, issued tickets, check-in codes
    checkout/            checkout flow and payment-result consumer
    payment/ intasend/   payment gateway abstraction and IntaSend client (Feign)
    wallet/              organizer/platform wallets, ledger, payouts
    notification/        Novu integration and notification consumer
    media/               Firebase Storage uploads
    analytics/           dashboard metrics
    rabbitmq/            exchanges, queues, dead-letter routing
    security/ config/    JWT filter, security config, app config
  src/main/resources/db/ Liquibase changelogs
web/                     Angular frontend
  src/app/
    features/            auth, events, tickets, check-in, wallet, users, categories, summary, profile
    layout/              public site and organizer/admin dashboard shells
    shared/              components, models, services
rabbitmq/                RabbitMQ definitions loaded by Docker Compose
docker-compose.yml       local MySQL + RabbitMQ
```

## Running locally

Prerequisites: Java 21, Node.js, Docker.

```bash
# 1. Infrastructure (needs RABBITMQ_USERNAME / RABBITMQ_PASSWORD in a root .env)
docker compose up -d

# 2. API on http://localhost:9096/api
cd api && ./gradlew bootRun --args='--spring.profiles.active=dev'

# 3. Web on http://localhost:4200
cd web && npm install && npm start
```

The API also needs a JWT secret, Novu and IntaSend keys, and a Firebase service account, all supplied as environment variables. See `api/src/main/resources/application.yaml` for the full list. Never commit secrets.

```bash
cd api && ./gradlew test    # API tests
cd web && npm test          # web tests
```
