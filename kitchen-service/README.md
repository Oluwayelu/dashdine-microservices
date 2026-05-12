# Kitchen Service

The `kitchen-service` is one of the core DashDine microservices. It is responsible for:

- receiving order preparation requests
- simulating kitchen processing and status updates
- managing kitchen-specific data and workflow
- exposing a health or readiness endpoint for monitoring

This service is built with NestJS and is prepared to run with a local or cloud-backed AMQP broker.

## What this service does

- Accepts incoming messages or API calls that represent new food orders
- Simulates the process of preparing orders in the kitchen
- Can be extended to emit order-ready events for other services like `rider-service`
- Supports Drizzle ORM migration commands for database-backed operations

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
cd kitchen-service
npm install
```

Create a `.env` file and define values such as:

```text
PORT=3001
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

## Database and migrations

If this service persists kitchen state or inventory, use Drizzle migration commands:

```bash
npm run db:generate
npm run db:migrate
```

## Extending the service

- Add additional controllers for kitchen order APIs
- Add message handlers for `order.created` and `order.ready` events
- Add persistence for menu items, ingredients, or prep queues

## Testing

```bash
npm run test
npm run test:e2e
npm run test:cov
```
