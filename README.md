

# Rust Axum Backend API

A modular backend API built with Rust, Axum, SQLx, and Tower HTTP.  
This project provides a scalable service architecture with authentication, admin management, compliance, assets, treasury, market, faucet, and oracle modules.

---

## Features

- ⚡ High-performance async API using Rust + Tokio
- 🌐 REST API powered by Axum
- 🗄️ SQLx database integration
- 🔐 Authentication module
- 🛡️ Configurable CORS support
- 📊 Request tracing & latency logging
- ❤️ Health check endpoint
- 🧩 Modular route architecture
- 🔄 Shared application state management
- 🌍 Environment-based configuration

---

## Tech Stack

- Rust
- Axum
- SQLx
- Reqwest
- Tower HTTP
- Tracing
- Anyhow
- Serde
- Tokio

---

# Project Structure

```bash
src/
├── config/
│   ├── db.rs
│   └── environment.rs
│
├── module/
│   ├── admin/
│   ├── asset/
│   ├── auth/
│   ├── compliance/
│   ├── faucet/
│   ├── market/
│   ├── oracle/
│   └── treasury/
│
├── router.rs
└── main.rs
```

---

# API Modules

| Module | Description |
|---|---|
| Auth | Authentication & authorization |
| Admin | Administrative operations |
| Asset | Asset management |
| Compliance | Compliance & verification |
| Faucet | Token faucet services |
| Market | Market-related operations |
| Treasury | Treasury management |
| Oracle | Oracle integrations |

---

# Router Overview

The application router is built using Axum and supports:

- Nested admin routes
- Public and authenticated routes
- Shared application state
- CORS middleware
- HTTP tracing middleware
- Health monitoring

Example mounted routes:

```text
/health
/auth/*
/admin/*
```

---

# Health Check

## Endpoint

```http
GET /health
```

## Response

### Healthy

```json
{
  "status": "ok"
}
```

### Degraded

```json
{
  "status": "degraded"
}
```

The health check validates database connectivity using:

```sql
SELECT 1
```

---

# Application State

The shared `AppState` contains:

```rust
pub struct AppState {
    pub db: DbPool,
    pub env: Environment,
    pub http_client: Client,
}
```

## Components

| Field | Description |
|---|---|
| `db` | Database connection pool |
| `env` | Environment configuration |
| `http_client` | Shared Reqwest HTTP client |

---

# CORS Configuration

CORS is dynamically configured from environment variables.

Supported:

- Credentials
- Custom origins
- Standard HTTP methods
- Authorization headers

Allowed methods:

```text
GET
POST
PUT
DELETE
OPTIONS
```

---

# Logging & Tracing

The project uses `tower_http::trace` and `tracing` for:

- Request tracing
- Response latency measurement
- Structured logs
- Error diagnostics

Latency is logged in milliseconds.

---

# Environment Variables

Example:

```env
DATABASE_URL=postgres://user:password@localhost/db
CORS_ALLOWED_ORIGINS=http://localhost:3000,http://localhost:5173
RUST_LOG=info
```

---

# Installation

## Prerequisites

- Rust (latest stable)
- PostgreSQL
- Cargo

Install Rust:

```bash
curl https://sh.rustup.rs -sSf | sh
```

---

# Running the Project

## Clone the repository

```bash
git clone <your-repository-url>
cd <project-name>
```

## Install dependencies

```bash
cargo build
```

## Run database migrations

```bash
sqlx migrate run
```

## Start the server

```bash
cargo run
```

---

# Example Request

```bash
curl http://localhost:8080/health
```

---

# Dependencies

Example core dependencies:

```toml
axum
tokio
sqlx
tower-http
reqwest
tracing
serde
anyhow
```

---

# Middleware

## Enabled Middleware

### CORS Layer

Handles:
- Allowed origins
- Credentials
- HTTP methods
- Headers

### Trace Layer

Provides:
- Structured request logs
- Latency tracking
- HTTP diagnostics

---

# Error Handling

The project uses `anyhow::Result` for ergonomic and contextual error handling.

Example:

```rust
HeaderValue::from_str(origin)
    .with_context(|| format!("invalid origin: {origin}"))
```

---

# Future Improvements

- JWT authentication
- OpenAPI / Swagger documentation
- Rate limiting
- Redis caching
- Metrics & monitoring
- WebSocket support
- Background jobs
