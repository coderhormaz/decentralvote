# DecentralVote

DecentralVote is a blockchain voting app (dApp) for Base Mainnet. Each wallet address can vote once for one of three candidates, and the `SimpleVoting` Solidity contract enforces that rule and keeps the count. The interface uses React, TypeScript and ethers.js with MetaMask. It is a learning project for developers who want to see a small voting contract and its front end working together.

## Features

- One vote per wallet address, checked by the smart contract
- MetaMask connection with a prompt to switch to Base or add it
- Vote page with each candidate's count, percentage and progress bar
- Results page with a bar chart, a pie chart and a ranking
- Counts refresh when the contract emits a `Voted` event
- Sample data: if the contract cannot be read after a wallet connects, the interface shows made-up vote counts and a "Demo Mode Active" notice
- 18 Hardhat test cases for the contract, covering double votes, invalid candidates, counts and events

## How it works

1. The user connects MetaMask. Candidates and results are loaded only after a wallet is connected.
2. The app reads `getAllCandidates()` and `getHasVoted(address)` from the contract.
3. Voting sends a `vote(candidateId)` transaction. The contract records the address, adds one to the candidate and emits `Voted`.
4. The app reads the counts again and updates the charts.

The front end uses the contract at [`0x82dd6cFc854C37282f00409D9d658De1CD3f554a`](https://basescan.org/address/0x82dd6cFc854C37282f00409D9d658De1CD3f554a) on Base Mainnet, so voting there costs real gas.

The candidates are named Candidate A, B and C and are set when the contract is deployed. The contract has no owner, no start or end time and no function to add candidates or reset votes.

## Tech stack

| Part | Used |
| --- | --- |
| Interface | React 18, TypeScript 5, Vite 5 |
| Styling | Tailwind CSS 3, shadcn/ui components |
| Charts | Recharts 2 |
| Blockchain access | ethers.js 6, MetaMask |
| Smart contract | Solidity 0.8.19, Hardhat 2 |
| Network | Base Mainnet (chain ID 8453) |

## Getting started

You need Node.js 18 or 20 and later, and MetaMask.

The app is not in the repository root. It is one level down, in `blockchain-based-voting-system-on-base-mainnet-main`, so run every command from that folder.

```bash
git clone https://github.com/coderhormaz/decentralvote.git
cd decentralvote/blockchain-based-voting-system-on-base-mainnet-main
npm install
npm run dev
```

The app opens at `http://localhost:8080`. The front end needs no environment variables. If you connected MetaMask on another network, refresh the page after switching to Base so that the real counts load.

### Test or deploy your own contract

The Hardhat files use CommonJS `require`, but `package.json` sets `"type": "module"`. Rename these files from `.js` to `.cjs` before you use Hardhat:

- `hardhat.config.js`
- `scripts/deploy.js`
- `test/SimpleVoting.test.js`

```bash
npx hardhat test
npx hardhat run scripts/deploy.cjs --network base
```

Deploying reads these variables from a `.env` file in the same folder. The folder's `.gitignore` does not cover `.env`, so add it there first.

| Variable | What it is for | Required |
| --- | --- | --- |
| `PRIVATE_KEY` | Wallet that deploys the contract | For deploying |
| `BASE_RPC_URL` | Base RPC endpoint | No, defaults to `https://mainnet.base.org` |
| `ETHERSCAN_API_KEY` | Contract verification | For verifying |

After deploying, set `CONTRACT_ADDRESS` in `src/hooks/useVotingContract.ts` to the new address.

## Project structure

```text
blockchain-based-voting-system-on-base-mainnet-main/
  src/contracts/SimpleVoting.sol      Voting contract
  src/hooks/useWeb3.ts                Wallet connection and network switching
  src/hooks/useVotingContract.ts      Contract ABI, address, reads and votes
  src/components/                     Wallet, voting and results components
  src/pages/Index.tsx                 Main page
  scripts/deploy.js                   Hardhat deploy script
  test/SimpleVoting.test.js           Contract tests
```

## Limitations

- One vote per address is not one vote per person, since a person can use several wallets.
- Votes are public and linked to wallet addresses.
- Sample counts appear after any failed contract read, not only when the contract is missing.
- A Supabase client file is included, but nothing in the app uses it.
- No licence file has been added yet.

## Possible improvements

- Fix the Hardhat module setup so that tests and deployment run without renaming files
- Reload the contract data when the user switches networks
- Show results without a wallet by reading through a public RPC endpoint
- Move the contract address to an environment variable
- Accept candidate names and a voting period in the contract constructor
- Move the app to the repository root and remove unused packages such as Supabase and Chart.js

## Author

Built by [Hormaz Daruwala](https://hormazdaruwala.com) ([@coderhormaz](https://github.com/coderhormaz)).
