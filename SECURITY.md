# Security & Compliance Posture

Security and clear separation between sandbox testing and regulated production are foundational principles of **LUXA Bank**.

---

## Non-Custodial Guarantees

- **Zero Server-Side Custody of Web3 Keys:** Private keys and recovery phrases stay exclusively inside the user's wallet (**Spider Vault**, **Keplr**, or **Ledger** hardware signer).
- **Transaction Signing Consent:** On-chain interactions (such as Cosmos Hub exchange execution) require explicit wallet connection and user signature.

## Account & Card Protections

- **Three-Step Citizen Binding:** Accounts link 1:1 with verified Citizen IDs across the Portal and Telegram.
- **Personal Security Secret:** Sensitive account and banking actions are protected by an additional personal secret.
- **New-Device Two-Factor Authentication:** New browser or device logins trigger additional 2FA verification, alongside IP login telemetry.
- **Auto-Hiding Card Credentials:** Sensitive card numbers (PAN) and CVV codes are hidden by default, reveal only on explicit action behind security checks, and automatically re-mask after a short delay.
- **Card Tier Isolation:** Enforced one-card-per-tier limit (Blue, Silver, Gold) with instant card freeze controls.

## Sandbox vs. Regulated Production

- **Public Beta (`v0.1.0-beta.1`)** operates strictly in **Sandbox Test Mode** — no real fiat funds are settled.
- Live EUR IBAN accounts and production VISA issuing are planned exclusively through regulated **KYC/AML** onboarding and licensed financial partners compliant with **SEPA Regulation (EU) 260/2012** and **PSD2**.

## Responsible Disclosure

If you identify a security vulnerability or suspicious behavior in the Public Beta ([banking.luxaecosystem.xyz](https://banking.luxaecosystem.xyz)), please **do not disclose it publicly** before coordination. Report findings privately to:

- **Email:** [contact@luxaecosystem.xyz](mailto:contact@luxaecosystem.xyz)
- **Subject:** `[SECURITY] LUXA Bank Beta Report`
