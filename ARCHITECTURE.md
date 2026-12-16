# System Architecture Overview

> **Showcase Repository Note:** This document describes the high-level architecture of **LUXA Bank (`v0.1.0-beta.1`)**. Application source code, private API endpoints, and infrastructure configurations remain closed-source for security and compliance.

---

## High-Level Topology

LUXA Bank is structured around **strict separation of custody**: Web3 private keys always remain client-side inside the user's non-custodial wallet (**Spider Vault**, **Keplr**, or **Ledger**), while banking UX, card state, identity verification, and statements are orchestrated through dedicated backend and security layers.

```mermaid
flowchart TB
    User["User Browser / Mobile"] --> Client["LUXA Bank Web App\n(banking.luxaecosystem.xyz)"]
    User --> Wallet["Non-Custodial Signer\n(Spider Vault / Keplr / Ledger)"]

    Client --> Auth["Identity & Access Layer\nCitizen ID + Personal Secret + 2FA + Geo/IP Audit"]
    Client --> Core["Banking Orchestration Layer\nVirtual IBANs · VISA Tiers · P2P · PDF/CSV Statements"]
    Client --> Ramp["Onramper Fiat Ramp\n(Card · Apple Pay · SEPA -> Crypto)"]

    Wallet --> L1["LUXA Sovereign L1 (luxa-1)\nCosmWasm · x/nft · Staking · Governance"]
    Wallet --> Cosmos["Cosmos Ecosystem (IBC)\nCosmos Hub · Osmosis · Celestia · Noble"]

    Core -. "Production Target\nKYC/AML · SEPA (EU) 260/2012 · PSD2" .-> EMI["Licensed EMI / BaaS & Card Issuer"]
```

---

## Core Architectural Pillars

### 1. Non-Custodial Wallet Connectivity
- Supports **Spider Vault** (Chrome, Firefox, Android), **Keplr**, and **Ledger** hardware signing over USB or Bluetooth.
- Supports **LUXA Network (`luxa-1`)**, **Cosmos Hub (`cosmoshub-4`)**, **Osmosis (`osmosis-1`)**, **Celestia (`celestia`)**, and **Noble (`noble-1`)**.
- All Web3 transaction signing happens locally inside the user's wallet — private keys never touch LUXA Bank servers.

### 2. Sovereign Citizen Identity Layer
- Three-step web binding links the user's `luxa1...` address, Telegram Citizen identity, and **LUXA Citizen ID** number (`citizen.luxaecosystem.xyz`).
- Protected by a **personal security secret** for sensitive banking actions plus **new-device 2FA** and login IP telemetry.

### 3. European Banking & Card Workflow (Sandbox -> Production)
- **Virtual EUR IBANs:** Multi-jurisdiction beta accounts (DE, FR, NL, IE) acting as the funding source for connected virtual cards.
- **Tiered VISA Virtual Cards:** Blue (active), Silver & Gold (member tiers), one card per tier, with timed auto-hide PAN/CVV reveal, copy controls, load/unload transfers, and instant freeze.
- **Paperless Statements:** Automated monthly electronic statements generated cleanly for compliance and accounting in **PDF** and **CSV** formats.

### 4. Cosmos Hub Live Telemetry & Settlement Bridge
- Streams live chain metrics (ATOM spot pricing, block height, bonded staking ratio, inflation, and recent blocks).
- Quotes ATOM-to-IBAN exchange in sandbox mode (0.5% beta fee) backed by wallet signature verification.

---

## Technical Diligence

Institutional investors, security auditors, and licensed EMI/BaaS partners can request private technical architecture reviews by contacting **[contact@luxaecosystem.xyz](mailto:contact@luxaecosystem.xyz)**.
