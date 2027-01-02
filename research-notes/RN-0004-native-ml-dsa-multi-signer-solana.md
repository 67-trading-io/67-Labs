<!--
Copyright (c) 2027 Kong Solutions EDPK
SPDX-License-Identifier: Apache-2.0
-->

# Native Post-Quantum Multi-Signer Transactions on Solana Edgenet

Research Note 04 (RN-0004) · January 2, 2027 · EXP-003

## Abstract

The saved Solana edgenet RPC and block records describe a finalized native TxV2 System Program transfer with two distinct ML-DSA-44 signers and no Ed25519 signature. One typed address paid the fee while the other authorized a transfer of 2,000,000 test lamports. According to the internal experiment record, the fee payer used ordinary single-key ML-DSA-44 and the transfer authority used an experimental two-party (2-of-2) threshold signer. The public evidence does not independently attest to either signing process or establish the threshold protocol's security. This note examines the separation of signer roles and interoperability of the resulting signatures, not the threshold construction.

## Research question and experiment

Can two typed ML-DSA-44 signers authorize the same native transaction while holding distinct fee-payer and transfer-authority roles? EXP-003 extends EXP-001, where one typed signer held both roles.

The 196-byte message places the fee payer first, followed by the transfer authority and recipient, and contains a System Program transfer instruction. Both typed entries use scheme identifier 0x01. Each signature is over the same message with its own 32-byte typed address as the FIPS 204 signing context. The two entries follow the order of the required signer account keys. Each entry contains a scheme byte, a PDA bump byte, a 1,312-byte public key and a 2,420-byte signature (3,734 bytes in total).

No on-chain verification program or programmable account was used to provide this authorization; acceptance was through the experimental edgenet client's native typed-signer path.

## Recorded transaction

| Item | Recorded value |
| --- | --- |
| Cluster | Solana edgenet, genesis `AE5oKD8UMTERYvmqBFaUepp6YFXUHzaeZfsxm4swKqFC` |
| RPC client | `5.0.0-alpha.2`, feature set `1495167912` |
| Transaction ID | `2c516f02a883232a084c8132fdd8b76b3a8ac90b8d8065aa8852948c1929f237` |
| Slot and position | 1,007,431, index 0 |
| Block time | 2026-12-25 20:57:24 UTC |
| Block hash | `F1cqYuCiNjUFpHo82AeXRXJR3Lr15S3b9hvUxysiTXxg` |
| Transaction version and signatures | TxV2, two ML-DSA-44, zero Ed25519 |
| Message / wire size | 196 / 7,664 bytes |
| Execution status | No execution error, finalized commitment in the saved RPC queries |
| Fee / execution CU / cost units | 10,000 lamports / 150 / 2,501 |

The recorded pre- and post-transaction balances separate the two roles:

| Account | Before (lamports) | After (lamports) | Change |
| --- | ---: | ---: | ---: |
| Fee payer | 10,000,000 | 9,990,000 | -10,000 |
| Transfer authority | 10,000,000 | 8,000,000 | -2,000,000 |
| Recipient | 0 | 2,000,000 | +2,000,000 |

The fee debit and transfer debit are recorded against different required signer addresses. Both signatures verify against the exact saved message with their respective contexts.

## Recorded negative simulations

Six altered variants were simulated with signature verification enabled. They were not submitted as transactions.

| Variant | Saved response |
| --- | --- |
| Changed fee-payer signature | `SignatureFailure` |
| Changed transfer-authority signature | `SignatureFailure` |
| Changed signed message | `SignatureFailure` |
| Swapped typed entries | `SignatureFailure` |
| Removed fee-payer entry | Failed to deserialize transaction |
| Removed transfer-authority entry | Failed to deserialize transaction |

These records test transaction-format and signature rejection for this case. They do not test what happens when a participant of the threshold signing protocol is absent, nor do they establish any security property of that protocol.

## Verification and reproducibility

The [EXP-003 evidence](../experiments/003-solana-edgenet-multi-signer/evidence/) contains the serialized transaction and message, both public keys and signatures, selected RPC and block records, the altered variants and their simulation replies, and a [SHA-256 manifest](../experiments/003-solana-edgenet-multi-signer/evidence/SHA256SUMS). The [public verifier](../experiments/003-solana-edgenet-multi-signer/VERIFICATION.md) reconstructs the message and checks the typed addresses, signatures, transaction ID, metadata and balance changes. It also checks the saved negative variants and rejects signatures under the other signer's address or an empty context.

From the repository root, using Python 3.12:

```sh
cd experiments/003-solana-edgenet-multi-signer
python3.12 -m venv .venv
. .venv/bin/activate
python -m pip install -r requirements.txt
python verify.py
python -m unittest -v
```

The verifier is read-only. Offline verification checks signature validity and consistency of saved records. It cannot independently establish live-network finality. A live history query may fail because edgenet is a test network subject to pruning or reset.

## Interpretation and limitations

Both valid ML-DSA-44 signatures appear together in one recorded native transaction with distinct signer roles. A valid signature does not, by itself, establish whether a single signer or multiple threshold participants produced it. The reported two-party origin is an internal run-record observation. No signer construction, secret shares, signing implementation, or protocol transcript is provided.

The 7,664-byte transaction is one accepted instance, not a measured maximum. [RN-0003](RN-0003-typed-ml-dsa-transaction-sizes-solana.md) describes the size observations and distinguishes the proposal's limits from the experimental client behavior. The 150 execution CU do not measure off-chain signing or native ML-DSA verification costs.

This is an experimental test-cluster result under the proposed SIMD-0759 typed-signer path. It does not establish standard Solana mainnet support, production readiness, recovery, EUF-CMA security, share secrecy, or malicious-participant security.

## Sources

- [EXP-003 report](../experiments/003-solana-edgenet-multi-signer/README.md)
- [EXP-003 verification instructions](../experiments/003-solana-edgenet-multi-signer/VERIFICATION.md)
- [EXP-003 evidence manifest](../experiments/003-solana-edgenet-multi-signer/evidence/SHA256SUMS)
- [NIST FIPS 204](https://csrc.nist.gov/pubs/fips/204/final)
- [SIMD-0759, pinned proposal revision](https://github.com/solana-foundation/solana-improvement-documents/blob/74c50984158b8fd7271cd4af95e274aa9b0e96e7/proposals/0759-typed-transaction-signers.md)
