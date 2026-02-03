<div align="center">

# 🌌 GENESIS

### *Revolutionizing Crowdfunding Through Blockchain*

<img src="./screenshots/0.gif" alt="Genesis Banner" width="100%"/>

<br/>

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Visit_Now-00C853?style=for-the-badge)](https://genesis-production-4f5c.up.railway.app)
[![GitHub Stars](https://img.shields.io/github/stars/lemayan/GENESIS?style=for-the-badge&logo=github&color=yellow)](https://github.com/lemayan/GENESIS)
[![License](https://img.shields.io/badge/license-MIT-blue.svg?style=for-the-badge)](LICENSE)

<br/>

**The future of transparent, trustless crowdfunding is here.**  
Built with Solidity, React, and Web3 technology.

<br/>

[![Solidity](https://img.shields.io/badge/Solidity-^0.8.7-363636?style=flat-square&logo=solidity&logoColor=white)](https://soliditylang.org/)
[![React](https://img.shields.io/badge/React-17.0.2-61DAFB?style=flat-square&logo=react&logoColor=white)](https://reactjs.org/)
[![Hardhat](https://img.shields.io/badge/Hardhat-2.10.1-FFF100?style=flat-square&logo=hardhat&logoColor=black)](https://hardhat.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38B2AC?style=flat-square&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)
[![Ethereum](https://img.shields.io/badge/Ethereum-Blockchain-3C3C3D?style=flat-square&logo=ethereum&logoColor=white)](https://ethereum.org/)

<br/>

[📖 Documentation](#-table-of-contents) • [🎯 Features](#-key-features) • [🚀 Quick Start](#-quick-start) • [💻 Demo](#-live-demo)

</div>

<br/>

---

<br/>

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

## 🎯 What is GENESIS?

<table>
<tr>
<td width="50%">

### The Problem 🤔

Traditional crowdfunding platforms:
- 💸 Charge high fees (5-10%)
- 🔒 Lack transparency
- 🌍 Limit global access
- ⏱️ Slow fund releases
- 🏦 Centralized control

</td>
<td width="50%">

### Our Solution ✨

GENESIS leverages blockchain to provide:
- 💰 **Low fees** - Only network gas costs
- 🔍 **Full transparency** - Every transaction visible
- 🌐 **Global reach** - Anyone, anywhere
- ⚡ **Instant payouts** - Automated by smart contracts
- 🔓 **Decentralized** - No middlemen

</td>
</tr>
</table>

<br/>

<div align="center">

### 🎬 See GENESIS in Action

<img src="./screenshots/1.gif" alt="Project Backing Demo" width="80%"/>

</div>

<br/>

---

<br/>

## ✨ Key Features

<div align="center">

### 🎨 For Project Creators

</div>

```
🚀 Launch Campaigns      📊 Real-Time Analytics     💰 Direct Fund Access
📝 Rich Descriptions     🖼️  Image Galleries        ⚙️  Full Control
⏰ Custom Deadlines      ✏️  Live Updates           🎯 Goal Tracking
```

<div align="center">

### 💎 For Backers

</div>

```
💳 Easy Crypto Payments  🔒 Secure Transactions    🔄 Refund Protection
👥 Community Access      💬 Live Chat              📈 Progress Tracking
🌟 Discover Projects     🎁 Support Innovation     🤝 Direct Connection
```

<div align="center">

### 🛡️ Smart Contract Powers

</div>

<table align="center">
<tr>
<td align="center" width="33%">

**⚡ Automation**

Automatic fund distribution when goals are met

</td>
<td align="center" width="33%">

**🔍 Transparency**

All transactions permanently recorded on-chain

</td>
<td align="center" width="33%">

**🔐 Security**

Immutable code ensures fund safety

</td>
</tr>
</table>

<br/>

---

<br/>

## 🛠️ Technology Stack

<div align="center">

### Built with Cutting-Edge Technologies

<br/>

<table>
<tr>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/react-colored.svg" width="48" height="48" alt="React" />
<br/><strong>React</strong>
<br/><sub>UI Framework</sub>
</td>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/solidity-colored.svg" width="48" height="48" alt="Solidity" />
<br/><strong>Solidity</strong>
<br/><sub>Smart Contracts</sub>
</td>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/ethereum-colored.svg" width="48" height="48" alt="Ethereum" />
<br/><strong>Ethereum</strong>
<br/><sub>Blockchain</sub>
</td>
<td align="center" width="25%">
<img src="https://raw.githubusercontent.com/danielcranney/readme-generator/main/public/icons/skills/tailwindcss-colored.svg" width="48" height="48" alt="Tailwind" />
<br/><strong>Tailwind CSS</strong>
<br/><sub>Styling</sub>
</td>
</tr>
</table>

<br/>

</div>

### 🎨 Frontend Layer
```javascript
React 17          // Modern UI framework
React Router v6   // Seamless navigation
Tailwind CSS      // Beautiful, responsive design
Ethers.js         // Web3 integration
React Toastify    // Smooth notifications
```

### ⛓️ Blockchain Layer
```solidity
Solidity ^0.8.7   // Secure smart contracts
Hardhat          // Development & testing environment
OpenZeppelin     // Battle-tested contract libraries
Metamask         // Wallet connection
Infura           // Ethereum node access
```

### 🚀 Infrastructure
```yaml
CometChat:    Real-time messaging
Railway:      Cloud deployment
IPFS:         Decentralized storage
Firebase:     Alternative hosting
```

<br/>

---

<br/>

## 🏗️ Architecture

<div align="center">

### How GENESIS Works

<br/>

```mermaid
graph TB
    A[👤 User Interface] -->|Interact| B[⚛️ React Frontend]
    B -->|Web3 Calls| C[🔗 Ethers.js]
    C -->|Transactions| D[🌐 Ethereum Network]
    D -->|Smart Contract| E[📝 Genesis Contract]
    E -->|State Updates| D
    D -->|Events| C
    C -->|UI Updates| B
    
    F[💬 CometChat] -.->|Real-time Chat| A
    G[🗄️ IPFS] -.->|Media Storage| B
    
    style A fill:#61DAFB,stroke:#333,stroke-width:2px
    style E fill:#363636,stroke:#FFF,stroke-width:2px,color:#FFF
    style D fill:#627EEA,stroke:#333,stroke-width:2px,color:#FFF
```

</div>

<br/>

<table>
<tr>
<td width="33%" align="center">

### 🎨 **Frontend**
React + Tailwind CSS  
Beautiful, responsive UI

</td>
<td width="33%" align="center">

### ⛓️ **Blockchain**
Solidity Smart Contracts  
Trustless execution

</td>
<td width="33%" align="center">

### 🔌 **Integration**
Ethers.js + Web3  
Seamless connectivity

</td>
</tr>
</table>

<br/>

---

<br/>

## 🚀 Quick Start

<div align="center">

### Get GENESIS Running in 5 Minutes! ⚡

</div>

### 📋 Prerequisites

<table>
<tr>
<td width="50%">

**Required Tools**
- ✅ Node.js v14+
- ✅ Yarn or npm
- ✅ Git
- ✅ MetaMask wallet

</td>
<td width="50%">

**Recommended**
- 💡 VS Code
- 💡 Infura account
- 💡 Some test ETH (free)
- 💡 Basic blockchain knowledge

</td>
</tr>
</table>

### 📥 Installation

<details>
<summary><b>Step 1: Clone & Install</b> 👆 Click to expand</summary>

<br/>

```bash
# Clone the repository
git clone https://github.com/lemayan/GENESIS.git
cd GENESIS

# Install dependencies
yarn install
# or
npm install
```

<div align="center">

**✅ Dependencies installed!**

</div>

</details>

### ⚙️ Configuration

<details>
<summary><b>Step 2: Environment Setup</b> 👆 Click to expand</summary>

<br/>

Create a `.env` file in the root directory:

```env
ENDPOINT_URL=https://sepolia.infura.io/v3/YOUR_INFURA_PROJECT_ID
SECRET_KEY=your_wallet_mnemonic_phrase
DEPLOYER_KEY=your_wallet_private_key
```

#### 🔑 Get Your API Keys

| Service | Purpose | Sign Up Link |
|---------|---------|--------------|
| 🌐 **Infura** | Ethereum node access | [infura.io](https://infura.io/) |
| 💬 **CometChat** | Real-time messaging | [cometchat.com](https://cometchat.com/) |
| 💰 **Sepolia Faucet** | Free test ETH | [sepoliafaucet.com](https://sepoliafaucet.com/) |

<div align="center">

**🎉 Configuration complete!**

</div>

</details>

### 🚀 Deployment

<details>
<summary><b>Step 3: Deploy Smart Contract</b> 👆 Click to expand</summary>

<br/>

```bash
# Compile smart contracts
npx hardhat compile

# Deploy to Sepolia testnet
npx hardhat run scripts/deploy.js --network sepolia
```

> 📝 **Note:** Copy the deployed contract address to `src/abis/contractAddress.json`

<div align="center">

**✅ Smart contract deployed!**

</div>

</details>

<details>
<summary><b>Step 4: Launch Application</b> 👆 Click to expand</summary>

<br/>

```bash
# Start development server
yarn start
# or
npm start
```

<div align="center">

🎉 **Your app is running at** [http://localhost:3000](http://localhost:3000)

</div>

</details>

<details>
<summary><b>Step 5: Deploy to Production (Optional)</b> 👆 Click to expand</summary>

<br/>

#### 🚂 Option A: Railway (Recommended)

```bash
npm i -g @railway/cli
railway login
railway up
```

Or use the [Railway Dashboard](https://railway.app/new) for one-click deployment!

#### 🔥 Option B: Firebase

```bash
firebase deploy
```

#### ▲ Option C: Vercel

```bash
npm i -g vercel
vercel --prod
```

<div align="center">

**🌐 Your dApp is now live!**

</div>

</details>

<br/>

---

<br/>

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

## � Usage Guide

<div align="center">

### 🎯 How to Use GENESIS

</div>

<table>
<tr>
<td width="50%">

### 🎨 **For Creators**

1. **🔌 Connect Wallet**  
   Connect MetaMask to get started

2. **📝 Create Project**  
   Fill in your project details:
   - Title & description
   - Funding goal (ETH)
   - Campaign deadline
   - Upload images

3. **🚀 Launch Campaign**  
   Confirm the transaction

4. **📊 Manage & Track**  
   Monitor backers and funding progress

5. **💰 Receive Funds**  
   Automatically when goal is met!

</td>
<td width="50%">

### 💎 **For Backers**

1. **🔍 Discover Projects**  
   Browse active campaigns

2. **👀 Research**  
   View project details and goals

3. **💳 Back a Project**  
   - Enter contribution amount
   - Confirm transaction in MetaMask

4. **💬 Engage**  
   Chat with creators and community

5. **🔄 Get Refunded**  
   Automatic refunds if goal not met

</td>
</tr>
</table>

<br/>

---

<br/>

## 📝 Smart Contract

<div align="center">

### The Heart of GENESIS ⛓️

</div>

The Genesis smart contract powers all platform operations with trustless, transparent code.

### 🔧 Key Functions

<table>
<tr>
<td width="50%">

**Creator Functions**
```solidity
createProject()   // Launch campaign
updateProject()   // Modify details
deleteProject()   // Remove campaign
payoutProject()   // Claim funds
```

</td>
<td width="50%">

**Backer Functions**
```solidity
backProject()     // Contribute ETH
requestRefund()   // Claim refund
getBackers()      // View supporters
getProjects()     // Browse campaigns
```

</td>
</tr>
</table>

### 📊 Contract Data Structure

```solidity
struct ProjectStruct {
    uint id;              // Unique identifier
    address owner;        // Creator's wallet
    string title;         // Project name
    string description;   // Full details
    string imageURL;      // Project image
    uint cost;           // Funding goal
    uint raised;         // Current funds
    uint timestamp;      // Creation time
    uint expiresAt;      // Deadline
    uint backers;        // Supporter count
    statusEnum status;   // OPEN/APPROVED/PAIDOUT/DELETED
}
```

<div align="center">

📜 **[View Full Contract](src/contracts/Genesis.sol)** | 🔍 **[View on Etherscan](#)**

</div>

<br/>

---

<br/>

## 📁 Project Structure

```
📦 GENESIS/
│
├── 📂 public/                    # Static assets
│   ├── index.html
│   ├── manifest.json
│   └── robots.txt
│
├── 📂 src/
│   ├── 📂 abis/                  # Smart contract interfaces
│   │   ├── contractAddress.json
│   │   └── Genesis.json
│   │
│   ├── 📂 components/            # React components
│   │   ├── Header.jsx           # Navigation bar
│   │   ├── Hero.jsx             # Landing section
│   │   ├── Projects.jsx         # Project grid
│   │   ├── ProjectDetails.jsx   # Detail view
│   │   ├── CreateProject.jsx    # Creation form
│   │   ├── UpdateProject.jsx    # Edit form
│   │   ├── BackProject.jsx      # Backing modal
│   │   └── ProjectBackers.jsx   # Supporter list
│   │
│   ├── 📂 contracts/             # Solidity smart contracts
│   │   └── Genesis.sol          # Main contract
│   │
│   ├── 📂 services/              # Blockchain integration
│   │   └── blockchain.jsx       # Web3 logic
│   │
│   ├── 📂 store/                 # State management
│   │   └── index.jsx            # Global store
│   │
│   ├── 📂 views/                 # Page components
│   │   ├── Home.jsx             # Homepage
│   │   └── Project.jsx          # Project page
│   │
│   ├── App.jsx                  # Main application
│   ├── index.jsx                # Entry point
│   └── index.css                # Global styles
│
├── 📂 scripts/
│   └── deploy.js                # Deployment script
│
├── ⚙️ hardhat.config.js         # Hardhat configuration
├── 🎨 tailwind.config.js        # Tailwind CSS config
├── 📦 package.json              # Dependencies
└── 📖 README.md                 # Documentation
```

<br/>

---

<br/>

## 🤝 Contributing

<div align="center">

### Join the GENESIS Community! 🌟

</div>

We welcome contributions from developers worldwide! Every contribution helps make GENESIS better.

<table>
<tr>
<td width="33%" align="center">

### 🐛 **Bug Reports**
Found an issue?  
[Open an issue](https://github.com/lemayan/GENESIS/issues)

</td>
<td width="33%" align="center">

### 💡 **Feature Ideas**
Have a suggestion?  
[Share your idea](https://github.com/lemayan/GENESIS/discussions)

</td>
<td width="33%" align="center">

### 🔧 **Pull Requests**
Want to code?  
Fork & submit a PR!

</td>
</tr>
</table>

### 📝 How to Contribute

```bash
# 1. Fork & Clone
git clone https://github.com/YOUR_USERNAME/GENESIS.git

# 2. Create Feature Branch
git checkout -b feature/AmazingFeature

# 3. Make Changes & Commit
git commit -m "✨ Add AmazingFeature"

# 4. Push to Branch
git push origin feature/AmazingFeature

# 5. Open Pull Request 🎉
```

<br/>

---

<br/>

## 📚 Resources & Learning

<div align="center">

### 🎓 Master Web3 Development

</div>

<table>
<tr>
<td width="33%">

#### 📖 **Documentation**
- [Solidity Docs](https://soliditylang.org/)
- [Hardhat Guide](https://hardhat.org/getting-started/)
- [Ethers.js Docs](https://docs.ethers.io/v5/)
- [React Docs](https://reactjs.org/)
- [Tailwind CSS](https://tailwindcss.com/)

</td>
<td width="33%">

#### 🛠️ **Tools**
- [MetaMask](https://metamask.io/)
- [Infura](https://infura.io/)
- [Remix IDE](https://remix.ethereum.org/)
- [Sepolia Faucet](https://sepoliafaucet.com/)
- [Etherscan](https://etherscan.io/)

</td>
<td width="33%">

#### 📚 **Learning**
- [Ethereum.org](https://ethereum.org/en/developers/)
- [OpenZeppelin](https://docs.openzeppelin.com/)
- [Web3 University](https://www.web3.university/)
- [CryptoZombies](https://cryptozombies.io/)
- [Alchemy University](https://university.alchemy.com/)

</td>
</tr>
</table>

<br/>

---

<br/>

## 📄 License

<div align="center">

This project is licensed under the **MIT License**

See [LICENSE](LICENSE) for more information.

---

**Free to use, modify, and distribute** • Built with 💙 for the Web3 community

</div>

<br/>

---

<br/>

## 💬 Support & Community

<div align="center">

### Need Help? We're Here! 🚀

<br/>

[![GitHub Issues](https://img.shields.io/github/issues/lemayan/GENESIS?style=for-the-badge)](https://github.com/lemayan/GENESIS/issues)
[![GitHub Discussions](https://img.shields.io/github/discussions/lemayan/GENESIS?style=for-the-badge)](https://github.com/lemayan/GENESIS/discussions)
[![GitHub Stars](https://img.shields.io/github/stars/lemayan/GENESIS?style=for-the-badge)](https://github.com/lemayan/GENESIS/stargazers)

<br/>

<table>
<tr>
<td align="center" width="33%">

### 🐛 **Bug Reports**
Found a bug?  
[Create an issue](https://github.com/lemayan/GENESIS/issues/new)

</td>
<td align="center" width="33%">

### 💭 **Discussions**
Have questions?  
[Start a discussion](https://github.com/lemayan/GENESIS/discussions)

</td>
<td align="center" width="33%">

### ⭐ **Show Support**
Like GENESIS?  
[Star this repo](https://github.com/lemayan/GENESIS)!

</td>
</tr>
</table>

<br/>

---

<br/>

### 🙏 Special Thanks

Built with inspiration from the amazing Web3 community and powered by:
- **Ethereum Foundation** for blockchain technology
- **OpenZeppelin** for secure contract libraries
- **All contributors** who make this project possible

<br/>

---

<br/>

<div align="center">

## 🌌 **Made with ❤️ and ⛓️ by the Web3 Community**

<br/>

**Transform crowdfunding, one block at a time.**

<br/>

[![Live Demo](https://img.shields.io/badge/🚀_Try_GENESIS-Live_Demo-00C853?style=for-the-badge)](https://genesis-production-4f5c.up.railway.app)
[![GitHub](https://img.shields.io/badge/GitHub-Repository-181717?style=for-the-badge&logo=github)](https://github.com/lemayan/GENESIS)

<br/>

[⬆️ Back to Top](#-genesis)

</div>