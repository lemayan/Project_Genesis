# 🚀 Genesis - Decentralized Crowdfunding Platform

<div align="center">

![Genesis Banner](./screenshots/0.gif)

**A modern Web3 crowdfunding platform built on Ethereum blockchain**

[![Live Demo](https://img.shields.io/badge/demo-live-success)](https://genesis-production-4f5c.up.railway.app)
[![Solidity](https://img.shields.io/badge/Solidity-^0.8.7-363636?logo=solidity)](https://soliditylang.org/)
[![React](https://img.shields.io/badge/React-17.0.2-61DAFB?logo=react)](https://reactjs.org/)
[![Hardhat](https://img.shields.io/badge/Hardhat-2.10.1-FFF100)](https://hardhat.org/)
[![Railway](https://img.shields.io/badge/Deploy-Railway-0B0D0E?logo=railway)](https://railway.app)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

[Live Demo](https://genesis-production-4f5c.up.railway.app) · [Report Bug](https://github.com/Daltonic/genesis/issues) · [Request Feature](https://github.com/Daltonic/genesis/issues)

</div>

---

## 📖 Table of Contents

- [Overview](#-overview)
- [Features](#-features)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Getting Started](#-getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Configuration](#configuration)
  - [Deployment](#deployment)
- [Deploying to Railway](#-deploying-to-railway)
- [Usage](#-usage)
- [Smart Contract](#-smart-contract)
- [Project Structure](#-project-structure)
- [Contributing](#-contributing)
- [Resources](#-resources)
- [License](#-license)
- [Support](#-support)

---

## 🌟 Overview

**Genesis** is a decentralized crowdfunding platform that leverages blockchain technology to create a transparent, secure, and trustless environment for project funding. Built on the Ethereum blockchain, Genesis eliminates intermediaries and ensures that backers have full visibility into how their contributions are used.

### Why Genesis?

- **🔒 Trustless & Transparent**: All transactions are recorded on the blockchain
- **💰 Lower Fees**: No intermediaries means lower platform fees
- **🌍 Global Access**: Anyone with a crypto wallet can participate
- **⚡ Instant Payouts**: Smart contract-based automatic fund distribution
- **🔐 Secure**: Immutable smart contracts ensure fund safety

![Project Backing](./screenshots/1.gif)

---

## ✨ Features

### For Project Creators
- 📝 **Create Projects**: Launch crowdfunding campaigns with detailed descriptions and funding goals
- 🖼️ **Rich Media Support**: Add images and comprehensive project information
- ⏰ **Flexible Timelines**: Set custom funding deadlines
- 📊 **Real-time Analytics**: Track contributions and backer statistics
- 💸 **Direct Payouts**: Receive funds directly to your wallet upon campaign success
- ✏️ **Project Management**: Update or delete projects as needed

### For Backers
- 💳 **Easy Contributions**: Back projects with cryptocurrency
- 👥 **Backer Community**: View and connect with other project supporters
- 🔄 **Refund Protection**: Get refunded if project goals aren't met
- 📈 **Transparent Tracking**: See real-time funding progress
- 💬 **Community Chat**: Communicate with project creators and other backers via CometChat integration

### Smart Contract Features
- ⚖️ **Configurable Tax**: Platform fee system for sustainability
- 🎯 **Status Management**: Projects can be OPEN, APPROVED, REVERTED, DELETED, or PAIDOUT
- 🔍 **Complete Transparency**: All transactions verifiable on-chain
- 🛡️ **Secure Fund Handling**: Funds locked in smart contract until conditions are met

---

## 🛠 Technology Stack

### Frontend
- **React 17** - UI framework
- **React Router v6** - Navigation and routing
- **Tailwind CSS** - Utility-first styling
- **React Icons** - Icon library
- **React Identicons** - Unique user avatars
- **React Toastify** - Notifications
- **Moment.js** - Date/time formatting

### Blockchain
- **Solidity ^0.8.7** - Smart contract language
- **Hardhat** - Ethereum development environment
- **Ethers.js v5** - Ethereum library for blockchain interaction
- **OpenZeppelin** - Secure smart contract libraries
- **Metamask** - Web3 wallet integration

### Backend & Services
- **CometChat** - Real-time chat functionality
- **Infura** - Ethereum node provider
- **IPFS** - Decentralized file storage
- **Firebase** - Hosting and deployment

### Development Tools
- **Hardhat Waffle** - Smart contract testing
- **Chai** - Assertion library
- **React App Rewired** - Custom webpack configuration
- **PostCSS & Autoprefixer** - CSS processing

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────┐
│                    Frontend (React)                  │
│  ┌──────────────┐  ┌──────────────┐  ┌───────────┐ │
│  │   Views      │  │  Components  │  │   Store   │ │
│  │ - Home       │  │ - Header     │  │ - Global  │ │
│  │ - Project    │  │ - Projects   │  │   State   │ │
│  └──────────────┘  │ - Hero       │  └───────────┘ │
│                    └──────────────┘                  │
└─────────────────────────────────────────────────────┘
                           │
                           ↓
                  ┌────────────────┐
                  │   Ethers.js    │
                  │  (Blockchain   │
                  │   Service)     │
                  └────────────────┘
                           │
                           ↓
        ┌──────────────────────────────────┐
        │    Ethereum Blockchain (Infura)   │
        │  ┌────────────────────────────┐  │
        │  │   Genesis Smart Contract   │  │
        │  │  - Project Management      │  │
        │  │  - Fund Collection         │  │
        │  │  - Payout Handling         │  │
        │  └────────────────────────────┘  │
        └──────────────────────────────────┘
```

---

## 🚀 Getting Started

### Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js** (v14 or higher)
- **Yarn** or **npm**
- **Metamask** browser extension
- **Git**

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Daltonic/genesis.git
   cd genesis
   ```

2. **Install dependencies**
   ```bash
   yarn install
   # or
   npm install
   ```

### Configuration

1. **Create Environment File**
   
   Create a `.env` file in the root directory:
   ```bash
   ENDPOINT_URL=https://sepolia.infura.io/v3/YOUR_INFURA_PROJECT_ID
   SECRET_KEY=your_wallet_mnemonic_phrase
   DEPLOYER_KEY=your_wallet_private_key
   ```

2. **Get Infura API Key**
   - Sign up at [Infura](https://infura.io/)
   - Create a new project
   - Copy your project ID and use it in `ENDPOINT_URL`

3. **Configure CometChat**
   - Sign up at [CometChat](https://cometchat.com/)
   - Create a new app
   - Copy your App ID, Auth Key, and Region
   - Update CometChat credentials in your application

4. **Get Test ETH**
   - Visit [Sepolia Faucet](https://sepoliafaucet.com/) or [Chain.link Faucet](https://faucets.chain.link/)
   - Request test ETH for your Metamask wallet

### Deployment

1. **Compile Smart Contracts**
   ```bash
   npx hardhat compile
   ```

2. **Deploy to Testnet**
   ```bash
   npx hardhat run scripts/deploy.js --network sepolia
   ```

3. **Update Contract Address**
   
   After deployment, copy the contract address and update it in [src/abis/contractAddress.json](src/abis/contractAddress.json)

4. **Start Development Server**
   ```bash
   yarn start
   # or
   npm start
   ```

   The application will open at `http://localhost:3000`

5. **Build for Production**
   ```bash
   yarn build
   # or
   npm run build
   ```

6. **Deploy to Hosting Platform**
   
   **Option A: Railway (Recommended)**
   ```bash
   # Install Railway CLI globally
   npm i -g @railway/cli
   
   # Login to Railway
   railway login
   
   # Initialize and deploy
   railway up
   ```
   
   Or use the [Railway Dashboard](https://railway.app/new):
   - Click "Deploy from GitHub repo"
   - Select your repository
   - Add environment variables
   - Deploy automatically!
   
   **Option B: Firebase**
   ```bash
   firebase deploy
   ```

---

## � Deploying to Vercel

Vercel is the recommended hosting platform for this project due to its seamless integration with React and automatic deployments.

### Method 1: Deploy via Vercel CLI

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   # Deploy to preview
   vercel
   
   # Deploy to production
   vercel --prod
   ```

### Method 2: Deploy via Vercel Dashboard (Easiest)

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "Ready for deployment"
   git push origin main
   ```

2. **Import to Vercel**
   - Go to [vercel.com/new](https://vercel.com/new)
   - Click "Import Project"
   - Select your Genesis repository
   - Vercel will auto-detect it as a Create React App

3. **Configure Environment Variables**
   
   In Vercel Dashboard > Project Settings > Environment Variables, add:
   ```
   REACT_APP_INFURA_ID=your_infura_project_id
   REACT_APP_COMETCHAT_APP_ID=your_cometchat_app_id
   REACT_APP_COMETCHAT_AUTH_KEY=your_cometchat_auth_key
   REACT_APP_COMETCHAT_REGION=your_cometchat_region
   REACT_APP_CONTRACT_ADDRESS=your_deployed_contract_address
   ```

4. **Deploy**
   - Click "Deploy"
   - Wait for build to complete
   - Your app is now live! 🎉

### Automatic Deployments

Once connected to GitHub:
- **Push to main branch** → Automatic production deployment
- **Push to other branches** → Preview deployments
- **Pull requests** → Preview URLs automatically generated

### Custom Domain (Optional)

1. Go to Project Settings > Domains
2. Add your custom domain
3. Update DNS records as instructed
4. SSL certificate is automatically provisioned

---

## �💡 Usage

### For Project Creators

1. **Connect Wallet**: Click "Connect Wallet" and approve Metamask connection
2. **Create Project**: Click "Create Project" button
3. **Fill Details**: 
   - Project title
   - Description
   - Funding goal (in ETH)
   - Campaign deadline
   - Upload project image
4. **Submit**: Confirm transaction in Metamask
5. **Manage**: Update or delete your project as needed

### For Backers

1. **Browse Projects**: Explore active crowdfunding campaigns
2. **View Details**: Click on any project to see full information
3. **Back Project**: 
   - Enter contribution amount
   - Confirm transaction in Metamask
4. **Track**: Monitor project progress and interact with the community
5. **Chat**: Use the integrated chat to discuss with creators and backers

---

## 📝 Smart Contract

The Genesis smart contract is built with Solidity and includes the following main functions:

### Key Functions

- `createProject()` - Launch a new crowdfunding campaign
- `updateProject()` - Modify project details
- `deleteProject()` - Remove a project (if no backers)
- `backProject()` - Contribute funds to a project
- `requestRefund()` - Claim refund if project fails
- `payoutProject()` - Release funds to project owner upon success
- `changeTax()` - Update platform fee (owner only)

### Contract Structure

```solidity
struct projectStruct {
    uint id;
    address owner;
    string title;
    string description;
    string imageURL;
    uint cost;
    uint raised;
    uint timestamp;
    uint expiresAt;
    uint backers;
    statusEnum status;
}
```

**View Contract**: [src/contracts/Genesis.sol](src/contracts/Genesis.sol)

---

## 📁 Project Structure

```
genesis/
├── public/                 # Static assets
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
├── src/
│   ├── abis/              # Smart contract ABIs
│   ├── components/        # React components
│   │   ├── Header.jsx
│   │   ├── Hero.jsx
│   │   ├── Projects.jsx
│   │   ├── ProjectDetails.jsx
│   │   ├── CreateProject.jsx
│   │   ├── UpdateProject.jsx
│   │   ├── BackProject.jsx
│   │   └── ...
│   ├── contracts/         # Solidity smart contracts
│   │   └── Genesis.sol
│   ├── services/          # Blockchain integration
│   │   └── blockchain.jsx
│   ├── store/             # State management
│   │   └── index.jsx
│   ├── views/             # Page components
│   │   ├── Home.jsx
│   │   └── Project.jsx
│   ├── App.jsx            # Main app component
│   ├── index.jsx          # Entry point
│   └── index.css          # Global styles
├── scripts/
│   └── deploy.js          # Deployment script
├── hardhat.config.js      # Hardhat configuration
├── tailwind.config.js     # Tailwind CSS config
├── package.json           # Dependencies
└── README.md             # Documentation
```

---

## 🤝 Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📚 Resources

### Official Documentation
- [Solidity Documentation](https://soliditylang.org/)
- [Hardhat Documentation](https://hardhat.org/getting-started/)
- [Ethers.js Documentation](https://docs.ethers.io/v5/)
- [React Documentation](https://reactjs.org/)
- [Tailwind CSS Documentation](https://tailwindcss.com/)

### Tools & Services
- [Metamask](https://metamask.io/) - Cryptocurrency wallet
- [Infura](https://infura.io/) - Ethereum API
- [CometChat](https://cometchat.com/) - Chat API
- [Remix IDE](https://remix.ethereum.org/) - Online Solidity IDE
- [Sepolia Faucet](https://sepoliafaucet.com/) - Test ETH

### Learning Resources
- [Full Tutorial](https://daltonic.github.io) - Step-by-step guide
- [Ethereum.org](https://ethereum.org/en/developers/) - Ethereum development
- [OpenZeppelin](https://docs.openzeppelin.com/) - Secure smart contracts

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 💬 Support

Having issues or questions? We're here to help!

- 📧 **Email**: Open an issue on GitHub
- 💬 **Issues**: [Create an issue](https://github.com/Daltonic/genesis/issues)
- 🌟 **Star this repo** if you find it helpful!

---

<div align="center">

**Made with ❤️ using Blockchain Technology**

[⬆ back to top](#-genesis---decentralized-crowdfunding-platform)

</div>