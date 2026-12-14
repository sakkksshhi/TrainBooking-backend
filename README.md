# IRCTC – Railway Reservation System

A microservices-based railway reservation backend built using Node.js, Express.js, PostgreSQL, Redis, Apache Kafka, and Docker. The system handles user authentication, train search, seat inventory, booking management, and payment processing through independently managed services.

## Features

- Microservices architecture for user, search, booking, inventory, and payment services.
- Centralized API Gateway with JWT authentication and request routing.
- Redis-based seat locking and unlocking to help prevent concurrent booking conflicts.
- Booking workflow with compensation logic for handling failures.
- Razorpay Test Mode integration for payment processing.
- Kafka-based asynchronous communication between services.
- Rate limiting and circuit-breaker-based fault handling.
- PostgreSQL database integration using Prisma ORM.

## Tech Stack

- **Runtime:** Node.js
- **Framework:** Express.js
- **Language:** JavaScript
- **Database:** PostgreSQL
- **ORM:** Prisma
- **Caching & Seat Locking:** Redis
- **Message Broker:** Apache Kafka
- **Search:** Elasticsearch
- **Authentication:** JWT
- **Payments:** Razorpay Test Mode
- **Containerization:** Docker, Docker Compose
- **API Testing:** Postman

## System Architecture

The application follows a microservices architecture with a centralized API Gateway.

The major services include:

1. **User Service:** Handles user registration, login, and authentication.
2. **Search Service:** Manages train search functionality.
3. **Booking Service:** Handles booking requests and coordinates booking workflows.
4. **Inventory Service:** Manages seat availability and Redis-based seat locking.
5. **Payment Service:** Handles payment order creation, verification, and refunds.

## How It Works

1. Users authenticate through the User Service.
2. Requests are routed through the centralized API Gateway.
3. Train search requests are handled by the Search Service.
4. Booking requests coordinate with the Inventory Service to lock available seats.
5. Payment processing is handled through the Payment Service using Razorpay Test Mode.
6. Kafka facilitates asynchronous communication between services.
7. Compensation logic helps handle failures during multi-service booking workflows.

## Prerequisites

- Node.js
- Docker and Docker Compose
- PostgreSQL
- Redis
- Apache Kafka
- Elasticsearch
- Razorpay Test Mode credentials

## Installation

Clone the repository:

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_DIRECTORY
```

Install dependencies in the relevant service directories.

Start the required infrastructure using Docker Compose:

```bash
docker compose up -d
```

Configure the required environment variables for individual services before starting them.

## Configuration

Each service may require its own environment configuration.

Typical configuration includes:

- PostgreSQL connection URL
- Redis connection details
- Kafka broker configuration
- JWT secret
- Elasticsearch connection details
- Razorpay Test Mode credentials

> Keep sensitive credentials in environment variables. Never commit `.env` files or API secrets to GitHub.

## Testing

Testing activities for the IRCTC Railway Reservation System are intended to be performed in a local development environment.

API testing using Postman focuses on validating individual service endpoints, authentication, request handling, booking workflows, seat inventory management, and payment-related operations.

Test scenarios are documented to evaluate expected application behaviour under valid, invalid, and failure conditions. Actual results and execution status will be updated after running the tests.

### Testing Objectives

- Verify API functionality across individual microservices.
- Validate authentication and authorization.
- Check request validation and response structures.
- Verify seat availability and booking workflows.
- Test payment-related API behaviour.
- Identify error-handling issues across service interactions.
- Validate database consistency during booking operations.

### Test Scenarios

| Module | Test Scenario | Expected Result |
|---|---|---|
| User | Register with valid details | User should be registered successfully |
| User | Login with valid credentials | Authentication should succeed |
| User | Login with incorrect password | Appropriate authentication error |
| Authentication | Access protected API without token | Request should be rejected |
| Search | Search trains with valid inputs | Matching train results should be returned |
| Search | Search with invalid inputs | Appropriate validation response |
| Inventory | Check available seats | Correct seat availability should be returned |
| Inventory | Attempt concurrent booking requests | Seat locking should help prevent conflicting reservations |
| Booking | Create booking with valid details | Booking workflow should proceed successfully |
| Booking | Attempt booking with unavailable seats | Booking should be rejected |
| Payment | Create payment order | Payment order should be generated |
| Payment | Verify payment with invalid signature | Verification should fail |
| Payment | Handle payment failure | Appropriate failure and compensation handling |
| API Gateway | Send requests exceeding rate limits | Rate limit should be enforced |

### API Testing with Postman

- Verify API endpoints using appropriate HTTP methods.
- Validate request headers, parameters, and payloads.
- Check response status codes and response structures.
- Test valid and invalid authentication tokens.
- Verify error responses and input validation.
- Test booking and payment API workflows.

### Test Execution Results

Test execution will be performed in the local development environment. Results will be updated after running each test scenario.

| Test Scenario | Actual Result | Status |
|---|---|---|
| User registration | Not executed yet | Pending |
| User login | Not executed yet | Pending |
| Invalid authentication | Not executed yet | Pending |
| Train search | Not executed yet | Pending |
| Seat availability | Not executed yet | Pending |
| Booking creation | Not executed yet | Pending |
| Payment order creation | Not executed yet | Pending |
| Payment verification | Not executed yet | Pending |

### Bug Reporting

Any defects identified during testing will be documented with:

- Bug ID
- Module name
- Bug description
- Steps to reproduce
- Expected result
- Actual result
- Severity and priority
- Screenshots or supporting evidence

### Testing Tools

- **Postman:** API request and response validation.
- **Jira:** Basic issue tracking and defect management.
- **PostgreSQL:** Database validation.
- **Redis:** Seat-locking and inventory behaviour inspection.
- **Docker:** Running and managing application services.

## Project Structure

The application is organized into independent microservices. Each service maintains its own responsibilities and configuration.

The exact directory structure may vary depending on the repository implementation.

## Deployment Status

The project has been developed and configured for local development. It has not been deployed to a production or publicly accessible environment.

Testing activities are planned for the local environment.

## Conclusion

The IRCTC Railway Reservation System demonstrates a distributed backend architecture involving authentication, train search, booking, inventory management, and payment processing.

The project also provides an opportunity to evaluate software quality through API testing, request validation, authentication checks, booking workflows, database consistency, and error-handling scenarios.
