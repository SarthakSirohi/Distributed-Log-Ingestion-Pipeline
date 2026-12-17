# Distributed Logging System

An event-driven logging pipeline built with Node.js, Apache Kafka, and MongoDB. Services publish structured logs to Kafka, a consumer validates and stores them in MongoDB, and a REST API lets you search them.

```text
Log creators -> Kafka topic `logs` -> Kafka consumer -> MongoDB
                                  \-> invalid messages -> `logs.DLQ`

API client -> Express logging API -> MongoDB queries
```

## Features

- **Asynchronous ingestion:** idempotent Kafka producers (`acks=all`) publish logs to a 3-partition topic, keyed by request ID.
- **Request tracing:** an `X-Request-ID` correlation ID is passed between services and stored with every log.
- **Validation and DLQ:** malformed or invalid events go to `logs.DLQ` with their source topic, partition, and offset.
- **Query API:** filter by level, service, request ID, and time range, with case-insensitive text search and paginated results.
- **One-command setup:** Docker Compose runs Kafka (KRaft), MongoDB, and all services with health checks and ordered startup.

## Tech stack

Node.js, Express.js, Apache Kafka (KafkaJS), MongoDB (Mongoose), Docker Compose, Mocha/Chai/Supertest, k6

## Quick start

```bash
docker compose up -d --build
docker compose ps
```

| Service | URL |
|---|---|
| Logging API | http://localhost:8000 |
| Log creator 1 | http://localhost:3001 |
| Log creator 2 | http://localhost:3002 |

```bash
curl http://localhost:3001/current_time
curl "http://localhost:8000/logs?level=ERROR&limit=20"
```

## Testing

```bash
npm install
npm test          # API integration tests; needs MongoDB at 127.0.0.1:27017 or MONGODB_TEST_URI
npm run loadtest  # k6 load test against the running stack
```

## Load test results

k6 ramped up to 75 virtual users over 2m15s against `GET /current_time`. Each request publishes a log to Kafka and waits for the acknowledgement.

| Metric | Result | Threshold |
|---|---|---|
| Requests | 71,483 | - |
| Throughput | ~530 req/s | - |
| p95 latency | 121 ms | < 1000 ms |
| Median latency | 57 ms | - |
| Error rate | 0.00% | < 1% |

Results come from a single-broker Docker setup on a local machine and will vary with hardware.

## Documentation

- [Architecture](documentation/ARCHITECTURE.md)
- [API reference](documentation/API.md)
- [Operations and troubleshooting](documentation/OPERATIONS.md)
