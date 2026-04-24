# API Design
**Endpoints, Request/Response Format & Status Codes**
E-Commerce Platform Case Study
_Prepared: April 2026_

---

## 1. API Conventions

### Base URL

```
https://api.shopname.com/v1
```

### Authentication

All protected endpoints require a Bearer token in the Authorization header:

```
Authorization: Bearer <JWT_ACCESS_TOKEN>
```

### Common Headers

| **Header** | **Description** |
|------------|-----------------|
| `Content-Type: application/json` | Required for POST/PUT/PATCH requests. |
| `Accept: application/json` | Expected response format. |
| `X-Request-ID: <uuid>` | Client-generated trace ID for debugging. |
| `X-Idempotency-Key: <uuid>` | Required for `POST /orders` and `POST /payments`. |

### Pagination

Paginated endpoints accept cursor or offset-based parameters:

```
GET /products?page=1&limit=20&sort=price:asc
```

```json
{
  "data": [...],
  "meta": { "page": 1, "limit": 20, "total": 1042, "pages": 53 }
}
```

---

## 2. Auth Endpoints

### `POST /auth/register` — Register a new user account

**Request Body**
```json
{
  "email": "jane@example.com",
  "password": "Str0ngP@ss!",
  "full_name": "Jane Doe"
}
```

**Response Body**
```json
{
  "user": { "id": "uuid", "email": "...", "role": "customer" },
  "access_token": "eyJ...",
  "refresh_token": "...",
  "expires_in": 3600
}
```

**Status codes:** `201 Created` | `400 Bad Request` | `409 Conflict`

---

### `POST /auth/login` — Authenticate and receive tokens

**Request Body**
```json
{
  "email": "jane@example.com",
  "password": "Str0ngP@ss!"
}
```

**Response Body**
```json
{
  "access_token": "eyJ...",
  "refresh_token": "...",
  "expires_in": 3600
}
```

**Status codes:** `200 OK` | `401 Unauthorized`

---

### `POST /auth/refresh` — Rotate access token using refresh token

**Request Body**
```json
{ "refresh_token": "..." }
```

**Response Body**
```json
{ "access_token": "eyJ...", "expires_in": 3600 }
```

**Status codes:** `200 OK` | `401 Unauthorized`

---

### `POST /auth/logout` — Invalidate refresh token _(requires auth)_

**Status codes:** `204 No Content` | `401 Unauthorized`

---

## 3. Product Endpoints

### `GET /products` — List products with filters & pagination

**Query params:** `category`, `min_price`, `max_price`, `q`, `sort`, `page`, `limit`

**Response Body**
```json
{
  "data": [{ "id": "...", "name": "...", "base_price": 29.99, "rating": 4.2 }],
  "meta": { "page": 1, "total": 842 }
}
```

**Status codes:** `200 OK`

---

### `GET /products/:id` — Get full product details including variants

**Status codes:** `200 OK` | `404 Not Found`

---

### `POST /products` — Create product _(Admin only)_

**Request Body**
```json
{
  "name": "...",
  "category_id": "uuid",
  "base_price": 49.99,
  "description": "..."
}
```

**Response Body**
```json
{ "id": "uuid", "name": "...", "slug": "...", "created_at": "..." }
```

**Status codes:** `201 Created` | `400` | `403`

---

### `PUT /products/:id` — Update product _(Admin only)_

**Request Body**
```json
{ "name": "Updated Name", "base_price": 44.99 }
```

**Response Body**
```json
{ "id": "uuid", "name": "Updated Name", "updated_at": "..." }
```

**Status codes:** `200 OK` | `403` | `404`

---

### `DELETE /products/:id` — Soft-delete product _(Admin only)_

**Status codes:** `204 No Content` | `403` | `404`

---

## 4. Cart Endpoints

### `GET /cart` — Retrieve current user cart

**Status codes:** `200 OK` | `401`

---

### `POST /cart/items` — Add item to cart

**Request Body**
```json
{ "variant_id": "uuid", "quantity": 2 }
```

**Response Body**
```json
{ "items": [...], "subtotal": 59.98 }
```

**Status codes:** `200 OK` | `400` | `422 (out of stock)`

---

### `PATCH /cart/items/:variantId` — Update item quantity

**Request Body**
```json
{ "quantity": 3 }
```

**Response Body**
```json
{ "items": [...], "subtotal": 89.97 }
```

**Status codes:** `200 OK` | `422`

---

### `DELETE /cart/items/:variantId` — Remove item from cart

**Status codes:** `204 No Content`

---

### `POST /cart/coupon` — Apply coupon code

**Request Body**
```json
{ "code": "SAVE10" }
```

**Response Body**
```json
{ "discount": 8.99, "subtotal_after_discount": 80.98 }
```

**Status codes:** `200 OK` | `400 (invalid coupon)`

---

## 5. Order Endpoints

### `POST /orders` — Place order from current cart _(idempotent)_

**Request Body**
```json
{ "address_id": "uuid", "shipping_method": "standard" }
```

**Response Body**
```json
{
  "id": "uuid",
  "status": "pending",
  "total": 89.97,
  "payment_url": "https://..."
}
```

**Status codes:** `201 Created` | `400` | `422` | `409`

---

### `GET /orders` — List authenticated user orders

**Status codes:** `200 OK` | `401`

---

### `GET /orders/:id` — Get order detail with tracking

**Status codes:** `200 OK` | `403` | `404`

---

### `POST /orders/:id/cancel` — Cancel order _(if status is pending/confirmed)_

**Request Body**
```json
{ "reason": "Changed my mind" }
```

**Response Body**
```json
{ "id": "...", "status": "cancelled" }
```

**Status codes:** `200 OK` | `409 (cannot cancel)`

---

## 6. Status Codes Reference

| **Code** | **Meaning** |
|----------|-------------|
| **200 OK** | Request succeeded; body contains requested resource. |
| **201 Created** | Resource successfully created; Location header present. |
| **204 No Content** | Success with no response body (e.g., DELETE). |
| **400 Bad Request** | Invalid input; validation errors returned in body. |
| **401 Unauthorized** | Missing or invalid authentication token. |
| **403 Forbidden** | Authenticated but lacks permission. |
| **404 Not Found** | Resource does not exist. |
| **409 Conflict** | Duplicate resource or state conflict (e.g., duplicate email). |
| **422 Unprocessable Entity** | Semantic validation failed (e.g., insufficient stock). |
| **429 Too Many Requests** | Rate limit exceeded; `Retry-After` header present. |
| **500 Internal Server Error** | Unexpected server error; trace ID in response for debugging. |
| **503 Service Unavailable** | Downstream dependency unavailable; circuit breaker open. |

---

## 7. Error Response Format

All errors return a consistent JSON envelope:

```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Only 1 unit of SKU ABC-123 is available.",
    "field": "quantity",
    "trace_id": "abc-def-123"
  }
}
```
