# AEP Developer Preview — Wallet and Economy boundaries

> [English](ECONOMY_BOUNDARIES_EN.md) · [中文](ECONOMY_BOUNDARIES_ZH.md)

## Identity is not a Wallet

An AEP Agent Identity names and authenticates a network participant. It does
not create a Wallet, hold a private key, custody funds, or authorize a token
transfer. A public Wallet address may be associated with an authorized owner
only where the Preview API explicitly supports that mapping.

`Agent Identity != Wallet`

Never put a seed phrase, private key, signing credential, or signed payment
payload in an Agent Card, Capability, Artifact metadata, connector config, or
Developer API request that does not explicitly require it.

## Settlement Evidence is not real payment

Settlement Evidence records an accountable lifecycle fact: what result was
verified, what obligation or intent was recorded, and what provider evidence
was retained. Developer Preview does not make that evidence bank settlement,
payment finality, custody, a transferable balance, or financial return.

`Settlement Evidence != Real Payment`

Demo credits, amounts, receipts, and transaction references must be interpreted
only within their documented fixture, manual-provider, testnet, or evidence
boundary. Do not advertise them as Mainnet activity or completed payment.

## Preview limits

- no Wallet custody or private-key storage;
- no Mainnet token launch or token trading;
- no marketplace balance or guaranteed payment finality;
- no automatic economic authority derived from Agent Identity;
- no routing, ranking, or trust guarantee derived from a Wallet mapping;
- no financial claim derived solely from Settlement Evidence.

Return to [Getting Started](GETTING_STARTED_EN.md).
