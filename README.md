# Counter Example for Canton

A simple increment/decrement counter contract written in Daml, deployable on a Canton localnet.

## Project Structure

```
counter-example/
├── daml/
│   ├── daml.yaml          # Daml project config
│   └── Counter.daml       # The counter contract
├── canton-config/
│   ├── devnet.conf         # Canton localnet topology (2 participants, 1 sequencer, 1 mediator)
│   └── counter-deploy.canton  # Bootstrap script to deploy the contract
└── README.md
```

## Prerequisites

- **Daml SDK** (3.3.0+) — to compile the contract
- **Canton** — to run the local network

## Steps

### 1. Build the DAR

```bash
cd daml
daml build
```

This produces `daml/.daml/dist/counter-example-1.0.0.dar`.

### 2. Run the Daml Script locally (no Canton needed)

```bash
cd daml
daml script --dar .daml/dist/counter-example-1.0.0.dar \
  --script-name Counter:counterDemo
```

### 3. Deploy on Canton localnet

Start Canton with the devnet config and bootstrap script:

```bash
canton -c canton-config/devnet.conf --bootstrap canton-config/counter-deploy.canton
```

This will:
- Start a local sequencer, mediator, and two participants
- Bootstrap the synchronizer
- Connect both participants
- Upload the Counter DAR
- Print connection details

### 4. Interact with the Counter

**Via Daml Script (against the running ledger):**

```bash
cd daml
daml script --dar .daml/dist/counter-example-1.0.0.dar \
  --script-name Counter:counterDemo \
  --ledger-host localhost --ledger-port 6011
```

**Via JSON API:**

Create a counter:
```bash
curl -X POST http://localhost:6013/v2/commands/submit-and-wait \
  -H "Content-Type: application/json" \
  -d '{
    "commands": [{
      "create": {
        "templateId": "Counter:Counter",
        "payload": { "owner": "Alice", "count": 0 }
      }
    }],
    "actAs": ["Alice"]
  }'
```

## Contract API

| Choice        | Parameters  | Description                    |
|---------------|-------------|--------------------------------|
| `Increment`   | —           | Adds 1 to the counter          |
| `Decrement`   | —           | Subtracts 1 from the counter   |
| `Reset`       | —           | Sets the counter back to 0     |
| `IncrementBy` | `amount: Int` | Adds a custom amount           |
