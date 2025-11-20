# Order Execution Engine

A backend order execution engine for DEX trading on Solana (simulated), featuring routing, queuing, and real-time status updates.

## Features
- **Market Order Execution**: Processes immediate swaps at best available price.
- **DEX Routing**: Compares quotes from Raydium and Meteora (Mocked).
- **Concurrent Processing**: Handles high throughput using BullMQ (Redis).
- **Real-time Updates**: WebSocket status streaming.
- **Persistence**: Postgres (Prisma) for history, Redis (Upstash) for active state.

## Architecture
- **Server**: Node.js + Fastify.
- **Queue**: BullMQ + IORedis (Standard TCP connection).
- **DB**: PostgreSQL (NeonDB) + Prisma.
- **Cache**: Upstash Redis (HTTP) for simple state access.
- **WS**: Websocket for order status push.

## Design Decisions
1.  **Order Type**: **Market Order** was chosen because it's the fundamental building block of trading. It requires immediate execution and robust routing logic, which is the core of this challenge.
    *   *Extension*: To support **Limit Orders**, we would add a cron job or price listener that triggers the execution flow only when the target price is met. **Sniper Orders** would listen for on-chain "Liquidity Added" events before triggering.
2.  **Queue System**: Used BullMQ to handle concurrency and retries. This ensures that spikes in traffic don't crash the server and failed transactions can be retried automatically.
3.  **Dual Redis Clients**: Used `ioredis` for BullMQ (requires persistent connection) and `@upstash/redis` (HTTP) for simple state storage, demonstrating flexibility with serverless-friendly tools.

## Setup

### Prerequisites
- Node.js
- PostgreSQL Database (e.g., NeonDB)
- Redis Instance (e.g., Upstash)

### Environment Variables
Create a `.env` file:
```bash
DATABASE_URL="postgresql://user:pass@host:5432/db"
REDIS_URL="redis://host:6379"
UPSTASH_REDIS_REST_URL="https://..."
UPSTASH_REDIS_REST_TOKEN="..."
PORT=3000
```

### Installation
```bash
npm install
npx prisma generate
npx prisma migrate dev
```

## Running the App

### Start Server
```bash
npm run build
npm start
```
Or for dev:
```bash
npx ts-node src/index.ts
```

### Run Tests
```bash
npm test
```

## API Endpoints
api/orders/execute

### POST /api/orders/execute
Execute an order.
Body:
```json
{
  "tokenIn": "SOL",
  "tokenOut": "USDC",
  "amount": 1.5,
  "type": "MARKET"
}
```
Returns: `{ "orderId": "uuid" }`

### WebSocket /ws/orders/:orderId
Connect to stream updates.
Messages:
- `{ "status": "PENDING" }`
- `{ "status": "ROUTING" }`
- `{ "status": "CONFIRMED", "txHash": "..." }`

