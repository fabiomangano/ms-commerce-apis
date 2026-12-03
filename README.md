# Distribuited Commerce Apis

A distributed microservices architecture built with **Node.js, Express and MongoDB**, organized around independent business services, centralized service monitoring and an API Gateway.

The system integrates domain-specific services for inventory, shipping, user management, reporting and messaging, with HTTP-based communication, health monitoring and AWS notification services.

## Features

- Domain-oriented microservices architecture
- Independent service execution
- API Gateway and API testing interface
- HTTP-based inter-service communication
- MongoDB data persistence
- Service health monitoring through heartbeat endpoints
- AWS SNS integration
- Environment-specific configuration
- PM2 process management and deployment configuration
- React and Pug-based user interfaces

## Architecture

The system separates business responsibilities into individual services, each with its own application logic and configuration.

```text
                    API Gateway
                         │
              Service Access & Status
                         │
    ┌──────────┬─────────┼─────────┬──────────┐
    ▼          ▼         ▼         ▼          ▼
 Inventory  Shipping   Users   Reporting  Messaging
    │          │         │         │          │
    └──────────┴─────────┴─────────┴──────────┘
                         │
                      MongoDB

                Monitoring Service
                         │
                  HTTP Heartbeats
                         │
                  Business Services

                  Messaging Service
                         │
                       AWS SNS
```

The monitoring service periodically checks configured service endpoints, while the API Gateway provides a centralized interface for inspecting service availability and testing APIs.

## Microservices

| Service | Responsibility |
|---|---|
| API Gateway | Centralized service interface, status visualization and API testing |
| Inventory | Inventory data retrieval and visualization |
| Shipping | Shipping order retrieval |
| User | User data management and retrieval |
| Reporting | Business reporting |
| Messaging | Notification management and AWS SNS integration |
| Monitoring | Periodic service availability checks |
| Basic Microservice | Minimal Express-based service implementation |

## Technology Stack

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime |
| Express | HTTP services and REST endpoints |
| MongoDB | Data persistence |
| React | Interactive user interfaces |
| Pug | Server-side template rendering |
| AWS SNS | Notification delivery |
| AWS SDK | AWS service integration |
| PM2 | Process and deployment management |
| Node Config | Environment-specific configuration |
| Node.js Events | Event-based application logic |

## Project Structure

```text
.
├── APIGateway/
├── BasicMicroservice/
├── InventoryMicroservice/
├── MessagingMicroservice/
├── MonitoringMicroservice/
├── ReportingMicroservice/
├── ShippingMicroservice/
├── UserMicroservice/
├── examples/
├── ecosystem.config.js
└── LICENSE
```

Most application services follow a common structure:

```text
Microservice/
├── app.js
├── config/
│   ├── default.json
│   └── production.json
├── models/
├── static
