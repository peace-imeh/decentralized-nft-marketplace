# BitAssets – Decentralized NFT Marketplace with Staking & Fractional Ownership

**BitAssets** is a comprehensive Bitcoin-native NFT protocol built on the **Stacks** Layer 2 blockchain. It enables minting, trading, fractional ownership, and staking of NFTs with yield generation — all integrated within Bitcoin's security model.

## Overview

BitAssets offers a complete digital asset management solution by combining the flexibility of smart contracts with the stability and security of Bitcoin. The protocol enables users to:

* Mint NFTs with STX-collateralized backing
* Buy, sell, and transfer NFTs through a decentralized marketplace
* Stake NFTs to earn yield over time
* Share ownership through fractional NFT shares

## Features

### Collateralized NFT Minting

* NFTs require a minimum 150% STX collateral to be minted.
* Ensures asset value backing and market stability.

### 🛒 Decentralized Marketplace

* List and purchase NFTs with automated transfers and protocol fee handling.
* Marketplace is censorship-resistant and fully on-chain.

### Fractional Ownership

* NFTs can be split into fractional shares for shared ownership.
* Users can transfer share ownership trustlessly.

### NFT Staking with Yield

* Earn rewards by locking NFTs via staking.
* Yield calculated based on block time with a 5% annual rate.

## Contract Architecture

Below is a high-level breakdown of BitAssets’ architecture:

```
                                +-------------------------+
                                |     Bitcoin Network     |
                                +-------------------------+
                                          ▲
                                          |
                         Anchoring & Security via Proof of Transfer
                                          |
                                +-------------------------+
                                |     Stacks Blockchain   |
                                |    (Clarity Smart Contracts)     |
                                +-------------------------+
                                          |
     +--------------------+-----------------------------+-------------------+
     |                    |                             |                   |
     |                    |                             |                   |
+-----------+     +------------------+        +----------------+     +----------------+
|   Minting |<--> |     Marketplace   |<----->|   Fractional    |<-> |    Staking      |
|           |     | (Buy/Sell NFTs)   |        |   Ownership    |     | (Yield System) |
+-----------+     +------------------+        +----------------+     +----------------+
                       ▲     ▲                          ▲                    ▲
                       |     |                          |                    |
                       |     +--------------------------+--------------------+
                       |                                  Protocol Variables
                       |                                 (collateral ratio,
                 External User                          protocol fee, etc.)
              (wallets like Hiro)
```

## Key Components

### Constants & Parameters

* `min-collateral-ratio` – Minimum required backing in STX (150%)
* `protocol-fee` – 2.5% on trades
* `yield-rate` – Annual staking reward (5%)

### Maps and Variables

* `tokens` – Stores NFT metadata and ownership
* `token-listings` – Active marketplace listings
* `fractional-ownership` – Fractional share tracking
* `staking-rewards` – Yield data for staked NFTs

## Functions

### Public

* `mint-nft(uri, collateral)` – Create a new NFT
* `transfer-nft(token-id, recipient)` – Send NFT to another user
* `list-nft(token-id, price)` – List NFT for sale
* `purchase-nft(token-id)` – Buy listed NFT
* `transfer-shares(token-id, recipient, amount)` – Send fractional shares
* `stake-nft(token-id)` – Start earning rewards
* `unstake-nft(token-id)` – Stop staking and claim rewards

### Read-only

* `get-token-info(token-id)` – View NFT metadata
* `get-listing(token-id)` – View market listing
* `calculate-rewards(token-id)` – Estimate staking rewards

## Deployment Notes

* The contract assumes STX is used for collateral and rewards.
* All monetary flows are handled using `stx-transfer?`.
* Ensure sufficient STX balance when interacting with minting, purchasing, or staking functions.

## Learn More

* [Stacks Documentation](https://docs.stacks.co/)
* [Clarity Language Reference](https://docs.stacks.co/docs/write-smart-contracts)
* [Bitcoin & PoX](https://www.stacks.co/bitcoin-secured)
