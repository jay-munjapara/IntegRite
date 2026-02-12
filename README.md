# IntegRite — Integration Platform (MuleSoft + Spring Boot + Kafka)

IntegRite is a cloud-native integration platform that orchestrates REST APIs using MuleSoft and Spring Boot microservices, integrates Kafka-based workflows, and persists data in PostgreSQL (AWS RDS-ready). The project includes automated testing, basic monitoring, and deployment-ready configuration.

---

## What it does
- MuleSoft Experience API orchestrates calls to Spring Boot microservices
- claims-service persists claims to PostgreSQL and publishes Kafka event `claim.created`
- workflow-service consumes event and updates workflow status
- optional Python worker stores AI-style summaries for created claims

## Architecture

**Client → MuleSoft Experience API → MuleSoft Process API → Spring Boot Microservices → PostgreSQL (RDS)**
  
**Async workflow:** Spring Boot publishes `claim.created` → Kafka → workflow-service consumes and updates status.

**Services**
- **Experience API (MuleSoft):** Single entrypoint for clients (`/api/claims`)
- **Process API (MuleSoft):** Orchestrates downstream calls and standardizes responses
- **claims-service (Spring Boot, Java):** Creates claims, stores in Postgres, publishes Kafka event
- **workflow-service (Spring Boot, Java):** Consumes Kafka event and stores workflow status

---

## Tech Stack

- **Integration:** MuleSoft Anypoint (Experience API, Process API)
- **Backend:** Java, Spring Boot, REST APIs
- **Messaging:** Kafka
- **Database:** PostgreSQL (AWS RDS compatible)
- **Infra/Dev:** Docker, Git, GitHub Actions (CI)
- **Quality/Observability:** Unit tests (JUnit), Spring Boot Actuator, structured logging

---

## Prerequisites

- Java **17**
- Maven **3.8+**
- Docker + Docker Compose
- (Optional) Anypoint Studio for MuleSoft projects

---

## Project Structure

- `infra/`  
  - Docker Compose for PostgreSQL + Kafka (local dev)

- `services/`  
  - `claims-service/` — Spring Boot service (REST + Postgres + Kafka producer)  
  - `workflow-service/` — Spring Boot service (REST + Postgres + Kafka consumer)

- `mulesoft/`  
  - `experience-api/` — MuleSoft entrypoint API (`/api/claims`)  
  - `process-api/` — MuleSoft orchestration API

- `.github/workflows/`  
  - CI pipeline for building and testing services

---

## Prerequisites

- Java 17
- Maven 3.8+
- Docker + Docker Compose
- (Optional) Anypoint Studio (to run MuleSoft projects)

---

## Run locally
1) Start infra:
```
docker compose -f infra/docker-compose.yml up -d
```

2) Start services:

```
cd services/claims-service && mvn spring-boot:run
cd services/workflow-service && mvn spring-boot:run
```

3) Create claim:

```
curl -X POST http://localhost:8081/claims \
  -H "Content-Type: application/json" \
  -d '{"policyId":"P-1001","description":"Minor accident claim"}'
```

4) Check workflow:

```
curl http://localhost:8082/workflows/<claimId>
```

## Observability
- Actuator enabled:
  - claims-service: `http://localhost:8081/actuator/health`, `http://localhost:8081/actuator/metrics`
  - workflow-service: `http://localhost:8082/actuator/health`, `http://localhost:8082/actuator/metrics`
- Logs: structured application logs for requests, DB writes, and Kafka publish/consume events
- Kafka visibility: confirm event flow by creating a claim and checking workflow-service logs + `/workflows/{claimId}`

---

## Tests
Run unit tests for each service:
```
cd services/claims-service && mvn test
cd ../workflow-service && mvn test
```

## CI/CD
- GitHub Actions runs build + unit tests for both Spring Boot services on every push and pull request.
- Workflow file: `.github/workflows/ci.yml`
- Commands executed:
  - `mvn test` for `services/claims-service`
  - `mvn test` for `services/workflow-service`

---

## Deployment Notes (AWS-ready)
- Point PostgreSQL config to **AWS RDS PostgreSQL** by updating:
  - `spring.datasource.url`
  - `spring.datasource.username`
  - `spring.datasource.password`
- Deploy options:
  - **EC2 + Docker Compose** (fastest)
  - **ECS/Fargate** (more production-like)
- Use environment variables for DB credentials and Kafka broker endpoints.

---

## Roadmap
- Add DataWeave transforms + global error handling in MuleSoft
- Add correlation IDs across MuleSoft → services → Kafka
- Add retries/backoff + DLQ pattern for Kafka consumers
- Add OAuth2/JWT security + rate limiting policies
- Add OpenAPI docs and a Postman collection


---

## Run Order (End-to-End)
1. Start infrastructure: `docker compose -f infra/docker-compose.yml up -d`  
2. Start claims-service (8081): `cd services/claims-service && mvn spring-boot:run`  
3. Start workflow-service (8082): `cd services/workflow-service && mvn spring-boot:run`  
4. (Optional) Start MuleSoft APIs in Anypoint Studio: Experience API (8090), Process API (8091)  
5. Create a claim: `curl -X POST http://localhost:8081/claims -H "Content-Type: application/json" -d '{"policyId":"P-1001","description":"Minor accident claim"}'`  
6. Verify status: `curl http://localhost:8082/workflows/<claimId>` → expected `RECEIVED`  

---
