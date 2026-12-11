[README.md](https://github.com/user-attachments/files/36219165/README.md)
# Midas Core — Event-Driven Transaction Processing System

![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2.5-6DB33F?logo=springboot&logoColor=white)
![Kafka](https://img.shields.io/badge/Apache%20Kafka-Event%20Streaming-231F20?logo=apachekafka)
![H2](https://img.shields.io/badge/Database-H2-blue)
![Maven](https://img.shields.io/badge/Build-Maven-C71A36?logo=apachemaven)

## Overview

Midas Core is an event-driven financial transaction processing backend developed as part of the **JPMorgan Chase Advanced Software Engineering Job Simulation on Forage**.

The application consumes transaction events from Apache Kafka, validates sender and recipient accounts, checks available funds, integrates with an external incentive service, updates account balances, and stores transaction records using Spring Data JPA and H2. A REST endpoint exposes the current balance of an account.

This educational project demonstrates asynchronous event processing, relational data modeling, database transaction management, and REST API integration in a financial services scenario. It is not a production banking system or an official JPMorgan Chase service.

## Features

- **Event-driven processing:** consumes transaction messages from the `transactions-topic` Kafka topic.
- **Transaction validation:** checks that the sender and recipient exist and that the sender has sufficient funds.
- **Incentive integration:** calls an external REST API using `RestTemplate` to calculate a recipient reward.
- **Atomic database updates:** uses Spring's `@Transactional` annotation to group balance updates and transaction persistence into a single database transaction.
- **Transaction history:** stores the sender, recipient, transfer amount, and incentive in a relational database.
- **Balance API:** retrieves an account's current balance through an HTTP GET endpoint.
- **Integration test scenarios:** includes Kafka-based simulation tasks, sample transaction data, and balance verification utilities.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 17 | Application language |
| Spring Boot 3.2.5 | Backend framework |
| Spring Web | REST endpoint and HTTP client |
| Apache Kafka / Spring Kafka 3.1.4 | Asynchronous transaction ingestion |
| Spring Data JPA / Hibernate | ORM and database persistence |
| H2 2.2.224 | In-memory relational database |
| Maven | Dependency management and build |
| JUnit 5 / Spring Boot Test / Embedded Kafka | Integration test scenarios |
| Testcontainers Kafka 1.19.1 | Declared test dependency |

## System Architecture

```mermaid
flowchart TD
    P[Transaction Producer] --> K[Apache Kafka: transactions-topic]
    K --> C[KafkaConsumer]
    C --> U[UserRepository: load accounts]
    U --> V{Accounts exist and funds sufficient?}
    V -- No --> R[Ignore invalid transaction]
    V -- Yes --> I[RestTemplate: POST /incentive]
    I --> S[External Incentive API]
    S --> B[Calculate updated balances]
    B --> T[Save transaction and both accounts]
    T --> D[(H2 Database)]
    A[API Client] --> BC[BalanceController: GET /balance]
    BC --> UR[UserRepository]
    UR --> D
```

## Transaction Processing Flow

1. A producer publishes a transaction event to the Kafka topic.
2. `KafkaConsumer.listen()` receives the event as a `Transaction` object.
3. `UserRepository` loads the sender and recipient from the database.
4. If either account is missing or the sender has insufficient funds, processing returns without applying balance changes.
5. The consumer sends the transaction to `http://localhost:8080/incentive` using `RestTemplate`.
6. The transfer amount is deducted from the sender and the transfer amount plus incentive is credited to the recipient.
7. A `TransactionRecord` and the updated account balances are saved within the database transaction.
8. Clients can retrieve the resulting balance through the balance endpoint.

### Example transaction

Incoming Kafka event:

```json
{
  "senderId": 1,
  "recipientId": 2,
  "amount": 100.0
}
```

Assuming both users exist and the incentive service returns the following illustrative response:

```json
{
  "amount": 5.0
}
```

| Account | Initial balance | Change | Final balance |
| --- | ---: | ---: | ---: |
| Sender | 500.00 | -100.00 | 400.00 |
| Recipient | 200.00 | +105.00 | 305.00 |

The extra 5.00 is an incentive credited to the recipient; it is not deducted from the sender. The current implementation does not track a separate incentive funding account.

### Transaction management

The Kafka listener is annotated with `@Transactional`. The transaction record and user balance changes are grouped into one database transaction. If an unchecked exception causes the transaction to roll back, its database changes are not committed.

This provides database-level atomicity, but does not by itself guarantee exactly-once Kafka processing, concurrency-safe balance updates, or atomicity across the external HTTP service.

## Database Design

```mermaid
erDiagram
    USERS ||--o{ TRANSACTION_RECORDS : sends
    USERS ||--o{ TRANSACTION_RECORDS : receives
    USERS {
        Long id PK
        String username UK
        float balance
    }
    TRANSACTION_RECORDS {
        Long id PK
        Long sender_id FK
        Long recipient_id FK
        float amount
        float incentive
    }
```

| Entity | Table | Description |
| --- | --- | --- |
| `UserRecord` | `users` | Stores generated user ID, unique username, and balance. |
| `TransactionRecord` | `transaction_records` | Stores generated transaction ID, sender and recipient foreign keys, amount, and incentive. |

Each transaction references two user roles (sender and recipient) through `@ManyToOne` associations. Each user can have multiple sent and received transactions.

## API Documentation

**Base URL:** `http://localhost:33400`

### Retrieve account balance

| Method | Endpoint | Query parameter |
| --- | --- | --- |
| GET | `/balance` | `userId` (required, Long) |

Example request:

```bash
curl "http://localhost:33400/balance?userId=1"
```

Example response for an account with a balance of 400:

```json
{
  "amount": 400.0
}
```

For an unknown user ID, the current controller returns HTTP 200 with `{"amount": 0.0}`.

### External incentive service

| Method | URL | Purpose |
| --- | --- | --- |
| POST | `http://localhost:8080/incentive` | Calculate an incentive for a transaction |

The transaction object is sent as the request body. The response is mapped to an `Incentive` object containing `amount`. A null response body is treated as a zero incentive; HTTP or connection failures are not explicitly handled by the listener.

Transactions are submitted via Kafka, not through a public POST transaction endpoint in Midas Core.

## Project Structure

```text
forage-midas/
├── application.yml
├── pom.xml
├── mvnw
├── mvnw.cmd
├── services/
│   └── transaction-incentive-api.jar
├── src/
│   ├── main/java/com/jpmc/midascore/
│   │   ├── MidasCoreApplication.java
│   │   ├── component/
│   │   │   ├── DatabaseConduit.java
│   │   │   └── KafkaConsumer.java
│   │   ├── config/
│   │   │   └── AppConfig.java
│   │   ├── controller/
│   │   │   └── BalanceController.java
│   │   ├── entity/
│   │   │   ├── TransactionRecord.java
│   │   │   └── UserRecord.java
│   │   ├── foundation/
│   │   │   ├── Balance.java
│   │   │   ├── Incentive.java
│   │   │   └── Transaction.java
│   │   └── repository/
│   │       ├── TransactionRepository.java
│   │       └── UserRepository.java
│   └── test/
│       ├── java/com/jpmc/midascore/
│       │   ├── TaskOneTests.java ... TaskFiveTests.java
│       │   └── Test helpers and Kafka configuration
│       └── resources/test_data/
└── README.md
```

## Getting Started

### Prerequisites

- JDK 17 (or a compatible JDK)
- Git
- A running Apache Kafka broker for standalone use (typically `localhost:9092`)
- Maven (optional when using the included Maven Wrapper)

### 1. Clone the repository

```bash
git clone --branch flow https://github.com/kartik9433/forage-midas.git
cd forage-midas
```

### 2. Start the incentive API

Open a separate terminal from the project root:

```bash
java -jar services/transaction-incentive-api.jar
```

The consumer expects this service to be available on port `8080`.

### 3. Start Kafka

Start a local Kafka broker using your Kafka installation and create the topic:

```bash
kafka-topics.sh --bootstrap-server localhost:9092 --create --if-not-exists --topic transactions-topic --partitions 1 --replication-factor 1
```

On Windows with a native Kafka distribution, use the corresponding `bin\windows\kafka-topics.bat` command. The repository does not include a Kafka Docker Compose configuration.

### 4. Start Midas Core

On Windows PowerShell:

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux/macOS:

```bash
./mvnw spring-boot:run
```

The application is configured to run on **port 33400**.

### 5. Inspect the H2 database

Visit `http://localhost:33400/h2-console` and enter:

| Setting | Value |
| --- | --- |
| JDBC URL | `jdbc:h2:mem:midasdb;DB_CLOSE_DELAY=-1` |
| Username | `sa` |
| Password | (empty) |

The standalone application does not automatically populate test users. For a local demonstration, create sample accounts in the H2 console after Hibernate creates the schema:

```sql
INSERT INTO users (username, balance) VALUES ('alice', 500.0);
INSERT INTO users (username, balance) VALUES ('bob', 200.0);
SELECT * FROM users;
```

Use the generated IDs in your Kafka events. A Spring Kafka producer using `JsonSerializer` can send `Transaction` objects with type information; plain JSON producers need the consumer's default value type configured as `com.jpmc.midascore.foundation.Transaction` (or equivalent type mapping).

> H2 is configured as an in-memory database, so data is lost when the JVM stops. The console is intended for local development only.

## Configuration

The root `application.yml` contains the application settings:

| Setting | Value |
| --- | --- |
| Application port | `33400` |
| Kafka topic | `transactions-topic` |
| Kafka consumer group | `midas-core-group` |
| Kafka offset reset | `earliest` |
| Kafka broker | Spring Boot default (`localhost:9092`); override `spring.kafka.bootstrap-servers` as needed |
| Hibernate schema mode | `update` |
| H2 console | Enabled |
| Incentive service URL | Hardcoded in `KafkaConsumer` as `http://localhost:8080/incentive` |

Run the application from the repository root so Spring Boot can load the external `application.yml`.

## Testing

The repository includes five task-oriented verification classes from the simulation:

| Test class | Focus |
| --- | --- |
| `TaskOneTests` | Application startup |
| `TaskTwoTests` | Kafka transaction ingestion |
| `TaskThreeTests` | Transaction processing and balance inspection |
| `TaskFourTests` | Incentive integration and balance verification |
| `TaskFiveTests` | REST balance queries after transaction processing |

The Kafka integration scenarios use `@EmbeddedKafka` and sample transaction files. Start the incentive service before running scenarios that process valid transfers. Stop any standalone Kafka broker or application using ports `9092` or `33400` before starting the tests.

Run the Task Five scenario independently:

```powershell
.\mvnw.cmd "-Dtest=TaskFiveTests" test
```

Linux/macOS:

```bash
./mvnw -Dtest=TaskFiveTests test
```

**Test notes:** Task Two and Task Three intentionally contain infinite wait loops for debugger inspection and must be stopped manually. Task One does not declare an embedded broker, although the shared test producer configuration expects one; it may require additional test configuration. These are simulation verification scripts rather than a complete assertion-based automated test suite.

## Future Improvements

- Use `BigDecimal` rather than `float` for precise monetary calculations.
- Reject non-positive or non-finite transfer amounts and define self-transfer rules.
- Add optimistic or pessimistic locking to prevent concurrent lost updates.
- Introduce unique event IDs and idempotent processing to prevent duplicate transfers.
- Add retry policies, dead-letter topics, and configurable HTTP timeouts for external API failures.
- Replace H2 with PostgreSQL or MySQL for persistent storage.
- Externalize service URLs and restrict Kafka trusted deserialization packages.
- Secure the balance endpoint using authentication and authorization; disable the H2 console outside development.
- Add automated assertions, concurrency tests, Docker Compose, and CI pipelines.

## Learning Outcomes

- Event-driven architecture and Kafka consumer groups
- Database transaction boundaries and ACID fundamentals
- JPA entity relationships and relational persistence
- REST API development and external service integration
- Financial transaction validation and balance calculations
- Integration testing with Embedded Kafka

## Author & Acknowledgment

**Kartik** — [GitHub](https://github.com/kartik9433)

Built as part of the JPMorgan Chase Advanced Software Engineering Job Simulation on Forage, using the program's Midas starter repository and supplied incentive service. The project is intended for educational and portfolio purposes.
