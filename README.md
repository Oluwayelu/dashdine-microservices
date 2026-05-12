# DashDine Microservices

DashDine is a modular food delivery microservices project built with NestJS. The codebase currently includes three service modules:

- `order-service` – handles order intake, validation, and message orchestration.
- `kitchen-service` – simulates kitchen processing and order preparation workflows.
- `rider-service` – manages delivery assignment, rider status, and delivery updates.

## Architecture

The microservices are designed to communicate through asynchronous messaging. Each service is a standalone NestJS application, and they can be started independently.

Key patterns:

- **NestJS** for server-side structure and application modules
- **Microservice-ready design** using `@nestjs/microservices`
- **RabbitMQ-compatible libraries** via `amqplib` and `amqp-connection-manager`
- **Drizzle ORM** and Neon database support in selected services
- **dotenv** for environment configuration

## Repository structure

```
/README.md
/kitchen-service
/order-service
/rider-service
```

Each service contains:

- `src/` – NestJS source files
- `test/` – e2e test configuration
- `package.json` – scripts and dependencies
- `README.md` – service-specific documentation

## Prerequisites

- Node.js 20+ (or compatible with NestJS 11 and TypeScript 5+)
- npm
- RabbitMQ or a compatible AMQP broker for message transport
- Optional: Neon database or other supported database if using Drizzle ORM

## Setup

From the repository root, install dependencies for each service:

```bash
cd kitchen-service && npm install
cd ../order-service && npm install
cd ../rider-service && npm install
```

## Environment configuration

Each service supports environment variables through `dotenv`. Recommended variables include:

- `PORT` – HTTP port for the service
- `RABBITMQ_URL` – RabbitMQ connection string
- `DB_URL` or `DATABASE_URL` – database connection string for services that use Drizzle
- `NODE_ENV` – runtime environment

Create a `.env` file inside each service directory to store these values.

## Running services

### Start services individually

```bash
cd kitchen-service && npm run start:dev
cd order-service && npm run start:dev
cd rider-service && npm run start:dev
```

### Production run

```bash
cd kitchen-service && npm run build && npm run start:prod
```

Repeat for `order-service` and `rider-service`.

## Database and migrations

The `kitchen-service` and `rider-service` include Drizzle ORM migration commands.

```bash
npm run db:generate
npm run db:migrate
```

Run these commands in the service folder where you have set the database connection variables.

## Testing

Each service supports Jest tests and e2e tests.

```bash
npm run test
npm run test:e2e
npm run test:cov
```

## Contributing

- Follow the NestJS style and folder conventions
- Keep service responsibilities isolated
- Use environment variables for configuration
- Validate message contracts carefully when updating microservice communication

## Notes

This project is structured as a microservices starter for DashDine. The service readmes contain more specific details for each module, including startup commands and usage notes.
