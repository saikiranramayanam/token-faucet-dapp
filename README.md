# Token Faucet DApp

A full-stack **Ethereum Token Faucet DApp** deployed on the **Sepolia test network**.  
Users can claim ERC-20 tokens through a secure faucet with cooldowns and lifetime limits to prevent abuse.

---

## Project Overview

This project demonstrates a real-world Web3 application that includes:

- Smart contract design  
- Frontend–blockchain integration  
- Automated testing  
- Dockerized deployment  

Users connect their wallet using MetaMask and claim tokens while the system enforces fairness and security rules.

---

## Architecture

### Smart Contracts

#### YourToken.sol
- ERC-20 compliant token  
- Minting restricted to the faucet  

#### TokenFaucet.sol
- Distributes tokens  
- Enforces:
  - 24-hour cooldown between claims  
  - Lifetime claim limit per address  
  - Admin pause/unpause  
- Emits events on successful claims  

---

### Frontend

- Built with **React + Vite**
- Uses **ethers.js**
- Wallet connection via **MetaMask**
- Displays:
  - Wallet address  
  - Token balance  
  - Claim eligibility  
  - Cooldown timer  
  - Remaining allowance  

---

### Deployment

- Dockerized using **Node + Express**
- Exposes `/health` endpoint
- Runs on **port 3000**

---

## Deployed Contracts (Sepolia)

### Token Contract
`0x1446b5dc0e7bdABB3B7a201a47Fd29b62bd6B72E`  
https://sepolia.etherscan.io/address/0x1446b5dc0e7bdABB3B7a201a47Fd29b62bd6B72E

### Faucet Contract
`0xfac10CCB97be936ea373573E91e04a1422A27F67`  
https://sepolia.etherscan.io/address/0xfac10CCB97be936ea373573E91e04a1422A27F67

---

## Environment Configuration

Create a `.env` file inside `frontend/`:

```env
VITE_RPC_URL=https://sepolia.infura.io/v3/50fbce47047049869a07b7764107ff8c
VITE_TOKEN_ADDRESS=0x1446b5dc0e7bdABB3B7a201a47Fd29b62bd6B72E
VITE_FAUCET_ADDRESS=0xfac10CCB97be936ea373573E91e04a1422A27F67

Running the Application
Frontend
cd frontend
npm install
npm run dev

Smart Contracts
npx hardhat compile
npx hardhat test
npx hardhat run scripts/deploy.js --network sepolia

## Screenshots (Working Application Proof)

### Wallet Connection & Claim Eligibility
![Wallet Connected](screenshots/claim.png)

---

### Transaction Confirmation Flow
![Transaction Confirmation](screenshots/transaction.png)

---

### Successful Claim & Cooldown Enforcement
![Cooldown Active](screenshots/cooldown.png)

Notes

Cooldown and lifetime limits are enforced at the smart contract level.

UI reflects eligibility and cooldown error states clearly.

Transactions are confirmed via MetaMask before execution.

License

MIT