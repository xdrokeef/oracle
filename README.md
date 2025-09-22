# Prediction Market MVP

A decentralized prediction market application inspired by Polymarket, built with Solidity smart contracts and React frontend.

## Features

- **Binary Prediction Markets**: Create yes/no prediction markets
- **ETH Betting**: Place bets using Ethereum
- **Oracle Resolution**: Simple oracle system for market settlement
- **Proportional Payouts**: Winners receive proportional payouts from the total pool
- **Factory Pattern**: Deploy new markets through a factory contract
- **Web3 Integration**: MetaMask wallet connection and contract interaction

## Architecture

### Smart Contracts

- **PredictionMarketFactory**: Creates and tracks new prediction markets
- **PredictionMarket**: Individual market contract handling bets, settlement, and payouts
- **Oracle**: Simple oracle contract for market resolution

### Frontend

- **Next.js**: React framework with TypeScript
- **ethers.js**: Ethereum library for contract interaction
- **Tailwind CSS**: Utility-first CSS framework
- **MetaMask Integration**: Wallet connection and transaction signing

## Prerequisites

- Node.js 18+ and npm
- MetaMask browser extension
- Ethereum testnet (Sepolia) or local network
- Hardhat for smart contract development

## Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd prediction-market-mvp
   ```

2. **Install dependencies**
   ```bash
   npm install
   cd frontend && npm install
   cd ..
   ```

3. **Environment setup**
   ```bash
   cp env.example .env
   # Edit .env with your configuration
   ```

4. **Compile contracts**
   ```bash
   npm run compile
   ```

## Configuration

### Environment Variables

Create a `.env` file in the root directory:

```env
# Network Configuration
SEPOLIA_URL=https://sepolia.infura.io/v3/YOUR_INFURA_PROJECT_ID
PRIVATE_KEY=your_private_key_here

# Frontend Configuration (set after deployment)
NEXT_PUBLIC_FACTORY_ADDRESS=deployed_factory_address_here
NEXT_PUBLIC_ORACLE_ADDRESS=deployed_oracle_address_here
```

### Network Setup

- **Sepolia Testnet**: Get ETH from a faucet
- **Local Development**: Use `npm run node` to start local Hardhat network

## Deployment

### Deploy to Sepolia Testnet

1. **Configure environment**
   ```bash
   # Set your Infura project ID and private key in .env
   SEPOLIA_URL=https://sepolia.infura.io/v3/YOUR_PROJECT_ID
   PRIVATE_KEY=your_private_key
   ```

2. **Deploy contracts**
   ```bash
   npm run deploy:sepolia
   ```

3. **Update frontend configuration**
   ```bash
   # Copy deployed addresses to .env
   NEXT_PUBLIC_FACTORY_ADDRESS=deployed_factory_address
   NEXT_PUBLIC_ORACLE_ADDRESS=deployed_oracle_address
   ```

### Deploy to Local Network

1. **Start local node**
   ```bash
   npm run node
   ```

2. **Deploy contracts**
   ```bash
   npm run deploy:localhost
   ```

## Usage

### Running the Application

1. **Start frontend**
   ```bash
   cd frontend
   npm run dev
   ```

2. **Open browser**
   Navigate to `http://localhost:3000`

### Creating Markets

1. Connect your MetaMask wallet
2. Navigate to "Create Market" tab
3. Enter market description and end time
4. Submit transaction

### Placing Bets

1. Browse available markets
2. Click on a market to view details
3. Enter bet amount and select outcome
4. Confirm transaction

### Market Resolution

1. **Oracle Access**: Only authorized oracles can resolve markets
2. **Settlement**: Choose winning outcome (Yes/No) or invalidate
3. **Payouts**: Winners can claim proportional payouts

## Smart Contract Details

### PredictionMarket Contract

- **States**: Open, Settled, Invalid
- **Outcomes**: Yes (0), No (1)
- **Betting**: Users place ETH bets on outcomes
- **Settlement**: Oracle resolves with winning outcome
- **Payouts**: Proportional distribution based on pool size

### Factory Contract

- **Market Creation**: Deploy new prediction markets
- **Market Tracking**: Maintain list of all created markets
- **Access Control**: Only factory can create markets

### Oracle Contract

- **Authorization**: Manage authorized oracle addresses
- **Market Resolution**: Settle markets with outcomes
- **Invalidation**: Mark markets as invalid for refunds

## Testing

### Run Tests
```bash
npm test
```

### Local Testing
```bash
npm run node
npm run deploy:localhost
# Test with local frontend
```

## Security Features

- **Reentrancy Protection**: OpenZeppelin ReentrancyGuard
- **Access Control**: Oracle-only market resolution
- **Input Validation**: Comprehensive parameter checks
- **Emergency Functions**: Owner can withdraw funds if needed

## Frontend Features

- **Responsive Design**: Mobile-friendly interface
- **Real-time Updates**: Live market data and bet tracking
- **Transaction Management**: MetaMask integration
- **Error Handling**: User-friendly error messages
- **Loading States**: Visual feedback during transactions

## Deployment to Production

### Vercel Deployment

1. **Build frontend**
   ```bash
   cd frontend
   npm run build
   ```

2. **Deploy to Vercel**
   ```bash
   # Connect your GitHub repository to Vercel
   # Set environment variables in Vercel dashboard
   # Deploy automatically on push to main branch
   ```

### Environment Variables in Vercel

Set these in your Vercel project settings:
- `NEXT_PUBLIC_FACTORY_ADDRESS`
- `NEXT_PUBLIC_ORACLE_ADDRESS`

## Troubleshooting

### Common Issues

1. **MetaMask Connection Failed**
   - Ensure MetaMask is installed and unlocked
   - Check network configuration (Sepolia vs local)

2. **Transaction Failed**
   - Verify sufficient ETH balance
   - Check gas limits and network congestion

3. **Contract Not Found**
   - Verify contract addresses in environment
   - Ensure contracts are deployed to correct network

4. **Oracle Access Denied**
   - Check if user address is authorized oracle
   - Verify oracle contract deployment

### Debug Mode

Enable console logging for debugging:
```javascript
// In browser console
localStorage.setItem('debug', 'true')
```

## Contributing

1. Fork the repository
2. Create feature branch
3. Make changes and test thoroughly
4. Submit pull request

## License

MIT License - see LICENSE file for details

## Support

For issues and questions:
- Create GitHub issue
- Check documentation
- Review smart contract code

## Roadmap

- [ ] Multi-outcome markets
- [ ] Advanced AMM integration
- [ ] Liquidity provider rewards
- [ ] Cross-chain support
- [ ] Mobile app
- [ ] Social features
- [ ] Advanced analytics
# oracle
# oracle
