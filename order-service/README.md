# Order Service

The `order-service` is the entry point for DashDine order management. It is responsible for:

- accepting order creation requests
- validating order payloads
- producing order-related messages for downstream services
- exposing a simple health endpoint

This service is built with NestJS and can be extended to integrate with a frontend, API gateway, or message broker.

## What this service does

- Accepts new orders from clients
- Validates order payloads inside NestJS controllers/services
- Emits messages to the kitchen and rider services using AMQP
- Returns order confirmation or failure responses

## Key dependencies

- `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`
- `@nestjs/microservices`
- `amqplib`, `amqp-connection-manager`
- `reflect-metadata`
- `rxjs`

## Setup

Install dependencies:

```bash
cd order-service
npm install
```

Create a `.env` file and define values such as:

```text
PORT=3000
RABBITMQ_URL=amqp://guest:guest@localhost:5672
NODE_ENV=development
```

## Scripts

- `npm run start` - start app normally
- `npm run start:dev` - start app in watch mode
- `npm run start:prod` - run compiled production code
- `npm run build` - compile TypeScript
- `npm run lint` - run ESLint with auto-fix
- `npm run test` - run Jest unit tests
- `npm run test:e2e` - run e2e tests

## Run locally

```bash
npm run start:dev
```

## Common endpoints

This service currently exposes a default root endpoint and can be extended with order-specific routes.

## Extending the service

- Add order creation and retrieval controllers
- Add message publishing logic for `order.created`
- Add request validation and error handling
- Add persistence or caching for order history

## Testing

```bash
npm run test
npm run test:e2e
npm run test:cov
```
