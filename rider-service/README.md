# Rider Service

The `rider-service` powers delivery and rider coordination for DashDine. It is responsible for:

- receiving delivery assignment requests
- dispatching available riders
- updating delivery progress
- handling rider status events

This service is built with NestJS and includes optional Drizzle ORM support for rider state persistence.

## What this service does

- Listens for delivery-ready events from the kitchen/order pipeline
- Matches orders to riders
- Tracks delivery progress and status changes
- Can emit delivery completion or failure events

## Key dependencies

- `@nestjs/common`, `@nestjs/core`, `@nestjs/platform-express`
- `@nestjs/microservices`
- `amqplib`, `amqp-connection-manager`
- `dotenv`
- `drizzle-orm`
- `@neondatabase/serverless`

## Setup

Install dependencies:

```bash
cd rider-service
npm install
```

Create a `.env` file and define values such as:

```text
PORT=3002
RABBITMQ_URL=amqp://guest:guest@localhost:5672
DATABASE_URL=postgresql://user:pass@host:5432/dbname
```

## Scripts

- `npm run start` - start app normally
- `npm run start:dev` - start app in watch mode
- `npm run start:prod` - run compiled production code
- `npm run build` - compile TypeScript
- `npm run lint` - run ESLint with auto-fix
- `npm run test` - run Jest unit tests
- `npm run test:e2e` - run e2e tests
- `npm run db:generate` - generate Drizzle migration files
- `npm run db:migrate` - apply Drizzle migrations

## Run locally

```bash
npm run start:dev
```

## Extending the service

- Add rider assignment and tracking endpoints
- Integrate with real-time socket updates or webhook notifications
- Persist rider status, current location, and active deliveries
- Emit `delivery.started` and `delivery.completed` events for end-to-end visibility

## Testing

```bash
npm run test
npm run test:e2e
npm run test:cov
```
