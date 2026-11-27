# xCAD Protocol — Multi-Chain RWA-Backed Synthetic CAD Rails

> **Canonical Registry:** `Stellar` &nbsp;|&nbsp; **Expansion:** `XRPL` • `Cronos EVM` • `Arbitrum` • `Cardano` &nbsp;|&nbsp; **Compliance:** `Didit AML API` &nbsp;|&nbsp; **License:** `MIT`

**Website:** [https://xcad.cc](https://xcad.cc)  
**Canonical Settlement Registry:** Stellar Mainnet  
**Target Liquidity Networks:** XRP Ledger (XRPL), Cronos EVM, Ethereum L2s (Arbitrum/Base), Cardano

---

## Overview

**xCAD** is a decentralized synthetic Canadian Dollar (CAD) protocol engineered to unlock asset-backed, non-USD forex liquidity rails across major blockchain ecosystems. 

Pegged **1:1 to CAD via decentralized DeFi market swaps**, xCAD eliminates custodial fiat banking bottlenecks while mitigating single-asset crypto volatility by pairing synthetic CAD liquidity directly with tokenized **Real-World Assets (RWAs)** and hard commodities inside each target ecosystem.

### Macroeconomic Thesis
Over 98% of on-chain stable liquidity is denominated in US Dollars. By contrast, the Canadian Dollar is anchored by a G7 economy with one of the world’s highest-rated, most resilient banking sectors and domestic energy/commodity independence. Pairing CAD’s macro resilience with on-chain physical commodities and real estate private credit gives DeFi ecosystems an inflation-hedged, non-USD liquidity rail.

---

## Unlocking Native RWA Liquidity Across Chains

Rather than relying on centralized fiat reserves, xCAD deploys **multi-asset RWA collateral vaults** natively into each destination ecosystem—enabling local liquidity providers to pair network-native tokens (`XRP`, `CRO`, `ETH`, `ADA`) against hard-asset collateral:

* **`UCC` (Physical Gold):** Inflation hedge and sovereign currency anchor (`unitedcoin.cc`)
* **`UCS` (Physical Silver):** Precious and industrial metal reserve (`unitedcoin.cc`)
* **`UCR` (Crude Oil):** Domestic energy backing aligned with CAD macro fundamentals (`unitedcoin.cc`)
* **`UCN` (Bitcoin Reserve):** High-velocity digital hard-asset liquidity (`unitedcoin.cc`)
* **`ROOF` (Real Estate Private Credit):** Short-term, asset-backed real estate debt generating uncorrelated yield (`realtyfund.cc`)

---

## Multi-Chain Interoperability Architecture

xCAD uses a **Canonical Hub-and-Spoke Lock-and-Mint Architecture**, utilizing Stellar as a deterministic settlement registry while deploying custom RWA liquidity engines tailored to each target network:

```mermaid
flowchart TD
    subgraph STELLAR["1. Canonical Settlement Registry (Stellar)"]
        A[("Native xCAD + RWA Suite\n(UCC • UCS • UCR • UCN • ROOF)")]
    end

    subgraph RELAYER["2. Cross-Chain Bridge & Compliance Layer"]
        B{"Didit API\nReal-Time AML & Wallet Screening"}
    end

    subgraph DESTINATIONS["3. Destination RWA Liquidity Rails"]
        C["XRPL Mainnet\nIssued Asset (RequireAuth) + Protocol AMM"]
        D["Cronos EVM & Arbitrum\nERC-20 + 6-Asset Weighted RWA Vault"]
        E["Cardano Mainnet\nAiken Validator + State Thread Token"]
    end

    A -->|Lock / State Proof| B
    B -->|Verified Clean Wallet| C
    B -->|Verified Clean Wallet| D
    B -->|Verified Clean Wallet| E
```

### 1. XRP Ledger (XRPL Mainnet)
* **Native Issuance & Compliance:** Mints canonical `xCAD` on XRPL via a dedicated Issuing Account with **Authorized Trust Lines (`RequireAuth`)** tied to verified cross-chain lock events.
* **AMM & Auto-Bridging:** Seeds `xCAD/XRP` and `xCAD/RLUSD` protocol-level AMM pools, plugging directly into XRPL’s native auto-bridging forex engine and **LOBSTR’s** dual-chain wallet interface.

### 2. EVM Networks (Cronos EVM, Arbitrum, XRPL EVM Sidechain)
* **Canonical ERC-20 Bridge:** Solidity lock-and-mint contracts with automated hourly rate-limit circuit breakers.
* **6-Asset Weighted RWA Vault:** Deploys Balancer-style weighted AMM architecture to concentrate TVL, unlock direct RWA-to-CAD swaps, and generate automated arbitrage yield:

```mermaid
pie title xCAD 6-Asset Weighted RWA Liquidity Vault
    "xCAD (Synthetic CAD)" : 50
    "ROOF (Real Estate Credit)" : 15
    "UCC (Physical Gold)" : 10
    "UCN (Bitcoin Reserve)" : 10
    "UCS (Physical Silver)" : 10
    "UCR (Crude Oil)" : 5
```

### 3. Cardano (eUTXO Ledger)
* **Aiken Smart Contracts:** Uses a **State Thread Token (STT)** attached to a global state UTXO with inline datums to prevent concurrency collisions during cross-chain mint/burn cycles.

---

## Automated AML Compliance Layer (Didit API)

To support institutional liquidity flows without custodial friction, the xCAD bridge relayer embeds real-time wallet risk scoring and sanctions screening via the **Didit API**:

1. User initiates a cross-chain lock transaction on Stellar.
2. Bridge relayer queries the **Didit API** to screen source and destination wallet addresses.
3. Verified wallets trigger instantaneous destination minting/trustline authorization; flagged addresses are rejected prior to settlement.

---

## Deployment Roadmap

* **Phase 1:** Canonical asset issuance on Stellar; public cross-chain architecture and Didit relayer specification.
* **Phase 2:** XRPL Testnet/Mainnet bridge launch, `xrp-ledger.toml` domain verification, and native XRPL AMM rails.
* **Phase 3:** Cronos EVM & Arbitrum ERC-20 bridge deployment and 6-Asset Weighted RWA Vault activation.
* **Phase 4:** Cardano Aiken eUTXO bridge deployment and native DEX liquidity integration.

---

## Links
* **Protocol Website:** [https://xcad.cc](https://xcad.cc)
* **GitHub Organization:** [https://github.com](https://github.com)
