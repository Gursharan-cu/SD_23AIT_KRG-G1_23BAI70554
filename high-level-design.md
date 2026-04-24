# High-Level Design
**System Architecture & Component Overview**
E-Commerce Platform Case Study
_Prepared: April 2026_

---

## 1. Architecture Overview

The platform follows a microservices architecture deployed on AWS. Client traffic (web, mobile, third-party integrations) flows through CloudFront CDN and an API Gateway before reaching independently deployable services. Services communicate synchronously via REST/gRPC for low-latency operations and asynchronously via Apache Kafka for event-driven workflows such as order processing and notifications.

---

## 2. Architecture Diagram

The diagram below describes the logical layers and the flow of a typical user request.

```
┌──────────────────────────────────────────────────────────────────┐
│                        CLIENT TIER                               │
│    Web Browser   │   iOS / Android App   │  3rd-Party API        │
└────────────────────────────┬─────────────────────────────────────┘
                             │  HTTPS
                    ┌────────▼────────┐
                    │  CloudFront CDN │  ← Static assets, images
                    └────────┬────────┘
                             │
                    ┌────────▼────────┐
                    │   API Gateway   │  ← Auth, rate-limit, routing
                    │    (Kong)       │
                    └──┬──┬──┬──┬────┘
         ┌─────────────┘  │  │  └──────────────────┐
         │                │  │                     │
  ┌──────▼──────┐  ┌──────▼──────┐  ┌─────────────▼────┐  ...
  │ Auth Service│  │Product Svc  │  │  Order Service   │
  └──────┬──────┘  └──────┬──────┘  └─────────┬────────┘
         │                │                    │
  ┌──────▼────────────────▼────────────────────▼──────────────┐
  │                   Apache Kafka (MSK)                       │
  │   order-placed │ payment-confirmed │ stock-updated │ ...   │
  └───────────────────────────────────────────────────────────┘
         │                │                    │
  ┌──────▼──────┐  ┌──────▼──────┐  ┌─────────▼──────┐
  │  Payment Svc│  │ Inventory   │  │Notification Svc│
  └─────────────┘  └─────────────┘  └────────────────┘

DATA STORES
  ┌────────────┐  ┌────────────┐  ┌──────────────┐  ┌──────┐
  │ PostgreSQL │  │   Redis    │  │Elasticsearch │  │  S3  │
  │  (RDS)     │  │(ElastiCache│  │              │  │      │
  └────────────┘  └────────────┘  └──────────────┘  └──────┘
```

---

## 3. Component Descriptions

| **Component** | **Responsibility** |
|---------------|-------------------|
| **CDN (CloudFront)** | Edge caching for static assets and product images; reduces origin load by ~70%. |
| **API Gateway (Kong)** | Single entry point for all client traffic; handles rate-limiting, auth, routing, and SSL termination. |
| **Auth Service** | Issues & validates JWT tokens; OAuth 2.0 integration; manages refresh-token rotation. |
| **Product Service** | CRUD for products, categories, variants, and media; publishes events on inventory changes. |
| **Search Service** | Elasticsearch-backed full-text search, faceted filtering, autocomplete, and relevance tuning. |
| **Order Service** | Orchestrates checkout: cart validation → payment → fulfilment event; saga-pattern rollback. |
| **Payment Service** | Stripe/PayPal integration; idempotency keys prevent double-charge; PCI-scope isolation. |
| **Notification Service** | Consumes domain events; dispatches email (SendGrid) and push (FCM) messages asynchronously. |
| **User Service** | Profile, address book, preferences; GDPR data-export/delete endpoints. |
| **Inventory Service** | Real-time stock tracking; reserve-then-confirm pattern; publishes low-stock events. |
| **Review Service** | Stores & moderates product reviews; computes aggregate ratings; prevents duplicate submissions. |
| **Admin Service** | Protected admin APIs for catalogue, orders, users; exports analytics reports. |

---

## 4. Data Stores

| **Store** | **Purpose & Notes** |
|-----------|---------------------|
| **PostgreSQL (RDS)** | Primary relational store for Users, Orders, Products, Inventory. Multi-AZ, read replicas. |
| **Redis (ElastiCache)** | Session cache, cart persistence, rate-limit counters, hot-product cache (TTL 60 s). |
| **Elasticsearch** | Product search index; near-real-time sync via Logstash pipeline from PostgreSQL. |
| **S3 + CloudFront** | Object storage for product images, invoices, CSV exports; served via CDN. |
| **Kafka (MSK)** | Async event bus: order-placed, payment-confirmed, stock-updated, shipment-tracked topics. |

---

## 5. Communication Patterns

### 5.1 Synchronous (REST / gRPC)

- Client → API Gateway → Service: standard request-response for reads and mutations.
- Service-to-service: gRPC for low-latency inter-service calls (e.g., Order → Inventory reservation).

### 5.2 Asynchronous (Event-Driven via Kafka)

- Order Service publishes `order-placed`; Payment, Inventory, and Notification services consume it.
- Guarantees at-least-once delivery; idempotency keys ensure exactly-once business semantics.
- Dead-letter topics (DLT) capture failed events for alerting and replay.

---

## 6. Deployment Environment

| **Layer** | **Technology Choice** |
|-----------|-----------------------|
| **Container Runtime** | Docker images; stored in ECR; base image: distroless |
| **Orchestration** | AWS EKS (Kubernetes 1.29); HPA for CPU/RPS-based autoscaling |
| **Networking** | AWS VPC; private subnets for services/DBs; public subnets for ALB |
| **IaC** | Terraform modules; GitOps via ArgoCD |
| **CI/CD** | GitHub Actions → build → unit tests → Docker push → ArgoCD deploy |
