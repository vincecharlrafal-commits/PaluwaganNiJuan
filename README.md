# 🤝 Paluwagan ni Juan

> A trustless, on-chain ROSCA (Rotating Savings and Credit Association) built on the Stellar blockchain using Soroban smart contracts.

---

## 📌 What is this project?

**Paluwagan ni Juan** is a decentralized savings app inspired by the traditional Filipino *paluwagan* — a community savings system where a group of people pool money together and take turns receiving the full pot.

Instead of trusting a human organizer to hold and distribute the funds, this smart contract handles everything automatically and transparently on the Stellar blockchain.

---

## 🧩 The Problem It Solves

Traditional paluwagan groups rely on trust. The organizer collects cash, holds it, and pays out — creating real risks:

- 💸 Organizers can run away with the pot
- 📓 No receipts, no proof — just a notebook and a handshake
- 🚫 No enforcement if someone stops contributing

**Paluwagan ni Juan eliminates these risks.** The smart contract is the organizer. Funds are locked until all members contribute. Only the rightful recipient can claim the payout. Every transaction is recorded on the Stellar blockchain — permanently and publicly.

---

## ⚙️ How It Works

### The Cycle System

1. An **organizer** creates a group with a fixed number of members, a contribution amount (in USDC), and a payout frequency.
2. Members are added to the group by the organizer.
3. Each **cycle**, every member contributes their fixed amount — funds are locked in the contract.
4. Once all members have contributed, the **current recipient** (rotating in order) can claim the full pot.
5. The rotation advances automatically until every member has received the pot once.
6. The group is marked **Completed** when all members have been paid.

### Example (3 members, 10 USDC each)

```
Cycle 1 → All contribute 10 USDC → Member 0 claims 30 USDC
Cycle 2 → All contribute 10 USDC → Member 1 claims 30 USDC
Cycle 3 → All contribute 10 USDC → Member 2 claims 30 USDC ✅ Done
```

### Smart Contract Functions

| Function | Description |
|---|---|
| `initialize` | Create a new paluwagan group |
| `add_member` | Add a member (organizer only) |
| `contribute` | Member pays their share for the current cycle |
| `claim_payout` | Current recipient withdraws the full pot |
| `get_group` | View group details |
| `get_cycle_info` | View current cycle status |
| `get_members` | View all members |

---

## 🚀 Deployed Contract

> **Network:** Stellar Testnet
> **Contract ID:** `CDCUNM7NAAHKUYJ3O2UAIL7DPAJC4KA7FLFGUW2QNRR2V5W3O5JTZLB7`
>
> **View on Stellar Expert:**
> `https://stellar.expert/explorer/testnet/contract/YOUR_CONTRACT_ID_HERE`


---

## 🛠️ Tech Stack

- **Blockchain:** Stellar (Testnet)
- **Smart Contract Language:** Rust (Soroban SDK 21.x)
- **Token:** USDC / any Stellar token
- **Build Tool:** Stellar CLI

---

## 📦 Local Setup

### Prerequisites

- [Rust](https://rustup.rs/) with `wasm32v1-none` target
- [Stellar CLI](https://developers.stellar.org/docs/tools/stellar-cli)

### Install & Build

```bash
# Install Stellar CLI
cargo install --locked stellar-cli --features opt

# Add WASM target
rustup target add wasm32v1-none

# Build the contract
stellar contract build --manifest-path contracts/paluwagan/Cargo.toml

# Run tests
cargo test --manifest-path contracts/paluwagan/Cargo.toml
```

---

## 🌐 Deploy to Testnet

```bash
# 1. Get a funded testnet account
stellar keys generate --global alice --network testnet --fund

# 2. Deploy the contract
stellar contract deploy \
  --wasm target/wasm32v1-none/release/paluwagan.wasm \
  --source alice \
  --network testnet

# 3. Copy the Contract ID from the output and paste it above ⬆️
```

---

## 📸 Deployed Contract Link & Screenshot
https://stellar.expert/explorer/testnet/tx/72a6a690c223766a8fa0fc5a28239d03df65dcccc8b9fa743e8980f08495adb2
https://lab.stellar.org/smart-contracts/contract-explorer?$=network$id=testnet&label=Testnet&horizonUrl=https:////horizon-testnet.stellar.org&rpcUrl=https:////soroban-testnet.stellar.org&passphrase=Test%20SDF%20Network%20/;%20September%202015;&smartContracts$explorer$contractId=CDCUNM7NAAHKUYJ3O2UAIL7DPAJC4KA7FLFGUW2QNRR2V5W3O5JTZLB7;;
<img width="1421" height="520" alt="Screenshot 2026-04-26 204104" src="https://github.com/user-attachments/assets/d8e6622f-9ea3-4c96-9eca-8cbef428d790" />



---

## 🔒 Security Model

| Threat | Traditional | Paluwagan ni Juan |
|---|---|---|
| Organizer steals funds | ❌ Possible | ✅ Contract holds all funds |
| Member skips contribution | ❌ Hard to enforce | ✅ Payout locked until all contribute |
| False payout claim | ❌ Trust-based | ✅ Rotation enforced by contract |
| No paper trail | ❌ Just a notebook | ✅ Permanent blockchain record |

---

## 👤 Author

Built during the Rise In Soroban Bootcamp 🇵🇭

---

## 📄 License

MIT
