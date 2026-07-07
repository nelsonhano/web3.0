# Krypt - Web 3.0 Blockchain Application

![Krypt](https://i.ibb.co/DVF4tNW/image.png)

Krypt is a modern, responsive Web 3.0 cryptocurrency transfer application. It enables users to connect their MetaMask wallets and transfer Ethereum securely across the globe. Each transaction is written directly to the Ethereum blockchain and can be optionally decorated with a custom message and a dynamic GIF fetched automatically from the Giphy API based on an input keyword.

---

## 🚀 Key Features

*   **MetaMask Integration**: Secure wallet connection and interaction.
*   **On-Chain Transactions**: Transfers ether between accounts via Ethereum mainnet/testnets.
*   **Custom Messages & Keywords**: Attach personalized text and search tags to transaction records.
*   **Dynamic GIF Visualizations**: Automatically displays matching GIFs for each transaction using the Giphy API.
*   **Transaction Registry**: Displays a real-time list of historical transactions fetched directly from the deployed smart contract.
*   **Glassmorphic UI**: High-end modern styling with responsive design utilizing Tailwind CSS.

---

## 🛠️ Technology Stack

*   **Frontend**: React (built with Vite)
*   **Styling**: Tailwind CSS, CSS Glassmorphism
*   **Smart Contracts**: Solidity
*   **Blockchain Dev Suite**: Hardhat, Ethers.js, Waffle, Chai
*   **APIs**: Giphy API (for transaction-specific graphics)

---

## 📂 Project Structure

```text
├── client/                     # React web application frontend
│   ├── src/
│   │   ├── components/         # UI Components (Navbar, Welcome, Services, Transactions, etc.)
│   │   ├── context/            # React Context API for global state & blockchain interactions
│   │   ├── hooks/              # Custom hooks (e.g., useFetch for Giphy API calls)
│   │   ├── utils/              # Hardcoded ABIs, addresses, helper utilities & dummy data
│   │   ├── App.jsx             # Main App layout component
│   │   └── main.jsx            # Application entrypoint
│   ├── tailwind.config.js      # Tailwind CSS configuration
│   └── vite.config.js          # Vite compilation configurations
│
└── smart_contract/             # Hardhat Ethereum smart contract suite
    ├── contracts/              # Solidity contracts (Transactions.sol)
    ├── scripts/                # Deployment scripts (deploy.js)
    ├── test/                   # Smart contract unit tests
    └── hardhat.config.js       # Hardhat workspace settings
```

---

## ⛓️ Smart Contract: `Transactions.sol`

The core contract is `Transactions.sol` located under [smart_contract/contracts/Transactions.sol](file:///c:/Users/Dell/Downloads/project_web3.0/web3.0/smart_contract/contracts/Transactions.sol). It acts as the immutable register for all transaction metadata.

### Data Structures & Events

```solidity
struct TransferStruct {
    address sender;
    address receiver;
    uint amount;
    string message;
    uint256 timestamp;
    string keyword;
}

event Transfer(address from, address receiver, uint amount, string message, uint256 timestamp, string keyword);
```

### Key Functions
*   `addToBlockchain(address payable receiver, uint amount, string memory message, string memory keyword)`: Emits the `Transfer` event and stores a new transaction in the blockchain registry.
*   `getAllTransactions()`: Returns an array of all recorded `TransferStruct` logs.
*   `getTransactionCount()`: Returns the total count of transactions processed by the contract.

---

## ⚙️ Installation and Setup

### Prerequisites
*   Node.js (v14+ recommended)
*   [MetaMask](https://metamask.io/) browser extension installed.
*   Giphy API Key (optional, for custom GIFs).

### 1. Smart Contract Setup & Deployment

1.  Navigate to the smart contract folder:
    ```bash
    cd smart_contract
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  *(Optional)* Compile the Solidity contracts:
    ```bash
    npx hardhat compile
    ```
4.  Configure your network provider settings (e.g., Alchemy / Infura API url and account keys) in [hardhat.config.js](file:///c:/Users/Dell/Downloads/project_web3.0/web3.0/smart_contract/hardhat.config.js).
5.  Deploy the contract:
    ```bash
    npx hardhat run scripts/deploy.js --network <network_name>
    ```
6.  Once deployed, copy the generated **Contract Address** from the console and paste it into the frontend constants: [client/src/utils/constants.js](file:///c:/Users/Dell/Downloads/project_web3.0/web3.0/client/src/utils/constants.js). Copy the ABI JSON file (located in `artifacts/contracts/Transactions.sol/Transactions.json` after compilation) to [client/src/utils/Transactions.json](file:///c:/Users/Dell/Downloads/project_web3.0/web3.0/client/src/utils/Transactions.json).

---

### 2. Client Application Setup

1.  Navigate to the client folder:
    ```bash
    cd client
    ```
2.  Install dependencies:
    ```bash
    npm install
    ```
3.  Set up environment variables:
    *   Create a `.env` file in the root of the `client/` directory.
    *   Add your Giphy API key:
        ```env
        VITE_GIPHY_API=YOUR_GIPHY_API_KEY
        ```
4.  Run the development server locally:
    ```bash
    npm run dev
    ```
5.  Open your browser and navigate to `http://localhost:3000` (or the port specified by Vite).

---

## 🔮 Usage Guide

1.  Open the website in a Web3-compatible browser with MetaMask installed.
2.  Click **Connect Wallet** in the top navigation or welcome banner to authenticate your Ethereum wallet.
3.  Fill out the transaction form:
    *   **Address To**: Target recipient's Ethereum address.
    *   **Amount (ETH)**: The amount of Ether you want to send.
    *   **Keyword (Gif)**: The keyword used to query a specific GIF (e.g. "bitcoin", "funny").
    *   **Enter Message**: A brief message to attach to the transaction.
4.  Click **Send now** and confirm the transaction prompt within your MetaMask wallet.
5.  Once the transaction is processed and mined, it will appear dynamically under the **Latest Transactions** section at the bottom of the page.
