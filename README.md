# EVM Sniper Bot

A sophisticated, high-performance EVM sniper bot with a premium Black & Fuschia themed frontend interface.

## Features

- 🎯 **Multi-Chain Support**: Ethereum, Base, and Avalanche
- ⚡ **Real-Time Monitoring**: WebSocket-based liquidity detection
- 🎨 **Premium UI**: Black & Fuschia theme with glassmorphism effects
- 📊 **Live Dashboard**: Real-time profit tracking and network statistics
- 🔄 **Copy Trading**: Follow and mirror successful traders
- 💼 **Wallet Management**: Multi-wallet support with group organization
- 🛡️ **MEV Protection**: Flashbots integration for frontrunning protection

## Project Structure

```
evm-sniper-bot/
├── backend/          # Node.js backend with WebSocket server
│   ├── src/
│   │   ├── core/     # Core sniper logic
│   │   ├── services/ # Blockchain services
│   │   └── index.ts  # Entry point
│   └── package.json
├── frontend/         # Next.js frontend
│   ├── src/
│   │   ├── app/      # Next.js app directory
│   │   └── components/ # React components
│   └── package.json
└── README.md
```

## Setup

### Backend

```bash
cd backend
npm install
cp .env.example .env
# Edit .env with your configuration
npm run dev
```

### Frontend

```bash
cd frontend
npm install
npm run dev
```

## Environment Variables

See `.env.example` files in both `backend` and `frontend` directories.

**Important**: Never commit your `.env` file with real private keys or API keys!

## Tech Stack

### Backend
- Node.js + TypeScript
- Fastify (HTTP server)
- WebSocket (real-time communication)
- Viem (Ethereum library)
- Better-SQLite3 (database)

### Frontend
- Next.js 16 (React framework)
- Tailwind CSS v4 (styling)
- Framer Motion (animations)
- Recharts (data visualization)
- Lucide React (icons)

## Theme

The frontend features a unique **Black & Fuschia** color scheme with:
- Pure black background (#000000)
- Fuschia primary color (#FF00FF)
- Neon glow effects
- Glassmorphism UI elements
- Smooth animations

## Security

⚠️ **WARNING**: This bot handles private keys and executes transactions. Use at your own risk.

- Never share your private keys
- Test thoroughly on testnets before using on mainnet
- Use dedicated wallets with limited funds
- Enable MEV protection when possible

## License

MIT

## Disclaimer

This software is for educational purposes only. Cryptocurrency trading carries significant risk. Always do your own research and never invest more than you can afford to lose.
