# Requirements
**Functional & Non-Functional Specification**
E-Commerce Platform Case Study
_Prepared: April 2026_

---

## 1. Functional Requirements

The following table defines all functional requirements of the e-commerce platform. Each requirement is assigned a unique ID and maps to a specific user-facing or admin-facing capability.

| **ID** | **Feature** | **Description** |
|--------|-------------|-----------------|
| **FR-01** | User Registration & Auth | Users can register, login via email/password or OAuth (Google, Facebook). JWT-based session management. |
| **FR-02** | Product Catalog | Browse products by category, search by keyword, filter by price/rating/availability. |
| **FR-03** | Product Detail | View product images (gallery), description, SKU, reviews, related items, real-time stock count. |
| **FR-04** | Shopping Cart | Add/remove/update items, apply coupons, view subtotal, persist cart across sessions. |
| **FR-05** | Checkout & Payment | Multi-step checkout: address → shipping → payment (Stripe/PayPal). Order confirmation email. |
| **FR-06** | Order Management | Users view order history, track status. Admins update status, manage returns & refunds. |
| **FR-07** | Inventory Management | Admins add/edit/delete products, set stock thresholds, receive low-stock alerts. |
| **FR-08** | Reviews & Ratings | Verified-purchase reviews with star rating; admin moderation queue. |
| **FR-09** | Search & Discovery | Full-text search with Elasticsearch; autocomplete suggestions; sponsored listing support. |
| **FR-10** | Notifications | Email (SendGrid) + push (FCM) for order updates, price drops, back-in-stock alerts. |
| **FR-11** | Wishlist | Save products for later; share wishlist via link; move items to cart. |
| **FR-12** | Admin Dashboard | Analytics: revenue, GMV, DAU. Export reports as CSV/PDF. |

---

## 2. Non-Functional Requirements

Non-functional requirements govern system quality attributes. They are binding constraints on design and implementation decisions.

| **Category** | **ID** | **Requirement** |
|--------------|--------|-----------------|
| **Performance** | NFR-01 | API p95 latency < 200 ms under normal load; page load < 2 s (LCP). |
| **Scalability** | NFR-02 | Handle 50,000 concurrent users; horizontal auto-scaling on AWS EKS. |
| **Availability** | NFR-03 | 99.9% uptime SLA; multi-AZ deployment; RTO < 1 h, RPO < 15 min. |
| **Security** | NFR-04 | OWASP Top-10 compliance; AES-256 data at rest; TLS 1.3 in transit; PCI-DSS for card data. |
| **Compliance** | NFR-05 | GDPR data-subject rights (export, delete); CCPA opt-out; audit logging. |
| **Maintainability** | NFR-06 | Microservices; CI/CD pipelines; 80% unit-test code coverage; IaC (Terraform). |
| **Observability** | NFR-07 | Centralised logging (ELK); distributed tracing (Jaeger); Prometheus + Grafana dashboards. |

---

## 3. Constraints & Assumptions

### 3.1 Constraints

- Cloud-native deployment on AWS (preferred region: us-east-1).
- Payment gateway must be Stripe (primary) with PayPal as fallback.
- Mobile apps (iOS/Android) consume the same REST API as the web frontend.
- All services must be containerised (Docker) and orchestrated via Kubernetes.

### 3.2 Assumptions

- Initial launch targets a single country (US); i18n scaffolding needed for future expansion.
- Third-party logistics (3PL) partners expose webhooks for shipment tracking.
- Product catalogue is expected to reach ~500,000 SKUs within 2 years.
- Admin users have dedicated auth roles managed through an internal IAM.

---

## 4. Prioritisation (MoSCoW)

| **Priority** | **Requirements** |
|--------------|------------------|
| **Must Have** | FR-01, FR-02, FR-03, FR-04, FR-05, FR-06 — core commerce flow |
| **Should Have** | FR-07, FR-08, FR-09, FR-10 — inventory, reviews, search, notifications |
| **Could Have** | FR-11, FR-12 — wishlist, admin analytics dashboard |
| **Won't Have (v1)** | Multi-currency, marketplace (3P sellers), in-app chat |
