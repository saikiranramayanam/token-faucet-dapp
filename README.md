# Token Faucet DApp

A full-stack **Ethereum Token Faucet DApp** deployed on the **Sepolia test network**.  
Users can claim ERC-20 tokens through a secure faucet with cooldowns and lifetime limits to prevent abuse.

---

##  Project Overview

This project demonstrates a real-world Web3 application that includes:
- Smart contract design
- Frontend–blockchain integration
- Automated testing
- Dockerized deployment

Users connect their wallet using MetaMask and claim tokens while the system enforces fairness and security rules.

---

##  Architecture

### Smart Contracts
- **YourToken.sol**
  - ERC-20 compliant token
  - Minting restricted to the faucet
- **TokenFaucet.sol**
  - Distributes tokens
  - Enforces:
    - 24-hour cooldown between claims
    - Lifetime claim limit per address
    - Admin pause/unpause
  - Emits events on successful claims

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

### Deployment
- Dockerized using **Node + Express**
- Exposes `/health` endpoint
- Runs on **port 3000**

---

##  Deployed Contracts (Sepolia)

- **Token Contract:**  
  `0x1Df7b899638834883A1c74731a1d991c50CB12a7`  
  https://sepolia.etherscan.io/address/0x1Df7b899638834883A1c74731a1d991c50CB12a7

- **Faucet Contract:**  
  `0x28D15C6CA92e5731A81b9feD0E0D980744a0e73d`  
  https://sepolia.etherscan.io/address/0x28D15C6CA92e5731A81b9feD0E0D980744a0e73d

---

## Environment Configuration

Create a `.env` file inside `frontend/`:

```env
VITE_RPC_URL=https://sepolia.infura.io/v3/321ab8d7e33041aeb7dce146c904b7e0
VITE_TOKEN_ADDRESS=0x1Df7b899638834883A1c74731a1d991c50CB12a7
VITE_FAUCET_ADDRESS=0x28D15C6CA92e5731A81b9feD0E0D980744a0e73d
