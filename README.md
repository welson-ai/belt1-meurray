# Stellar Sparkle - Stellar dApp

A multi-level Stellar dApp demonstrating wallet integration, Soroban smart contracts, and transaction management on the Stellar Testnet.

##  Level 1: Stellar Basics
This level covers the fundamental interactions with the Stellar network.

### Features
- **Wallet Connection**: Connect to the Stellar network using various wallets.
- **Balance Display**: View real-time XLM balance of the connected account.
- **Testnet Funding**: Fund new accounts using Friendbot.
- **XLM Transactions**: Send XLM to other Stellar addresses.

### Screenshots

#### Wallet Setup
![Wallet Setup](images/Screenshot1.png)

#### Wallet Connection
![Wallet Connection](images/screenshot2.jpeg)

#### Funding Testnets
![Funding Testnets](images/screenshot3.png)

## ️ Local Setup Instructions

### Prerequisites
- [Node.js](https://nodejs.org/) (v16+ recommended)
- [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd stellar
   ```

2. **Install dependencies**:
   ```bash
   npm install
   ```

3. **Start the development server**:
   ```bash
   npm start
   ```
   The app will be available at `http://localhost:1234`.

### Building for Production
To create a production build:
```bash
npm run build
```
The optimized files will be in the `dist/` directory.

---

## 📜 Project Structure
- `src/index.html`: Main UI structure.
- `src/script.js`: Core dApp logic, wallet integration, and contract interactions.
- `src/style.css`: Custom styling for the dApp.
- `package.json`: Project dependencies and scripts.
