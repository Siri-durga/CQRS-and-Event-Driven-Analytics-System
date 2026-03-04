# CQRS and Event-Driven Analytics System

A high-performance e-commerce analytics system built with Node.js, PostgreSQL, and RabbitMQ, demonstrating the CQRS pattern and Event-Driven Architecture.

## Architecture

The system consists of three main services:
1. **Command Service**: Handles write operations (product and order creation). Uses the Transactional Outbox pattern to ensure reliable event delivery.
2. **Consumer Service**: Listens for events from RabbitMQ and updates materialized views in the read-side database. Implements idempotency to handle potential duplicate messages.
3. **Query Service**: Serves analytics data through a REST API from optimized, denormalized read models.

### Key Patterns
- **CQRS**: Decouples write and read logic for better scalability and performance.
- **Transactional Outbox**: Guarantees that database updates and event publishing happen atomically.
- **Event-Driven Architecture**: Uses asynchronous communication via RabbitMQ for loose coupling.
- **Eventual Consistency**: Read models are updated asynchronously, with a dedicated endpoint to monitor sync lag.

## Project Structure
```text
.
├── command-service/      # Write-side service
├── consumer-service/     # Event processing service
├── query-service/       # Read-side service
├── docker-compose.yml    # Infrastructure orchestration
├── .env.example          # Environment variables template
└── submission.json       # Evaluation configuration
```

## Setup and Running

### Prerequisites
- Docker and Docker Compose installed.

### Instructions
1. Clone the repository.
2. Run the system:
   ```bash
   docker-compose up --build
   ```
3. The services will be available at:
   - Command Service: `http://localhost:8080`
   - Query Service: `http://localhost:8081`

## API Endpoints

### Command Service (Port 8080)
- `POST /api/products`: Create a new product.
- `POST /api/orders`: Create a new order (decrements stock, publishes event).

### Query Service (Port 8081)
- `GET /api/analytics/products/{productId}/sales`: Product-specific sales metrics.
- `GET /api/analytics/categories/{category}/revenue`: Category revenue aggregation.
- `GET /api/analytics/customers/{customerId}/lifetime-value`: Customer LTV metrics.
- `GET /api/analytics/sync-status`: Lag monitoring and last processed event.

## Environment Variables
Refer to `.env.example` for the required environment variables.
