# Money Transfer Project (Temporal + TypeScript)

A Temporal workflow application that simulates a money transfer process between bank accounts, including retry policies, compensation (refund), and failure handling.

## Overview

This project models a transfer flow with three activities:

1. `withdraw` from source account
2. `deposit` to target account
3. `refund` source account if deposit fails

The workflow is orchestrated by Temporal, and activity execution is handled by a worker.

## Tech Stack

- TypeScript
- Temporal SDK (`@temporalio/*`)
- Node.js
- Mocha (tests)

## Project Structure

```text
Money-Transfer-Project/
	src/
		workflows.ts
		activities.ts
		banking-client.ts
		worker.ts
		client.ts
		shared.ts
		mocha/
			workflows.test.ts
			activities.test.ts
	package.json
	tsconfig.json
	README.md
```

## Workflow Behavior

Workflow: `moneyTransfer(details)` in `src/workflows.ts`

- Uses `proxyActivities` with retry policy:
	- initial interval: 1 second
	- max interval: 1 minute
	- backoff coefficient: 2
	- max attempts: 500
	- non-retryable errors:
		- `InvalidAccountError`
		- `InsufficientFundsError`
- If `withdraw` fails: workflow fails
- If `deposit` fails: workflow attempts `refund`
	- if refund succeeds: workflow fails with compensated error message
	- if refund fails: workflow fails with unrecoverable message

## Prerequisites

- Node.js 18+
- Local Temporal Server running

Temporal quick start:

- https://docs.temporal.io/server/quick-install

## Installation

```bash
npm install
```

## Run the Application

### 1. Start the worker

```bash
npm run worker
```

### 2. Start the client (new terminal)

```bash
npm run client
```

Expected output includes:

```text
Started Workflow pay-invoice-801 with RunID <run-id>
Transfer complete (transaction IDs: Wxxxxxxxxxx, Dxxxxxxxxxx)
```

## Available Scripts

- `npm run worker` - start Temporal worker
- `npm run worker.watch` - start worker with nodemon
- `npm run client` - start workflow client
- `npm run build` - compile TypeScript
- `npm run lint` - lint source files
- `npm run format` - format project with Prettier
- `npm run test` - run Mocha test suite

## Test Coverage

Tests are in `src/mocha`:

- `activities.test.ts`
	- validates withdraw/deposit/refund behavior and transaction ID format
- `workflows.test.ts`
	- validates success flow
	- validates workflow failure on invalid source/target account
	- validates workflow failure on insufficient funds scenario

Run tests:

```bash
npm run test
```

## Configuration

Shared constants in `src/shared.ts`:

- Namespace: `default`
- Task queue: `money-transfer`

Client sample payload in `src/client.ts`:

- Amount: `400`
- Source account: `85-150`
- Target account: `43-812`
- Reference ID: `12345`

## Notes

- `src/banking-client.ts` uses an in-memory mock bank service for demo/testing.
- The project demonstrates Temporal orchestration patterns rather than real banking integration.

## Author

Suprit Raj
