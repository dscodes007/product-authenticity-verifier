# Anti-Counterfeiting System using Ethereum Blockchain

This project is a decentralized anti-counterfeiting system built on the Ethereum blockchain. It uses smart contracts to verify the authenticity of products.

## Getting Started

### Backend Setup

1. Start mongodb container using docker:

   ```sh
   docker run -d -p 27017:27017 --name mongodb mongo
   ```

2. Start the blockchain:

   ```sh
   npm run node
   ```

3. Compile the smart contracts:

   ```sh
   npm run compile
   ```

4. Deploy the smart contracts:

   ```sh
   npm run deploy
   ```

5. Start the backend server:
   ```sh
   npm run dev
   ```

### Frontend Setup (Next.js)

1. Start the frontend:
   ```sh
   npm run dev
   ```

## Known Issues

- **File upload using IPFS is not working**


# TrueSeal — Anti-Counterfeiting System using Ethereum Blockchain

A decentralized web application that generates unique blockchain-verified QR codes for products, allowing consumers to instantly verify product authenticity using Ethereum smart contracts.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Smart Contract | Solidity 0.8.19 |
| Blockchain Dev | Hardhat |
| Backend | Express.js + Node.js |
| Blockchain Client | Ethers.js |
| Database | MongoDB + Mongoose |
| Frontend | Next.js 15 + Tailwind CSS |
| QR Generation | qrcode |
| Container | Docker |

---

## Prerequisites

Make sure you have these installed before starting:

- **Node.js v18+** — https://nodejs.org (npm comes bundled with it)
- **Docker Desktop** — https://www.docker.com/products/docker-desktop
  - Windows with Intel/AMD CPU: download the **AMD64** version
  - Alternative: install MongoDB Community Edition directly — https://www.mongodb.com/try/download/community

---

## How to Run the Project

You will need **4 terminals** open simultaneously. Follow the steps in exact order.

---

### Terminal 1 — Start MongoDB

Using Docker:
```bash
docker run -d -p 27017:27017 --name mongodb mongo
```

OR if MongoDB is installed directly on Windows:
```bash
net start MongoDB
```

Run this once. MongoDB keeps running in the background.

---

### Terminal 2 — Start the Blockchain Node (Keep Open)

```bash
cd backend
npm install
npm run node
```

Keep this terminal running at all times. It starts a local Ethereum node at http://127.0.0.1:8545 with 20 test accounts pre-loaded with 10,000 ETH each.

---

### Terminal 3 — Compile, Deploy & Start the Backend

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

The deploy step automatically saves the contract address to a .env file and updates contractABI.json.

---

### Terminal 4 — Start the Frontend

```bash
cd frontend
npm install
npm run dev
```

Then open your browser at http://localhost:3000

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

## Project Structure

```
trueseal-main/
├── backend/
│   ├── contracts/
│   │   └── ProductAuthentication.sol   <- Ethereum smart contract
│   ├── scripts/
│   │   └── deploy.js                   <- Deployment script
│   ├── server.mjs                      <- Express REST API
│   ├── contractABI.json                <- Contract ABI
│   ├── hardhat.config.js               <- Hardhat configuration
│   └── package.json
└── frontend/
    ├── app/                            <- Next.js pages & routes
    ├── components/                     <- Reusable UI components
    └── package.json
```

---

## How It Works

### Registering a Product
1. Manufacturer fills out the product form on the frontend dashboard
2. Backend generates a unique QR code ID per unit using crypto.randomBytes
3. All IDs are registered on Ethereum via the batchRegisterProducts() smart contract function
4. Product data is also saved to MongoDB for fast querying
5. QR code images are generated and returned to the manufacturer for printing

### Verifying a Product
1. Consumer scans the QR code on the physical product
2. QR code opens http://localhost:3000/verify/{qrCodeId} in the browser
3. Frontend calls the backend which calls verifyProduct() on the smart contract
4. Smart contract returns isAuthentic: true or false
5. Consumer instantly sees whether the product is genuine or counterfeit

---

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/products | Register a new product and generate QR codes |
| GET | /api/products | Get all products for the current manufacturer |
| GET | /api/verify/:qrCodeId | Verify a product by its QR code ID |

---

## Ports Reference

| Service | Port |
|---|---|
| Frontend (Next.js) | 3000 |
| Backend (Express) | 5000 |
| Blockchain (Hardhat) | 8545 |
| MongoDB | 27017 |

---

## Troubleshooting

| Problem | Fix |
|---|---|
| CONTRACT_ADDRESS is undefined | Run npm run deploy before npm run dev |
| MongoDB connection error | Make sure Docker is running or MongoDB service is started |
| npm run compile fails | Make sure you are inside the backend/ folder |
| Port 8545 already in use | Close the previous hardhat node and restart it |
| Docker install fails (permissions error) | Right-click the installer and select Run as Administrator |
| nodemon not found | Run npm install inside the backend folder first |

---

## Known Issues

- **IPFS image upload is not working** — the ipfs-http-client library has been deprecated in favour of Helia. QR code generation and blockchain verification work correctly without it.
- The default Hardhat private key is hardcoded in server.mjs as a fallback for local development. Do not use this key on any live or public network.

---

## Project Highlights

- Engineered a decentralized web app generating unique blockchain-verified QR codes for 10+ simulated products
- Used Ethereum smart contracts ensuring tamper-proof data integrity on the Ethereum blockchain
- Dual storage architecture combining blockchain immutability with MongoDB query performance
- Full-stack implementation spanning Solidity smart contracts, an Express REST API, and a modern Next.js frontend

---

## License

This project is open source and available for educational and personal use.
