# LemonStand

[![Download Source](https://img.shields.io/badge/Download_Source-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/lemon-stand/archive/refs/heads/master.zip)

[![License](https://img.shields.io/github/license/simon-hirst/lemon-stand)](LICENSE)
[![Stars](https://img.shields.io/github/stars/simon-hirst/lemon-stand)](https://github.com/simon-hirst/lemon-stand/stargazers)
[![Node.js](https://img.shields.io/badge/Node.js-20%2B-339933?logo=nodedotjs&logoColor=white)](https://nodejs.org/)
[![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)](https://docs.docker.com/compose/)
[![Status](https://img.shields.io/badge/Status-Proof_of_concept-lightgrey)](https://github.com/simon-hirst/lemon-stand)

**A proof-of-concept B2B e-commerce backend built around microservices.**

LemonStand separates authentication, products, orders, payments and email into independently structured Node.js services. It demonstrates HTTP and AMQP communication, database persistence, caching, event-driven processing and infrastructure configuration.

This is a development and architecture demonstration, not an audited production store. No hosted service or packaged application release is provided.

## Features

- Express-based API gateway and service routing.
- JWT authentication and user management.
- Product catalogue, categories and inventory with Redis caching.
- Order processing and RabbitMQ events.
- Stripe payment integration and webhook handling.
- Transactional email worker using Nodemailer.
- Service discovery and health checks through a separate registry component.
- Prometheus-style metrics and service tests.
- Docker Compose and example Kubernetes manifests.

## Architecture

| Service | Intended port | Responsibility |
| --- | ---: | --- |
| API gateway | 3000 | HTTP routing and public API surface |
| Authentication | 3001 | Registration, login and user management |
| Products | 3002 | Catalogue, inventory and categories |
| Orders | 3003 | Order processing and events |
| Payments | 3004 | Payment intents and webhook processing |
| Email | 3005 | Transactional email worker |
| Service registry | 3006 | Health checks and service discovery |

MongoDB provides persistence, Redis provides caching, and RabbitMQ carries asynchronous messages. The repository also contains a monolith example under `packages/monolith/`.

The current Compose file includes the gateway, five business services and supporting infrastructure; the standalone registry exists in source but is not a service in that Compose file. The architecture table describes the intended service layout, not a promise that all ports are published by Compose.

## Technology stack

| Area | Technologies |
| --- | --- |
| Backend | Node.js 20, Express, npm workspaces |
| Data | MongoDB, Mongoose, Redis |
| Messaging | RabbitMQ / AMQP |
| Authentication | JWT, bcrypt |
| Payments | Stripe |
| Email | Nodemailer |
| Infrastructure | Docker, Docker Compose, Kubernetes examples |
| Tests | Jest, Supertest |

## Getting started

### Requirements

- Node.js 20 or later and npm with workspace support.
- Docker and Docker Compose, or local MongoDB, Redis and RabbitMQ services.
- Development-only credentials for external integrations when needed.

```bash
git clone https://github.com/simon-hirst/lemon-stand.git
cd lemon-stand
npm ci
```

Review `docker-compose.yml`, `.env.docker` and the individual service READMEs and configuration before starting. Use your own local values, never production credentials; treat checked-in configuration and Kubernetes secret examples as untrusted placeholders until reviewed.

### Run infrastructure locally

```bash
docker compose up -d mongo redis rabbitmq
```

To develop an individual service:

```bash
cd packages/auth-service
npm run dev
```

### Run the Compose stack

From the repository root:

```bash
docker compose up --build
```

The gateway is configured on port 3000. Example request (after the relevant services are healthy):

```bash
curl http://localhost:3000/api/v1/products/products
```

Inspect logs with `docker compose logs` and shut down with `docker compose down`. Do not expose this development stack to the public internet without reviewing authentication, secrets, networking, TLS and payment/webhook handling.

### Testing

```bash
npm test
```

Tests may need local infrastructure and service-specific configuration. Check the service-level README and test fixtures if a suite fails.

## Deployment and observability

The `k8s/` directory contains example deployment manifests, configurations and a deployment script. They are a starting point, not a hardened production setup. Review image references, secrets, permissions, networking, persistence and resource limits before using them.

Service health and metrics endpoints are implemented in the service code; exact availability depends on the service and configuration.

## Project structure

```text
lemon-stand/
├── packages/
│   ├── api-gateway/
│   ├── auth-service/
│   ├── products-service/
│   ├── orders-service/
│   ├── payments-service/
│   ├── email-service/
│   ├── service-registry/
│   └── monolith/
├── k8s/
├── docker-compose.yml
├── package.json
├── package-lock.json
└── README.md
```

## Project status

Proof of concept. No production readiness, successful deployment or current test pass is asserted by this documentation. There are no published GitHub Releases; use the source download or clone the repository.

## Acknowledgements

Built using Node.js, Express, MongoDB, Redis, RabbitMQ, Stripe, Docker and the open-source Node.js ecosystem.

## Contributing

Contributions, bug reports and feature suggestions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidance and [SECURITY.md](SECURITY.md) for private security reporting.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for recorded changes.

## Licence

LemonStand is distributed under the [MIT Licence](LICENSE). Third-party dependencies remain subject to their own licences.

---

**If you find LemonStand useful, consider giving the repository a star!**

[![Star on GitHub](https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/lemon-stand)
[![Report a Bug](https://img.shields.io/badge/Report_a_Bug-red?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/lemon-stand/issues/new)
[![Download](https://img.shields.io/badge/Download-0078D4?style=for-the-badge&logo=github&logoColor=white)](https://github.com/simon-hirst/lemon-stand/archive/refs/heads/master.zip)
