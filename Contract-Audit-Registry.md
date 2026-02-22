# Contract Audit Registry, Security Lineage, Vulnerability Disclosure & On-Chain Hash Index

## Overview

This repository entry functions as a **canonical protocol integrity record**.
It is designed to preserve long-term security, governance, and forensic continuity across the Zero Authority protocol.

It documents:

* Smart contract audits
* Interface consistency history
* Critical vulnerability disclosures
* On-chain deployment references
* Cross-chain contract hashes
* Governance traceability
* Security lineage
* Protocol maintenance history
* Audit anchoring and forensic records

This is not a bug report.
This is not a feature request.
This is a **protocol integrity record**.

---

## Contract Audits

All protocol audits are conducted by **Friedger**.

**Quests & Treasury Contract Audit**
TXID reference: `quests.html`

**Gig Marketplace & Bounties Contract Audit**
TXID reference: `review_001_trustless_rewards`

---

## Interface Consistency Record

**Reported by:** BowTiedSirJonathan
**Date:** June 26, 2025

### Inconsistent Argument Order in Similar Functions

The `tokenBased-bounties` and `nft-bounties` smart contracts expose equivalent functionality with differing argument order.
This does not affect contract correctness, but creates interface inconsistency that can introduce user confusion during cross-contract interaction.

Wallet extensions preserve argument labeling, maintaining interpretability and functional clarity.

**Resolution:**
Semantic bug resolved in commit:
`zeroauthority-dao/platform-v2-base@54b7f45`

This record is preserved for historical traceability and interface lineage documentation.

---

## Critical Vulnerability Disclosure

**Severity:** Critical
**Impact:** Contract fund drainage risk
**Affected Component:** Gig contract

A critical vulnerability was identified that enabled draining of the gig contract.
This represents a security-class financial exploit vector and a funds-at-risk protocol failure mode.

This disclosure exists to ensure:

* Permanent incident traceability
* Governance transparency
* Security lineage continuity
* Risk model completeness
* Future auditor visibility
* Protocol forensics integrity
* Institutional memory preservation

This is a **security disclosure record**, not a live exploit report.

---

## Contract Hash Registry & On-Chain References

Stacks + BASE (Ethereum L2)

This section serves as the **canonical on-chain registry** for all deployed Zero Authority smart contracts across protocol versions and networks.

Core purposes:

* Forensic traceability
* Audit verification
* Governance transparency
* Security anchoring
* Protocol archaeology
* Deployment lineage
* Incident response grounding
* Cross-chain verification

---

## Zero Authority Smart Contracts — v1

Stacks Mainnet

Cerulean-Marketplace-v1
SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J.Cerulean-Marketplace-v1

Cerulean-NFT-Bounties-v1
SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J.Cerulean-NFT-Bounties-v1

Cerulean-SIP10-Bounties-v1
SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J.Cerulean-SIP10-Bounties-v1

Cerulean-badge-test
SP1ZCYG0D3HCK2F7SY8VH9ZREB0JWCBSAPFNS8V5Z.Cerulean-badge-test

---

## Zero Authority Smart Contracts — v2

Stacks Mainnet / Testnet

Cerulean-badge-test
SP1ZCYG0D3HCK2F7SY8VH9ZREB0JWCBSAPFNS8V5Z.Cerulean-badge-test

ZADAO-token-whitelist-v1
SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J.ZADAO-token-whitelist-v1

ZADAO-V2-MultiW-Bounty
0d05df760fecd5d8a2719adbce5d7f2223c555304e71d3752fbebb246096dfb3

ZADAO-V2-gigs
0x11822932a28fb1f3a035e4df718718e04e626fcc9246cb0b6f45c82627c100fb

ZADAO-V2-token-bounties
0xe928afa87c5df3fc0c24d82765f50ee1fe20f83b8277c1a378e8c765746f8746

trajan-endorse-v0_1_0
SP25W1B7YX3F20S598J4EXEE9HZ0XHY6PNVTT6FA3.trajan-endorse-v0_1_0

za-dao-endorsement (testnet)
0xba0b8028ffb8b6760950e06aef9edb965ea60d23609e24d12220b5166ad38842

---

## Active Production Configuration

ZADAO-V2a-gigs
0x00ffda6e14c66e295226fe08bfdfd4dc5e8f53219c706b0437cd3afab066270b

ZADAO-token-whitelist-v2
0x58104148bac708519cc7d6fd3795d449bc3489c536b802a7d15902c56ef4d50c

ZADAO-token-whitelist-v1
SP2GW18TVQR75W1VT53HYGBRGKFRV5BFYNAF5SS5J.ZADAO-token-whitelist-v1

**Production usage mapping:**

Gigs → ZADAO-token-whitelist-v2
Bounties → ZADAO-token-whitelist-v1

---

## BASE (Ethereum L2)

Base Sepolia Testnet
Deployment registry file: `deployment-summary-base.json`

Base Mainnet
Deployment registry file: `deployment-summary-base.json`

Base Mainnet Contract
0xB06B3537E473E68E16638BA6aCe125f57c207F8C

---

## Ethereum Contract Reference

ZADAOTokenWhitelistV1 (ETH)
0x32D0BBC22211CF387F23CFA87AaDdFe3DAc18FCE

PR Reference
platform-v2/pull/45

Source Reference
ZADAOTokenWhitelistV1.sol (lines 74–94)

---

## Quests & Treasury — Stacks Mainnet

ZADAO-Quest-V1
0xaff238d4d72fd9eff573219beb240fecb9d4a3cc7611cf04f55d814939209435

ZADAO-Treasury-V1
0x3e02397d8989b0ff27282651edf5e8ea70f9ee15c5fee68cad749f366fd6a11c

---

