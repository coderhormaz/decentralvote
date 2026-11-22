# DecentralVote — Voting on Base

A decentralised voting dApp on the Base network. One wallet, one vote: connect MetaMask, pick one of three candidates, and the vote is recorded by the `SimpleVoting.sol` contract. Includes a demo mode, results charts, and a Supabase backend alongside the on-chain vote.

## Features

- `SimpleVoting.sol` contract with 3 candidates — one vote per address, enforced on-chain
- MetaMask wallet connection
- Demo mode, so you can try the flow without a real deployment
- Results charts for the live vote counts
- Supabase integration alongside the contract data

## Tech Stack

- Vite, React, TypeScript
- Solidity, Hardhat
- ethers / wallet integration via MetaMask, on Base
- Supabase

## Getting Started

Prerequisites: Node.js and npm, and MetaMask if you want to vote against a real deployment.

> **Note:** the code is nested one level down, in a subfolder with the same name as this repository. Run the commands inside that folder.

```bash
cd blockchain-based-voting-system-on-base-mainnet-main
npm install
npm run dev
```

### Environment variables

```bash
cp .env.example .env
```

Fill in your own values in `.env` (your Supabase and contract configuration) — never commit real keys.

## Project Structure

```text
blockchain-based-voting-system-on-base-mainnet-main/   # the actual app — Vite project, contracts and Hardhat config inside
```

## Notes

- Votes are one-per-address by design; to test voting again you'll need a different wallet address.
- Use demo mode first if you just want to see the UI and flow.
