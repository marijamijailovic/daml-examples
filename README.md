# Counter Example for Canton

A simple increment/decrement counter contract written in Daml, deployable on a Canton localnet.

## Project Structure

```
daml-examples/
├── daml/
│   ├── daml.yaml              # Daml project config (SDK 2.10.4)
│   └── Counter.daml           # The counter contract + demo script
├── canton-config/
│   ├── devnet.conf            # Canton localnet topology (2 participants, 1 domain)
│   └── counter-deploy.canton  # Bootstrap script to deploy the contract
└── README.md
```

## Prerequisites

- **Daml SDK 2.10.4** — to compile the contract and run scripts
- **Canton Open Source 2.10.4** — to run the local network
- **Java 17+** — required by Canton

## Install

### Daml SDK

```bash
curl -sSL https://get.daml.com/ | sh
daml install 2.10.4
```

### Canton

Download from the `digital-asset/daml` GitHub releases (not `digital-asset/canton`):

```bash
curl -L -o canton-open-source.tar.gz \
  https://github.com/digital-asset/daml/releases/download/v2.10.4/canton-open-source-2.10.4.tar.gz

tar -xzf canton-open-source.tar.gz
export PATH="$PWD/canton-open-source-2.10.4/bin:$PATH"
canton --version
```

## Steps

### 1. Build the DAR

```bash
cd daml
daml build
```

This produces `daml/.daml/dist/counter-example-1.0.0.dar`.

### 2. Run tests (no Canton needed)

```bash
cd daml
daml test
```

This runs all Daml scripts in the project as tests using an in-memory ledger, and shows coverage:

```
Counter.daml:counterDemo: ok, 1 active contracts, 7 transactions.
```

### 3. Run the demo script locally (no Canton needed)

```bash
cd daml
daml script --dar .daml/dist/counter-example-1.0.0.dar \
  --script-name Counter:counterDemo --ide-ledger --static-time
```

Expected output:
```
Counter after 3 increments: Some (Counter {owner = 'Alice', count = 3})
Counter after decrement and +10: Some (Counter {owner = 'Alice', count = 12})
Counter after reset: Some (Counter {owner = 'Alice', count = 0})
```

### 4. Deploy on Canton localnet

Start Canton with the devnet config and bootstrap script:

```bash
canton -c canton-config/devnet.conf --bootstrap canton-config/counter-deploy.canton
```

This will:
- Start a local domain (`mydomain`) and two participants
- Connect both participants to the domain
- Upload the Counter DAR to both participants
- Create Alice (on participant1) and Bob (on participant2) parties
- Leave the Canton console open for interactive use

Ports:
| Node          | Ledger API | Admin API |
|---------------|------------|-----------|
| participant1  | 6011       | 6012      |
| participant2  | 6021       | 6022      |
| mydomain      | 6001       | 6002      |

### 5. Run the demo against the live ledger

In a **separate terminal**:

```bash
daml script --dar daml/.daml/dist/counter-example-1.0.0.dar \
  --script-name Counter:counterDemo \
  --ledger-host localhost --ledger-port 6011
```

### 6. Interact via JSON API

Start the JSON API server in a **separate terminal**:

```bash
daml json-api --ledger-host localhost --ledger-port 6011 --http-port 7575
```

#### Authentication

Canton in dev mode does not verify JWT signatures. Generate a token with the correct `ledgerId` (`participant1`) and `actAs` party:

```bash
# The JWT payload must contain:
# {
#   "https://daml.com/ledger-api": {
#     "ledgerId": "participant1",
#     "applicationId": "foobar",
#     "actAs": ["Alice::<participant1-fingerprint>"]
#   }
# }
```

Get Alice's full party ID from the Canton console:

```scala
participant1.parties.list().filter(_.party.filterString.startsWith("Alice")).foreach(p => println(p.party.toLf))
```

Or via the JSON API:

```bash
curl -s http://localhost:7575/v1/parties \
  -H "Authorization: Bearer $TOKEN"
```

#### Get the package ID

```bash
daml damlc inspect daml/.daml/dist/counter-example-1.0.0.dar | head -2
# Output: package 3a8fde12ffd1...
```

The template ID format for JSON API is `<packageId>:<module>:<template>`.

#### Create a Counter

```bash
curl -s -X POST http://localhost:7575/v1/create \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "templateId": "<packageId>:Counter:Counter",
    "payload": {
      "owner": "<alice-party-id>",
      "count": "0"
    }
  }'
```

#### Exercise Increment

Use the `contractId` from the create response (or from a query):

```bash
curl -s -X POST http://localhost:7575/v1/exercise \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{
    "templateId": "<packageId>:Counter:Counter",
    "contractId": "<contractId-from-create-or-query>",
    "choice": "Increment",
    "argument": {}
  }'
```

**Important:** Each exercise archives the old contract and creates a new one with a new `contractId`. Use the new ID for subsequent calls.

#### Query active contracts

```bash
curl -s -X POST http://localhost:7575/v1/query \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"templateIds": ["<packageId>:Counter:Counter"]}'
```

### 7. Canton console commands

While Canton is running, you can interact via the Scala console:

```scala
// List parties
participant1.parties.list()

// List uploaded DARs
participant1.dars.list()

// Ping between participants
participant2.health.ping(participant1)

// Inspect active contracts
participant1.testing.state_inspection.find_contracts(mydomain, None, None, None, 10)
```

## Contract API

| Choice        | Parameters    | Description                    |
|---------------|---------------|--------------------------------|
| `Increment`   | —             | Adds 1 to the counter          |
| `Decrement`   | —             | Subtracts 1 from the counter   |
| `Reset`       | —             | Sets the counter back to 0     |
| `IncrementBy` | `amount: Int` | Adds a custom amount           |

## Architecture notes

- **Storage:** In this dev setup, `storage.type = memory` — all data is in RAM and lost on restart. For production, use `storage.type = postgres`.
- **UTXO model:** Daml contracts are immutable. Every state change archives the old contract and creates a new one (similar to Bitcoin's UTXO, not Ethereum's account model).
- **Privacy:** Each participant only sees contracts where it is a signatory or observer. The sequencer sees only encrypted messages.
- **Active Contract Store (ACS):** Each participant maintains its own ACS — a table of all currently active (non-archived) contracts. The `/v1/query` endpoint reads from the ACS.
