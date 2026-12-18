# Demo banking microservices (Parts I & II)

## Before demo
All repositories must be sibling directories. Customer and account: use feature/customer-service-crud and feature/account-service-crud. Credit, Config Server, Config Repository, Discovery and Gateway: main.
Start Docker Desktop, then from config-repository:
```powershell
docker compose up --build -d
docker compose ps
docker compose logs -f account-service credit-service
```
MongoDB in Compose is an isolated replica set, not the existing Windows MongoDB. Do not remove its volume unless intentionally resetting demo data. Startup can take minutes; Eureka registration is eventually consistent. Verify http://localhost:8761, http://localhost:8888/account-service/default and health endpoints on ports 8081/8082/8083.
Import both JSON files under postman and run the collection in sequence via Collection Runner. Results are expected statuses, not measured test outcomes.

## Quality
Run from each business service:
```powershell
mvn clean verify
mvn checkstyle:check
```
JaCoCo HTML: target/site/jacoco/index.html. Checkstyle runs in validate; generated OpenAPI sources are excluded by explicit source scope. 90% is the assignment target, not an established result. SonarQube requires a running instance and token; for a local configured instance:
```powershell
mvn clean verify sonar:sonar "-Dsonar.host.url=http://localhost:9000"
```
Set SONAR_TOKEN in your own shell; never commit it. Logback is Spring Boot's logging backend via SLF4J. Log4j2 is an alternative, not added because Part I explicitly asks for Logback.

## Sequence diagrams
### Create customer
```mermaid
sequenceDiagram
  Postman->>Gateway: POST customers
  Gateway->>Customer: REST
  Customer->>Customer: Validate request and uniqueness
  Customer->>Mongo: Insert customer
  Customer-->>Postman: 201 via gateway
```
### Open VIP account
```mermaid
sequenceDiagram
  Postman->>Gateway: POST accounts VIP
  Gateway->>Account: REST
  Account->>Customer: GET customer
  Account->>Mongo: Read account product rules
  Account->>Credit: GET cards by customer
  Credit-->>Account: Active card
  Account->>Mongo: Transaction: account and opening ledger
  Account-->>Postman: 201 via gateway
```
### Credit purchase
```mermaid
sequenceDiagram
  Postman->>Gateway: POST credit-cards/id/purchases
  Gateway->>Credit: REST
  Credit->>Mongo: Read aggregate
  Credit->>Credit: Validate balance and limit
  Credit->>Mongo: Versioned save with movement
  Credit-->>Postman: 200 via gateway
```
## Known gaps
Not yet compiled/runtime verified in assistant environment. Build/test each service locally. VIP monthly average enforcement and maintenance collection, debit cards (Part III but mentioned by Part II report), 90% coverage, live SonarQube, complete report requirements and concurrency/idempotency hardening remain. Reports are preliminary movement summaries, not final banking statements. Credit loans omit repayment schedules/interest; personal loan IDs are unique including closed loans. Redis and RxJava-specific controllers are Part III.
