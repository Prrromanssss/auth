# auth

A user service with gRPC and HTTP APIs.

See also: [chat-server](https://github.com/Prrromanssss/chat-server).

**Stack:** Go, gRPC, grpc-gateway, PostgreSQL, Redis, Kafka, Swagger, Docker, GitHub Actions

## How it works

```mermaid
flowchart LR
    C[Client] -->|gRPC| S[auth]
    C -->|HTTP| G[grpc-gateway] --> S
    K["Kafka: User-Creation"] --> S
    S --> R[(Redis)]
    S --> P[(PostgreSQL)]
```

- Reads go to Redis first and fall back to PostgreSQL.
- If Redis fails, the error is logged and the request still succeeds.
- Calls that reach PostgreSQL are written to a log table in the same transaction.
- Users can also be created from a Kafka topic.

## API

Described in [`user.proto`](app/api/user_v1/user.proto), requests are validated with protoc-gen-validate.

| gRPC | HTTP | What it does |
| --- | --- | --- |
| `Create` | `POST /user/v1/create` | Create a user |
| `Get` | `GET /user/v1` | Get a user by id |
| `Update` | `PATCH /user/v1` | Change name or role |
| `Delete` | `DELETE /user/v1` | Delete a user |

| Port | Server |
| --- | --- |
| 50052 | gRPC |
| 8080 | HTTP |
| 8090 | Swagger UI |

## Layout

```
app/
├── api/user_v1/     proto contract
├── cmd/             entry point
├── config/
└── internal/
    ├── api/grpc/    handlers
    ├── service/     business logic, transactions, Kafka consumer
    ├── repository/  PostgreSQL queries
    ├── cache/       Redis
    └── app/         dependency wiring
build/               Dockerfiles and docker-compose
migrations/          goose migrations
```

Shared code for the database, cache, Kafka and shutdown lives in [platform_common](https://github.com/Prrromanssss/platform_common).

## Development

```
make install-deps    # linter, protoc plugins, goose
make vendor-proto    # third-party proto files
make generate        # code from proto and Swagger
make test-coverage   # tests with a coverage report
make lint
```
