# TrueSeal — Anti-Counterfeiting System using Ethereum Blockchain

A decentralized web application that allows manufacturers to register products on the Ethereum blockchain and generate unique, tamper-proof QR codes for each unit. Consumers can scan these QR codes to instantly verify whether a product is authentic or counterfeit.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Smart Contract | Solidity 0.8.19 |
| Blockchain Dev | Hardhat |
| Backend | Express.js / Node.js |
| Blockchain Client | Ethers.js |
| Database | MongoDB + Mongoose |
| Frontend | Next.js 15 + Tailwind CSS |
| Container | Docker |
| QR Generation | qrcode |

---

## Prerequisites

Make sure these are installed before you begin:

- [Node.js v18+](https://nodejs.org) — comes with npm
- [Docker Desktop](https://www.docker.com/products/docker-desktop) — to run MongoDB (or install [MongoDB Community Edition](https://www.mongodb.com/try/download/community) directly)

---

## Project Structure

```
trueseal-main/
├── backend/
│   ├── contracts/
│   │   └── ProductAuthentication.sol   ← Ethereum smart contract
│   ├── scripts/
│   │   └── deploy.js                   ← Deployment script
│   ├── server.mjs                      ← Express API server
│   ├── contractABI.json                ← Contract ABI
│   ├── hardhat.config.js               ← Hardhat config
│   └── package.json
└── frontend/
    ├── app/                            ← Next.js pages
    ├── components/                     ← UI components
    └── package.json
```

---

## How to Run

You need **4 terminals** open at the same time. Follow the steps in exact order.

### Terminal 1 — Start MongoDB

```bash
docker run -d -p 27017:27017 --name mongodb mongo
```

> If MongoDB is already installed locally on Windows, run `net start MongoDB` instead.

---

### Terminal 2 — Start the Blockchain Node

```bash
cd backend
npm install
npm run node
```

> ⚠️ Keep this terminal running. It starts a local Ethereum node at `http://localhost:8545` with 20 test accounts pre-loaded with 10,000 ETH each.

---

### Terminal 3 — Deploy Contract & Start Backend

Open a **new terminal**:

```bash
cd backend
npm run compile
npm run deploy
npm run dev
```

You should see:
```
Server running on port 5000
MongoDB connected
```

> The `deploy` step automatically creates a `.env` file with the contract address. Always run deploy before starting the server.

---

### Terminal 4 — Start the Frontend

Open another **new terminal**:

```bash
cd frontend
npm install
npm run dev
```

Then open your browser at:

```
http://localhost:3000
```

---

## Quick Start Cheatsheet

```bash
# Terminal 1 — MongoDB
docker run -d -p 27017:27017 --name mongodb mongo

# Terminal 2 — Blockchain node (keep running)
cd backend && npm install && npm run node

# Terminal 3 — Backend
cd backend && npm run compile && npm run deploy && npm run dev

# Terminal 4 — Frontend
cd frontend && npm install && npm run dev
```

---

## How It Works

**Registering a Product:**
1. Manufacturer fills out the product form on the frontend
2. Backend generates a unique QR code ID per unit using `crypto.randomBytes`
3. QR code IDs are registered on the Ethereum blockchain via `batchRegisterProducts()`
4. Product data is also saved to MongoDB for fast querying
5. QR code images are generated and returned to the manufacturer

**Verifying a Product:**
1. Customer scans the QR code → lands on `/verify/{qrCodeId}`
2. Frontend calls the backend verify endpoint
3. Backend queries the smart contract `verifyProduct()`
4. Returns ✅ Authentic or ❌ Counterfeit instantly

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/products` | Register a product and generate QR codes |
| GET | `/api/products` | Get all products for the manufacturer |
| GET | `/api/verify/:qrCodeId` | Verify product authenticity by QR code ID |

---

## Ports Reference

| Service | Port |
|---|---|
| Frontend (Next.js) | http://localhost:3000 |
| Backend (Express) | http://localhost:5000 |
| Blockchain (Hardhat) | http://localhost:8545 |
| MongoDB | mongodb://localhost:27017 |

---

## Troubleshooting

| Issue | Fix |
|---|---|
| `CONTRACT_ADDRESS is undefined` | Run `npm run deploy` before `npm run dev` |
| `MongoDB connection error` | Make sure Docker is running or MongoDB service is started |
| `npm run compile` fails | Make sure you are inside the `backend/` folder |
| Port 8545 already in use | Restart the terminal running `npm run node` |
| IPFS image upload not working | Known issue — QR code generation and verification still work fine |
| Docker installation failed | Right-click the installer → Run as Administrator |

---

## Known Issues

- **IPFS file upload is not working** — the `ipfs-http-client` library has been deprecated. Product registration and QR verification work correctly without it.
- The default Hardhat private key is used for local development. Never use it on a live network.

---

## Project Highlights

- Engineered a decentralized web app generating unique blockchain-verified QR codes for 10+ simulated products
- Used Ethereum smart contracts ensuring tamper-proof data integrity
- Dual storage architecture combining blockchain immutability with MongoDB query performance
- Full-stack implementation spanning Solidity smart contracts, a REST API, and a modern Next.js frontend

---

## License

This project is open source and available for educational and personal use.
