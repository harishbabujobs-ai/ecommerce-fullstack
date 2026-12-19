# Ecommerce Fullstack API — Project Documentation

## 1. Introduction

Ecommerce Fullstack API is a beginner-friendly REST backend for an online store. It is built with Python, FastAPI, SQLAlchemy, SQLite, Alembic, Pydantic, JWT authentication, and pytest.

The project demonstrates how to structure a growing Python application by separating:

- HTTP routing
- Request and response validation
- Authentication and authorization
- Business rules
- Database queries
- SQLAlchemy persistence
- Database migrations
- Integration tests

The backend exposes JSON APIs for user accounts, categories, products, carts, checkout, orders, and order fulfillment. It does not contain a frontend application, but it is suitable for use by React, React Native, or another HTTP client.

## 2. Purpose

This project provides:

- A learning-oriented ecommerce backend
- A reusable FastAPI application structure
- A practical authentication example using JWT
- A relational database design for an ecommerce catalog
- A transactional checkout workflow
- Role-based access control
- Automated integration tests

It is not intended to be a production payment or storefront platform without additional security, reliability, and operational work.

## 3. Technology Stack

| Technology | Use |
|---|---|
| Python 3.12+ | Application runtime |
| FastAPI | REST API framework |
| Uvicorn | ASGI development server |
| SQLAlchemy 2 | ORM and database access |
| SQLite | Default database |
| Alembic | Schema migrations |
| Pydantic | Validation and response schemas |
| PyJWT | Signed access tokens |
| pwdlib and Argon2 | Password hashing |
| python-dotenv | Environment configuration |
| pytest and httpx | Integration testing |
| Swagger UI and ReDoc | Interactive API documentation |

Application dependencies are declared in [`requirements.txt`](../requirements.txt).

## 4. Project Structure

```text
ecommerce-fullstack/
├── alembic/                 # Migration environment and revisions
├── app/
│   ├── api/v1/
│   │   ├── endpoints/       # HTTP route handlers
│   │   └── router.py        # API router assembly
│   ├── core/
│   │   ├── config.py        # Environment configuration
│   │   └── database.py      # SQLAlchemy engine and sessions
│   ├── dependencies/
│   │   └── auth.py          # Authentication dependencies
│   ├── models/              # SQLAlchemy database models
│   ├── repositories/        # Reusable database queries
│   ├── schemas/             # Pydantic input and output models
│   ├── services/            # Business workflows and rules
│   ├── create_admin.py      # Initial admin account setup
│   └── main.py              # FastAPI application
├── docs/                    # Documentation
├── tests/                   # API integration tests
├── alembic.ini              # Alembic configuration
└── requirements.txt         # Python dependencies
```

## 5. Architectural Design

The application follows a layered architecture:

```text
HTTP Client
    |
FastAPI Endpoint
    |
Pydantic Validation
    |
Authentication / Authorization
    |
Service Layer
    |
Repository / SQLAlchemy
    |
SQLite Database
```

### 5.1 Endpoint Layer

The endpoint modules receive HTTP requests and return HTTP responses. They:

- Parse URL parameters and JSON bodies
- Invoke FastAPI dependencies
- Call service functions
- Return Pydantic response models
- Specify HTTP status codes

Endpoint modules are grouped into authentication, users, categories, products, carts, and orders.

### 5.2 Schema Layer

Pydantic schemas define the accepted request fields and returned response fields.

Schemas provide:

- Type validation
- Field length checks
- Positive-number checks
- Email validation
- Input/output separation
- JSON serialization of SQLAlchemy models

### 5.3 Service Layer

Services contain business rules that may involve several steps or database operations.

Examples include:

- Registering and authenticating users
- Validating cart quantities
- Calculating checkout totals
- Creating order snapshots
- Decreasing inventory
- Rolling back failed transactions

### 5.4 Repository Layer

Repositories isolate reusable SQLAlchemy queries from route and service code.

Examples include:

- Finding a user
- Creating or locating a cart
- Searching products
- Loading an order for its owner

### 5.5 Model Layer

SQLAlchemy models map Python classes to database tables and define relationships between records.

## 6. Database Design

```mermaid
erDiagram
    USERS ||--o| CARTS : owns
    CARTS ||--o{ CART_ITEMS : contains
    PRODUCTS ||--o{ CART_ITEMS : selected_as
    CATEGORIES ||--o{ PRODUCTS : groups
    USERS ||--o{ ORDERS : places
    ORDERS ||--|{ ORDER_ITEMS : snapshots
    PRODUCTS o|--o{ ORDER_ITEMS : referenced_by
```

### 6.1 Users

The `users` table stores:

- Primary key
- Unique email address
- Full name
- Password hash
- Role (`customer` or `admin`)
- Active status
- Creation timestamp
- Update timestamp

Public registration cannot assign the `admin` role.

### 6.2 Categories

The `categories` table stores:

- Primary key
- Unique name
- Optional description

A category with products cannot be deleted.

### 6.3 Products

The `products` table stores:

- Primary key
- Name
- Optional description
- Decimal price
- Inventory quantity
- Active status
- Category ID
- Creation timestamp
- Update timestamp

Database constraints ensure that:

- Price is greater than zero
- Inventory is never negative
- Products reference valid categories

Deleting a product performs a soft delete by setting `is_active` to `false`.

### 6.4 Carts

The `carts` table stores one cart per user.

The `cart_items` table stores:

- Cart ID
- Product ID
- Quantity

The combination of cart ID and product ID is unique. This means a product appears only once in a cart, and quantity is increased when the same product is added again.

### 6.5 Orders

The `orders` table stores:

- Owner user ID
- Status
- Subtotal
- Tax
- Shipping charge
- Total
- Creation timestamp
- Update timestamp

Supported statuses are:

```text
paid
processing
shipped
delivered
cancelled
```

### 6.6 Order Items

The `order_items` table stores a purchase snapshot:

- Order ID
- Optional product ID
- Product name
- Unit price
- Quantity
- Line total

The product name and unit price are copied when checkout occurs. Later catalog edits or soft deletion do not rewrite the customer's order history.

## 7. Request Lifecycle

A typical request follows this flow:

```text
1. Uvicorn receives the HTTP request.
2. FastAPI selects the route.
3. Pydantic validates the request.
4. Dependencies validate authentication or authorization.
5. A service executes business logic.
6. SQLAlchemy reads or updates the database.
7. Pydantic serializes the response.
8. FastAPI sends JSON and an HTTP status code.
```

Database sessions are request-scoped. `get_db()` creates a session and closes it after the request finishes.

## 8. Configuration

Configuration is loaded by [`app/core/config.py`](../app/core/config.py) from environment variables and `.env`.

| Variable | Default | Purpose |
|---|---|---|
| `DATABASE_URL` | `sqlite:///./ecommerce_fullstack.db` | Database connection |
| `SECRET_KEY` | Development placeholder | JWT signing key |
| `ACCESS_TOKEN_EXPIRE_MINUTES` | `60` | Token lifetime |
| `TAX_RATE` | `0.08` | Checkout tax rate |
| `SHIPPING_FEE` | `5.00` | Shipping cost |
| `FREE_SHIPPING_THRESHOLD` | `50.00` | Free shipping threshold |
| `CORS_ORIGINS` | Local frontend URLs | Allowed browser origins |
| `ADMIN_EMAIL` | Empty | Initial admin account |
| `ADMIN_PASSWORD` | Empty | Initial admin password |
| `ADMIN_FULL_NAME` | `Store Admin` | Initial admin name |

The example file is [`.env.example`](../.env.example). Copy it to `.env` before running the project.

Never commit real secrets or use the development JWT secret in a deployment.

## 9. Authentication and Authorization

### 9.1 Password Security

Passwords are:

- Validated to be at least eight characters
- Hashed with pwdlib using Argon2
- Stored only as password hashes

Plaintext passwords are not stored or logged.

### 9.2 JWT Login

Login returns a signed JWT containing:

- User ID as `sub`
- Expiration time as `exp`

The access token is sent in the `Authorization` header:

```text
Authorization: Bearer <access_token>
```

For every protected request, the server verifies the signature and expiration, reloads the current user, and rejects inactive accounts.

### 9.3 Roles

The project has two roles:

| Role | Permissions |
|---|---|
| `customer` | Profile, cart, checkout, own order history |
| `admin` | Catalog writes, inventory updates, order status updates |

Role checks occur on protected routes rather than by trusting a role stored in the browser.

## 10. API Reference

All application endpoints are below `/api/v1`.

### 10.1 Authentication

| Method | Path | Access | Description |
|---|---|---|---|
| `POST` | `/auth/register` | Public | Register a customer |
| `POST` | `/auth/login` | Public | Obtain an access token |

Example registration body:

```json
{
  "email": "buyer@example.com",
  "full_name": "Sam Buyer",
  "password": "correct-horse-42"
}
```

### 10.2 Users

| Method | Path | Access | Description |
|---|---|---|---|
| `GET` | `/users/me` | Authenticated | Read own profile |
| `PUT` | `/users/me` | Authenticated | Update name or email |
| `DELETE` | `/users/me` | Authenticated | Deactivate account |

### 10.3 Categories

| Method | Path | Access | Description |
|---|---|---|---|
| `POST` | `/categories` | Admin | Create category |
| `GET` | `/categories` | Public | List categories |
| `GET` | `/categories/{id}` | Public | Read category |
| `PUT` | `/categories/{id}` | Admin | Update category |
| `DELETE` | `/categories/{id}` | Admin | Delete empty category |

### 10.4 Products

| Method | Path | Access | Description |
|---|---|---|---|
| `POST` | `/products` | Admin | Create product |
| `GET` | `/products` | Public | Search and paginate products |
| `GET` | `/products/{id}` | Public | Read product |
| `PUT` | `/products/{id}` | Admin | Update product |
| `PATCH` | `/products/{id}/inventory` | Admin | Set inventory |
| `DELETE` | `/products/{id}` | Admin | Deactivate product |

Product filters:

- `search`
- `category_id`
- `min_price`
- `max_price`
- `limit`
- `offset`

Example:

```text
GET /api/v1/products?search=notebook&category_id=1&limit=10&offset=0
```

Example product body:

```json
{
  "name": "Notebook",
  "description": "A5 ruled notebook",
  "price": "12.50",
  "inventory": 20,
  "category_id": 1
}
```

### 10.5 Cart

| Method | Path | Access | Description |
|---|---|---|---|
| `GET` | `/cart` | Authenticated | Read own cart |
| `POST` | `/cart/items` | Authenticated | Add product |
| `PATCH` | `/cart/items/{item_id}` | Authenticated | Update quantity |
| `DELETE` | `/cart/items/{item_id}` | Authenticated | Remove item |
| `DELETE` | `/cart` | Authenticated | Clear cart |

Example:

```json
{
  "product_id": 1,
  "quantity": 2
}
```

### 10.6 Orders

| Method | Path | Access | Description |
|---|---|---|---|
| `POST` | `/orders/checkout` | Authenticated | Create order |
| `GET` | `/orders` | Authenticated | List own orders |
| `GET` | `/orders/{id}` | Authenticated owner | Read own order |
| `PATCH` | `/orders/{id}/status` | Admin | Change status |

Checkout accepts no prices or totals from the client. The backend rechecks products and inventory and calculates all prices.

## 11. Cart and Pricing Rules

For each cart item:

- Product availability is checked.
- Cart quantity must remain positive.
- Quantity cannot exceed current inventory.
- The line total is price multiplied by quantity.
- Unavailable items are excluded from subtotal.

The backend uses `Decimal` for all monetary values instead of binary floating-point values.

Default checkout calculations:

```text
tax = subtotal * 0.08
shipping = 5.00 when subtotal is below 50.00
shipping = 0.00 when subtotal is 50.00 or greater
total = subtotal + tax + shipping
```

Values can be changed through environment variables.

## 12. Checkout Workflow

Checkout is implemented in [`app/services/order_service.py`](../app/services/order_service.py).

The workflow is:

1. Load the customer's cart.
2. Reject an empty cart.
3. Confirm that all products are active.
4. Confirm that inventory covers every quantity.
5. Calculate prices from database records.
6. Calculate tax and shipping.
7. Invoke the mock payment service.
8. Create the order.
9. Create order-item purchase snapshots.
10. Decrease product inventory conditionally.
11. Clear the cart.
12. Commit the transaction.

Any exception rolls back every database change in the checkout workflow.

## 13. Error Format

The application uses a stable error envelope:

```json
{
  "error": {
    "status": 409,
    "message": "Requested quantity exceeds available inventory",
    "path": "/api/v1/cart/items"
  }
}
```

Validation errors use HTTP `422` and include Pydantic field details. Unexpected server errors are logged but do not expose traceback information to clients.

## 14. Database Migrations

The migration configuration is [`alembic.ini`](../alembic.ini). The migration environment is [`alembic/env.py`](../alembic/env.py).

Apply migrations:

```bash
alembic upgrade head
```

Create a migration after changing models:

```bash
alembic revision --autogenerate -m "describe change"
alembic upgrade head
```

Verify migration/model consistency:

```bash
alembic check
```

Alembic is intentionally used instead of creating tables at application startup.

## 15. Testing

Tests use FastAPI's `TestClient` and an isolated in-memory SQLite database.

Run tests:

```bash
pytest -q
```

The test suite covers:

- Registration and login
- JWT-protected routes
- Admin authorization
- Category CRUD
- Product CRUD and search
- Cart operations
- Cart totals
- Checkout
- Order ownership
- Order status updates
- Invalid input
- Inventory rollback

Test fixtures are in [`tests/conftest.py`](../tests/conftest.py), and test cases are in [`tests/test_api.py`](../tests/test_api.py).

## 16. Local Setup

### 16.1 Create an Environment

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 16.2 Configure the Environment

```bash
cp .env.example .env
```

Set at least a strong `SECRET_KEY`.

### 16.3 Initialize the Database

```bash
alembic upgrade head
```

### 16.4 Create an Admin

Set the admin variables in `.env`, then run:

```bash
python -m app.create_admin
```

The command creates or promotes only the configured account.

### 16.5 Start the Server

```bash
uvicorn app.main:app --reload
```

Open:

- Swagger UI: `http://127.0.0.1:8000/docs`
- ReDoc: `http://127.0.0.1:8000/redoc`
- Health endpoint: `http://127.0.0.1:8000/health`

## 17. Frontend Integration

HTTP clients should use JSON request bodies and a bearer token for protected operations.

Example JavaScript flow:

```javascript
const api = "https://ecommerce-fullstack-dm4r.onrender.com/api/v1";

async function request(path, options = {}) {
  const response = await fetch(`${api}${path}`, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...(options.token
        ? { Authorization: `Bearer ${options.token}` }
        : {}),
      ...options.headers,
    },
  });

  if (!response.ok) {
    const body = await response.json();
    throw new Error(body.error?.message || response.statusText);
  }

  return response.status === 204 ? null : response.json();
}
```

This example uses the deployed Render API. For local development, set `api` to `http://127.0.0.1:8000/api/v1`.

A frontend should:

- Keep tokens in secure platform-appropriate storage
- Never hard-code secrets
- Never accept catalog prices or totals from an unchecked client
- Always derive cart owners from the authenticated JWT
- Handle `401`, `403`, `409`, and `422` responses explicitly

Browser CORS must include the frontend origin in `CORS_ORIGINS`. React Native does not use browser CORS rules.

## 18. Security Considerations

Current protections include:

- Argon2 password hashing
- Signed, expiring JWTs
- Server-side role checks
- Database foreign keys
- Database uniqueness constraints
- Database check constraints
- Pydantic input validation
- User ownership checks for carts and orders
- Soft account/product deletion

Before production use, add:

- HTTPS
- Secret management
- Login and registration rate limiting
- Refresh-token rotation
- Password-reset and account verification flows
- Security headers
- Dependency scanning
- Audit logging
- Monitoring and alerting
- Real payment-provider integration
- Secure webhook verification
- Idempotency keys
- Regular database backups

## 19. Scaling Considerations

For larger deployments:

- Replace SQLite with PostgreSQL.
- Add Redis for caching and rate limits.
- Put catalog cache invalidation rules behind explicit invalidation or event logic.
- Run API instances behind a load balancer.
- Keep API instances stateless.
- Move slow work to background workers.
- Use an outbox for reliable asynchronous events.
- Introduce payment webhooks and signed event verification.
- Configure structured logging and distributed tracing.
- Run migrations during controlled deployments.
- Separate test, staging, and production databases.

The mock payment service, SQLite database, and development JWT secret make this project appropriate for learning and local development rather than an immediately production-ready ecommerce platform.
