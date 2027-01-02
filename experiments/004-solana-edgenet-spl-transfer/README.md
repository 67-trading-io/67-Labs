<!-- Copyright (c) 2026 Kong Solutions EDPK
SPDX-License-Identifier: Apache-2.0 -->

# Native Post-Quantum SPL Token Transfer on Solana Edgenet

67 Post-Quantum Research · 67-PQ-EXP-004 · Draft report · December 28, 2026

[Verify](VERIFICATION.md) · [Public evidence](evidence/) · [Solana Explorer](https://explorer.solana.com/tx/f28c07c9563da13574a9f3726e45690534e86b947890a2e81bc88f52d708d239?cluster=edgenet)

## Result

On December 27, 2026 (22:28:08 UTC), Solana Edgenet finalized a native TxV2 SPL Token TransferChecked at slot 1,945,301. It transferred one unit of a disposable test mint from a source token account controlled by the experimental 67 two-party threshold ML-DSA-44 signer to a distinct recipient token account. The same typed address authorized the token operation and paid the fee. The transaction contains one native ML-DSA-44 signature and no Ed25519 signature.

The mint and token accounts were prepared separately with a legacy transaction using disposable Ed25519 keys. Ten units were initially issued to the source account; the subsequent TxV2 spent one. This test does not demonstrate a post-quantum-only asset lifecycle, recipient PQ ownership, a DEX swap, or production readiness.

| Field | Verified value |
| --- | --- |
| Genesis | AE5oKD8UMTERYvmqBFaUepp6YFXUHzaeZfsxm4swKqFC |
| Transaction ID | f28c07c9563da13574a9f3726e45690534e86b947890a2e81bc88f52d708d239 |
| Slot | 1,945,301 |
| Transaction version | 2 |
| Signatures in transaction | 1 ML-DSA-44 |
| Message / wire size | 228 / 3,962 bytes |
| Execution status | Finalized; no execution error |
| Fee | 5,000 lamports (0.000005 SOL) |
| Compute units consumed | 105 |
| Cost units | 1,759 |
| Test token amount | 1 (0 decimals) |
| Source balance | 10 → 9 |
| Destination balance | 0 → 1 |

The compute units are execution metadata, not a measure of the off-chain threshold signing cost. The public record contains the complete 3,962-byte wire transaction. Its single ML-DSA-44 typed-signature entry is 3,734 bytes (scheme and bump bytes, 1,312-byte public key, and 2,420-byte signature), leaving a 228-byte message. The public verifier also reconstructs that message and compares it byte-for-byte with the wire prefix.

## Public verification

The evidence stores the public RPC response for the finalized transfer, the signature status, its matching block entry and metadata, and the separate setup transaction. The saved transfer captured at execution was byte-for-byte identical to the fresh finalized RPC response retrieved on December 28. The recorded driver hash was also matched to the reviewed private source revision; the driver and threshold implementation are not part of this public package.

The public verifier reconstructs the exact TransferChecked message, derives the typed signer address and checks the standard ML-DSA-44 signature with the address as its context. It recomputes the BLAKE3 transaction ID and checks the on-chain token balances, fee, execution metadata and block entry.

Five offline cryptographic negative checks reject changes to the payer, mint, amount, signature and context. These are not negative network simulations. An additional independent OpenSSL 3.5.10 check accepted the original signature and rejected an altered message, altered signature and empty context.

## Scope of the evidence

A standard signature and public chain record do not independently attest to how two participants produced the signature, nor do they prove the threshold protocol's security. The two-party origin is an implementation/run-record observation. No private key, secret share, protocol transcript, signing executable or signer source is published here. The test uses disposable Edgenet assets; it is not intended for real funds.

Edgenet is a test network and history may be pruned or reset. Offline verification establishes consistency and signature validity of the saved data; it does not independently establish current network finality. The online verifier queries the public RPC only; it cannot send transactions.
