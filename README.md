# Smart Expense Platform

Backend platform for managing shared group expenses with automated settlement optimization,
wallet-backed transactions, microservices architecture, and production-grade observability.

## Problem Statement
Managing shared expenses across groups is error-prone and often leads to manual settlements.
This platform focuses on automated balance resolution, strong backend correctness,
and scalable system design.

## Scope
### Phase 1 (Core Backend)
- Authentication & Authorization (JWT)
- API Gateway
- Group (Circle) management
- Expense tracking
- Automated settlement engine
- Wallet-backed settlement execution
- Centralized logging & monitoring

### Phase 2 (Intelligence Layer)
- AI-assisted expense categorization
- Anomaly detection
- Spending insights (Python-based service)

## Architecture (High Level)
- Microservices architecture
- API Gateway as single entry point
- Deterministic core logic (Java)
- Optional AI services (Python)

## Tech Stack
- Java 17, Spring Boot
- Spring Cloud Gateway
- Spring Security (JWT)
- PostgreSQL
- Docker
- Prometheus & Grafana
- ELK Stack
- Python (FastAPI) – Phase 2
