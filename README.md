# BitSocial Protocol

> **Decentralized Creator Economy & Social Governance on Bitcoin**

BitSocial is a next-generation social protocol that revolutionizes digital content creation through blockchain-secured social interactions, stake-weighted governance, and merit-based reward distribution. Built on Stacks Layer 2 and secured by Bitcoin's proof-of-work consensus.

## 🚀 Key Features

- **Bitcoin-Secured Social Layer** - Leverages Bitcoin's security for social interactions
- **Stake-Weighted Governance** - Economic alignment through STX staking requirements
- **Merit-Based Rewards** - Algorithmic content quality assessment and reward distribution
- **Anti-Sybil Mechanisms** - Stake requirements prevent spam and manipulation
- **Verifiable Reputation** - On-chain social capital building and tracking
- **Creator Monetization** - Direct BTC-denominated rewards for quality content

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    BitSocial Protocol                       │
│                  (Stacks Smart Contract)                    │
└─────────────────────┬───────────────────────────────────────┘
                      │
                      ▼
┌─────────────────────────────────────────────────────────────┐
│                 Bitcoin Network                             │
│              (Security & Finality)                         │
└─────────────────────────────────────────────────────────────┘

Frontend Applications
├── Web DApp (React/Next.js)
├── Mobile App (React Native)
└── CLI Tools (Node.js)
```

### Core Components

1. **Social Layer** - User profiles, following relationships, reputation tracking
2. **Content Layer** - Content creation, metadata storage, quality assessment
3. **Economic Layer** - Staking mechanisms, reward pools, token transfers
4. **Governance Layer** - Voting systems, protocol parameters, admin functions

## 📊 Contract Architecture

### Data Structures

```
Users Map
├── reputation-score: uint
├── total-content: uint
├── total-earnings: uint
├── stake-amount: uint
├── last-action-block: uint
├── verified: bool
└── join-block: uint

Content Map
├── creator: principal
├── content-hash: string-ascii(64)
├── title: string-utf8(100)
├── category: string-ascii(20)
├── timestamp: uint
├── total-votes: uint
├── positive-votes: uint
├── quality-score: uint
├── reward-claimed: bool
└── stake-backing: uint

Votes Map
├── vote-type: bool
├── stake-weight: uint
└── timestamp: uint
```

### Function Categories

**User Management**

- `register-user` - Initialize user profile
- `stake-tokens` - Lock STX for platform participation
- `unstake-tokens` - Withdraw staked tokens

**Content Operations**

- `create-content` - Publish content with stake backing
- `vote-content` - Cast weighted votes on content
- `claim-content-rewards` - Withdraw earned rewards

**Social Features**

- `follow-user` - Build social connections
- `unfollow-user` - Remove social connections

**Query Functions**

- `get-user-profile` - Retrieve user data
- `get-content-details` - Fetch content information
- `calculate-trust-score` - Compute user trust metrics

## 🔄 Data Flow

### Content Creation Flow

```
1. User Stakes STX → 2. Create Content → 3. Community Votes → 4. Quality Assessment → 5. Reward Distribution
```

### Reputation System Flow

```
User Actions → Reputation Updates → Trust Score Calculation → Voting Weight Adjustment
```

### Economic Flow

```
Stake Deposit → Content Backing → Vote Weighting → Quality Scoring → Reward Calculation → Token Distribution
```

## 🛠️ Technical Specifications

### Smart Contract Details

- **Language:** Clarity (Stacks)
- **Blockchain:** Stacks Layer 2
- **Security:** Bitcoin-anchored
- **Token Standard:** STX (native Stacks token)

### Key Parameters

- **Minimum Stake:** 1 STX (1,000,000 microSTX)
- **Platform Fee:** 0.5% (50/10000)
- **Starting Reputation:** 100 points
- **Quality Score Range:** 0-1000 points

### Security Features

- **Input Validation** - Comprehensive parameter checking
- **Access Control** - Owner-only admin functions
- **Anti-Sybil** - Stake requirements for participation
- **Audit Trail** - Complete reputation change history

## 🚦 Getting Started

### Prerequisites

- Stacks CLI
- STX tokens for staking
- Stacks wallet (Hiro, Xverse, etc.)

### Deployment

```bash
# Deploy to testnet
clarinet deploy --testnet

# Deploy to mainnet
clarinet deploy --mainnet
```

### Integration

```javascript
// Example: Register user
await contractCall({
  contractAddress: 'SP2...',
  contractName: 'bitsocial-protocol',
  functionName: 'register-user',
  functionArgs: [],
});

// Example: Create content
await contractCall({
  contractAddress: 'SP2...',
  contractName: 'bitsocial-protocol',
  functionName: 'create-content',
  functionArgs: [
    stringAsciiCV('content-hash-here'),
    stringUtf8CV('My Awesome Content'),
    stringAsciiCV('tech'),
    uintCV(500000) // 0.5 STX stake
  ],
});
```

## 📈 Economic Model

### Staking Economics

- **Creator Stakes** - Required for content publishing
- **Voter Stakes** - Influence voting weight
- **Reputation Bonuses** - Higher reputation = more influence

### Reward Distribution

- **Quality-Based** - Higher quality content earns more
- **Community-Driven** - Peer validation determines rewards
- **Algorithmic** - Transparent, programmable distribution

### Fee Structure

- **Platform Fee:** 0.5% on reward distributions
- **Gas Fees:** Standard Stacks transaction costs
- **Staking Costs:** User-defined stake amounts

## 🔒 Security Considerations

### Implemented Protections

- **Sybil Resistance** - Stake requirements prevent fake accounts
- **Self-Voting Prevention** - Users cannot vote on own content
- **Double-Voting Prevention** - One vote per user per content
- **Input Sanitization** - Comprehensive validation on all inputs

### Recommended Practices

- Regular security audits
- Multi-signature admin controls
- Gradual parameter adjustments
- Community governance integration

## 🛣️ Roadmap

### Phase 1: Core Protocol ✅

- Basic social features
- Content creation and voting
- Reputation system
- Reward distribution

### Phase 2: Enhanced Features

- NFT integration
- Creator subscriptions
- Advanced analytics
- Mobile applications

### Phase 3: Ecosystem Growth

- Developer APIs
- Third-party integrations
- Cross-chain bridges
- DAO governance

## 🤝 Contributing

We welcome contributions from the community! Please see our [Contributing Guidelines](CONTRIBUTING.md) for details on:

- Code style standards
- Testing requirements
- Pull request process
- Community guidelines

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
