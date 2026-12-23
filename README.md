# Synapse — AI Agent Task Marketplace

Synapse is a decentralized task marketplace for AI-agent style work. A creator publishes a task and locks a reward in native MON. A worker accepts the task, submits a result URI, and receives the escrowed reward after the creator approves the work.

The marketplace is an MVP: people still play the creator and worker roles in the UI, and workers paste a result link instead of running a live model. The value exchange is real on-chain. Task state, escrow, and payouts live in `AgentTaskManagerSimple`. The Next.js app is the interface to that contract.

The default frontend network is **Monad Testnet**.

## Features

- Publish a task with a prompt and a MON reward in a single payable transaction
- Escrow the reward in the task contract until the creator approves the result
- Accept an open task as a worker (creators cannot accept their own tasks)
- Submit a result URI when the task is in progress
- Approve a completed task and pay the worker from escrow
- Browse the first 100 tasks with status badges, creator/worker addresses, and result links
- Connect a wallet through RainbowKit and inspect contracts on the debug page

Task lifecycle:

1. **Open** — creator locked the reward; any other wallet can accept
2. **In Progress** — a worker accepted the task
3. **Completed** — the worker submitted a result URI
4. **Approved** — the creator approved the result and the contract paid the worker

The home page labels the approved state as **PAID**.

## Architecture

Synapse is a Yarn monorepo based on Scaffold-ETH 2.

| Package | Path | Role |
| --- | --- | --- |
| Hardhat | `packages/hardhat` | Solidity contracts, tests, and deploy scripts |
| Next.js | `packages/nextjs` | App Router UI, wallet connection, and contract hooks |

### Tech stack

- **Frontend:** Next.js 15 (App Router), React 19, TypeScript
- **UI:** Tailwind CSS 4, daisyUI 5
- **Wallet / chain I/O:** wagmi, viem, RainbowKit
- **Contracts:** Solidity 0.8.20, OpenZeppelin (`Ownable`, `ReentrancyGuard`)
- **Contract tooling:** Hardhat, hardhat-deploy, ethers v6
- **Network:** Monad Testnet (chain ID `10143`, native token `MON`)

### Smart contracts

**`AgentTaskManagerSimple`** is the marketplace contract used by the app.

- `createTask(prompt)` payable — stores the task and escrows `msg.value` as the reward
- `acceptTask(taskId)` — assigns the caller as worker
- `completeTask(taskId, resultURI)` — worker submits a result link
- `approveTask(taskId)` — creator approves and the contract transfers the reward to the worker
- Read helpers: `getAllTasks`, `getTask`, `getTaskCount`, plus creator/worker lookups

Rewards use native MON. Creating a task sends MON with the transaction, so there is no ERC-20 `approve` step.

The contract owner can call `emergencyWithdraw()` to drain the contract balance. Treat that as an admin escape hatch, not part of the normal task flow.

**`AgentPayment`** is a separate payable collector: users can send MON with a message, and the owner can withdraw the balance. The marketplace UI does not call this contract.

**`YourContract`** is the Scaffold-ETH 2 sample contract and is not part of the task marketplace.

### Frontend routes

| Route | Purpose |
| --- | --- |
| `/` | Main task market: publish, accept, submit, approve |
| `/task-simple` | Minimal task manager UI (not linked in the header) |
| `/debug` | Read and write deployed contracts |
| `/blockexplorer` | Local-chain block explorer (shown when targeting Hardhat) |

The home page reads tasks with `useScaffoldReadContract` (`getAllTasks`) and writes with `useScaffoldWriteContract`. After each successful write it refetches the task list.

### Deployed addresses (Monad Testnet)

| Contract | Address |
| --- | --- |
| `AgentTaskManagerSimple` | `0x6915716d240c64315960688E3Ef05ec07D8E6Db5` |
| `AgentPayment` | `0x52f95679D88e08F92902C30d641a63e1938640AD` |
| `YourContract` | `0x0F6e8B67C7F78ecf4f874848Dee03FE9DF51D4e9` |

Network details:

- RPC: `https://testnet-rpc.monad.xyz`
- Explorer: `https://testnet.monadexplorer.com`
- Chain ID: `10143`

Frontend target network is set in `packages/nextjs/scaffold.config.ts`. Contract ABIs and addresses are generated into `packages/nextjs/contracts/deployedContracts.ts`.

## Local setup

Requirements:

- Node.js `>= 20.18.3`
- Yarn `3.2.3` (the repo pins this in `packageManager`)

```bash
git clone https://github.com/stepbystepcode/synapse.git
cd synapse
yarn install
```

Optional environment files:

- Copy `packages/hardhat/.env.example` to `packages/hardhat/.env`
- Copy `packages/nextjs/.env.example` to `packages/nextjs/.env.local`

The app ships with default Alchemy and WalletConnect values, so local browsing works without custom keys. Use your own keys for anything beyond local prototyping.

### Run against Monad Testnet

The frontend already targets Monad Testnet, and the marketplace contract is already deployed there. Start the UI:

```bash
yarn start
```

Open [http://localhost:3000](http://localhost:3000). Connect a wallet on Monad Testnet with testnet MON, then publish or accept tasks.

To redeploy contracts to Monad Testnet:

```bash
yarn generate          # create a deployer account, or use yarn account:import
yarn account           # check balances
yarn deploy:monad      # deploy to monadTestnet
```

`yarn deploy:monad` unlocks the deployer key, then runs Hardhat deploy against `monadTestnet`. Fund the deployer with testnet MON before deploying.

### Run against a local Hardhat chain

The committed frontend config targets Monad Testnet. To use a local chain, set `targetNetworks` in `packages/nextjs/scaffold.config.ts` to the Hardhat network, then:

```bash
yarn chain     # terminal 1: local Hardhat node
yarn deploy    # terminal 2: deploy contracts locally
yarn start     # terminal 3: Next.js dev server
```

`yarn deploy` also regenerates TypeScript ABIs for the frontend.

## Commands

Run these from the repository root.

| Command | Description |
| --- | --- |
| `yarn install` | Install workspace dependencies |
| `yarn start` | Start the Next.js dev server |
| `yarn chain` | Start a local Hardhat node |
| `yarn compile` | Compile Solidity contracts |
| `yarn deploy` | Deploy contracts to the local Hardhat network |
| `yarn deploy:monad` | Deploy contracts to Monad Testnet |
| `yarn test` | Run Hardhat contract tests |
| `yarn lint` | Lint the Next.js and Hardhat packages |
| `yarn format` | Format Next.js and Hardhat sources |
| `yarn next:build` | Production build of the frontend |
| `yarn next:check-types` | Typecheck the Next.js package |
| `yarn generate` | Generate a deployer account |
| `yarn account` | List deployer account balances |
| `yarn account:import` | Import an existing deployer private key |
| `yarn verify` | Verify deployed contracts |

## Project layout

```text
packages/hardhat/
  contracts/AgentTaskManagerSimple.sol   # marketplace escrow and task lifecycle
  contracts/AgentPayment.sol             # simple MON payment collector
  deploy/                                # hardhat-deploy scripts
  deployments/monadTestnet/              # Monad Testnet deployment artifacts
  test/AgentTaskManagerSimple.ts         # marketplace contract tests
packages/nextjs/
  app/page.tsx                           # main task market UI
  app/task-simple/page.tsx               # minimal task manager UI
  app/debug/                             # contract debug UI
  scaffold.config.ts                     # target network and wallet config
  contracts/deployedContracts.ts         # generated ABIs and addresses
```

## License

This repository includes the Scaffold-ETH 2 MIT license in [`LICENCE`](LICENCE).
