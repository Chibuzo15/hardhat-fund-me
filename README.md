# Hardhat Fund Me

A crowdfunding contract in Solidity 0.8 where people send ETH, and only the owner can withdraw.

## Contracts

- `FundMe.sol`: `fund()` accepts ETH only if its USD value is at least `MINIMUM_USD` (50 USD). `withdraw()` and `cheaperWithdraw()` are owner-only. `cheaperWithdraw()` reads storage into memory first to lower gas. Non-owners revert with the custom error `FundMe__NotOwner`.
- `PriceConverter.sol`: library that reads a Chainlink ETH/USD price feed and converts ETH amounts to USD.
- `contracts/test/MockV3Aggregator.sol`: mock price feed for local networks.

## Project layout

- `deploy/`: `hardhat-deploy` scripts (mocks, then `FundMe`)
- `scripts/fund.js`, `scripts/withdraw.js`: call the deployed contract from JavaScript
- `test/unit/FundMe.test.js`: unit tests on a local network
- `test/staging/FundMe.staging.test.js`: staging test for a live testnet

## Commands

```bash
yarn install
yarn test            # unit tests
yarn test:staging    # staging test, needs a configured testnet
yarn lint
```

Create a `.env` with your own RPC URL, a throwaway private key and an Etherscan key. Never commit it. The config targets Rinkeby, which has been shut down, so point it at a current testnet first.
