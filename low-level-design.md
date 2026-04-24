# Low-Level Design
**Database Schema & Class / Entity Design**
E-Commerce Platform Case Study
_Prepared: April 2026_

---

## 1. Database Schema

PostgreSQL is used as the primary relational database. All tables include `created_at` / `updated_at` timestamps and soft-delete via `deleted_at`. UUIDs are used as primary keys for all entities to support distributed generation without coordination.

### 1.1 users

```sql
CREATE TABLE users (
  id            UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email         VARCHAR(320) UNIQUE NOT NULL,
  password_hash VARCHAR(255),           -- NULL for OAuth-only accounts
  full_name     VARCHAR(255) NOT NULL,
  phone         VARCHAR(20),
  role          user_role NOT NULL DEFAULT 'customer',  -- customer|admin|support
  oauth_provider VARCHAR(50),           -- google|facebook|NULL
  oauth_id      VARCHAR(255),
  email_verified BOOLEAN DEFAULT FALSE,
  created_at    TIMESTAMPTZ DEFAULT NOW(),
  updated_at    TIMESTAMPTZ DEFAULT NOW(),
  deleted_at    TIMESTAMPTZ
);

CREATE INDEX idx_users_email ON users(email);
```

### 1.2 addresses

```sql
CREATE TABLE addresses (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id     UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  label       VARCHAR(50),             -- Home | Office | etc.
  line1       VARCHAR(255) NOT NULL,
  line2       VARCHAR(255),
  city        VARCHAR(100) NOT NULL,
  state       VARCHAR(100) NOT NULL,
  postal_code VARCHAR(20)  NOT NULL,
  country     CHAR(2)      NOT NULL,   -- ISO 3166-1 alpha-2
  is_default  BOOLEAN DEFAULT FALSE,
  created_at  TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.3 categories

```sql
CREATE TABLE categories (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  parent_id  UUID REFERENCES categories(id),  -- NULL = root
  name       VARCHAR(120) NOT NULL,
  slug       VARCHAR(120) UNIQUE NOT NULL,
  image_url  TEXT,
  sort_order INT DEFAULT 0,
  is_active  BOOLEAN DEFAULT TRUE
);
```

### 1.4 products

```sql
CREATE TABLE products (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  category_id UUID NOT NULL REFERENCES categories(id),
  name        VARCHAR(255) NOT NULL,
  slug        VARCHAR(255) UNIQUE NOT NULL,
  description TEXT,
  base_price  NUMERIC(12,2) NOT NULL,
  is_active   BOOLEAN DEFAULT TRUE,
  created_at  TIMESTAMPTZ DEFAULT NOW(),
  updated_at  TIMESTAMPTZ DEFAULT NOW(),
  deleted_at  TIMESTAMPTZ
);

CREATE TABLE product_variants (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  sku        VARCHAR(100) UNIQUE NOT NULL,
  attributes JSONB,             -- {"color":"Red","size":"M"}
  price      NUMERIC(12,2) NOT NULL,
  stock_qty  INT NOT NULL DEFAULT 0,
  weight_g   INT
);

CREATE TABLE product_images (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  url        TEXT NOT NULL,
  alt_text   VARCHAR(255),
  sort_order INT DEFAULT 0
);

CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_variants_product   ON product_variants(product_id);
```

### 1.5 orders & order_items

```sql
CREATE TYPE order_status AS ENUM (
  'pending', 'payment_processing', 'confirmed',
  'packed', 'shipped', 'delivered', 'cancelled', 'refunded'
);

CREATE TABLE orders (
  id                  UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id             UUID NOT NULL REFERENCES users(id),
  status              order_status NOT NULL DEFAULT 'pending',
  shipping_address_id UUID REFERENCES addresses(id),
  subtotal            NUMERIC(12,2) NOT NULL,
  discount            NUMERIC(12,2) DEFAULT 0,
  shipping_cost       NUMERIC(12,2) DEFAULT 0,
  tax                 NUMERIC(12,2) DEFAULT 0,
  total               NUMERIC(12,2) NOT NULL,
  coupon_code         VARCHAR(50),
  notes               TEXT,
  created_at          TIMESTAMPTZ DEFAULT NOW(),
  updated_at          TIMESTAMPTZ DEFAULT NOW()
);

CREATE TABLE order_items (
  id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id    UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  variant_id  UUID NOT NULL REFERENCES product_variants(id),
  quantity    INT NOT NULL CHECK (quantity > 0),
  unit_price  NUMERIC(12,2) NOT NULL,
  total_price NUMERIC(12,2) GENERATED ALWAYS AS (quantity * unit_price) STORED
);

CREATE INDEX idx_orders_user   ON orders(user_id);
CREATE INDEX idx_orders_status ON orders(status);
```

### 1.6 payments

```sql
CREATE TABLE payments (
  id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id     UUID NOT NULL REFERENCES orders(id),
  provider     VARCHAR(30) NOT NULL,   -- stripe | paypal
  provider_ref VARCHAR(255) UNIQUE,    -- Stripe PaymentIntent ID
  amount       NUMERIC(12,2) NOT NULL,
  currency     CHAR(3) DEFAULT 'USD',
  status       VARCHAR(30) NOT NULL,   -- pending|succeeded|failed|refunded
  metadata     JSONB,
  created_at   TIMESTAMPTZ DEFAULT NOW()
);
```

### 1.7 reviews

```sql
CREATE TABLE reviews (
  id         UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES users(id),
  order_id   UUID REFERENCES orders(id),   -- verified purchase
  rating     SMALLINT NOT NULL CHECK (rating BETWEEN 1 AND 5),
  title      VARCHAR(200),
  body       TEXT,
  status     VARCHAR(20) DEFAULT 'pending',  -- pending|approved|rejected
  created_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE (product_id, user_id)
);
```

---

## 2. Class / Entity Design

The following describes the key domain entities and their relationships. Each microservice owns its bounded context.

| **Entity** | **Key Attributes** | **Key Methods / Behaviours** |
|------------|--------------------|------------------------------|
| **User** | id, email, role, oauth | `register()`, `login()`, `generateToken()`, `requestPasswordReset()` |
| **Product** | id, name, variants[], images[] | `publish()`, `unpublish()`, `addVariant()`, `updatePrice()` |
| **ProductVariant** | sku, attributes, price, stockQty | `reserve(qty)`, `release(qty)`, `isInStock()` |
| **Cart** | userId, items[], coupon | `addItem()`, `removeItem()`, `applyCoupon()`, `checkout()` |
| **Order** | id, userId, status, total | `confirm()`, `cancel()`, `requestRefund()`, `trackShipment()` |
| **Payment** | orderId, provider, amount, status | `charge()`, `refund()`, `handleWebhook()` |
| **Review** | productId, userId, rating, body | `approve()`, `reject()`, `flag()` |
| **Notification** | userId, channel, template, payload | `send()`, `schedule()`, `markRead()` |

---

## 3. Key Design Decisions

### 3.1 UUID vs. Auto-Increment IDs

UUIDs (v4) are used to allow distributed ID generation across microservices without a shared sequence, and to prevent enumeration attacks.

### 3.2 JSONB for Variant Attributes

Product variants store their attributes (color, size, material) as JSONB. This avoids an EAV pattern and supports flexible, schema-free attribute sets while retaining indexability via GIN indexes.

### 3.3 Saga Pattern for Order Checkout

The checkout flow is implemented as an orchestrated saga: Order Service coordinates the sequence of Inventory-reserve → Payment-charge → Inventory-confirm steps. On failure at any step, compensating transactions are triggered (e.g., release reserved stock, void payment).

### 3.4 Soft Deletes

Critical entities (users, products, orders) use soft deletes (`deleted_at` timestamp) to preserve audit trails and enable recovery, while filtering deleted records at the application layer via query scopes.
