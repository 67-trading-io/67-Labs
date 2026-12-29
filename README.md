<!--
Copyright (c) 2026 Kong Solutions EDPK
SPDX-License-Identifier: Apache-2.0
-->

# 67 Research — Post-Quantum Cryptography & Blockchain Research

67 Research studies how post-quantum signatures can be used in wallets and blockchain transactions. The work covers threshold ML-DSA signing, key derivation and wallet recovery standards, native post-quantum transactions on public networks, and formal verification of cryptographic protocols.

One question runs through the work: can several participants jointly produce a standard ML-DSA signature without any one of them reconstructing the complete private signing key?

## Experimental results

All experiments ran on Solana edgenet, a test network. Each report states what the public evidence establishes and what it does not.

| Experiment | Date (UTC) | Slot | Signers | Wire size | Links |
|---|---|---|---|---|---|
| Native SOL transfer, one ML-DSA-44 signer | 2026-12-22 | 1,906,999 | 1 (two-party threshold) | 3,898 bytes | [Report](experiments/001-solana-edgenet/README.md) · [Verify](experiments/001-solana-edgenet/VERIFICATION.md) · [Evidence](experiments/001-solana-edgenet/evidence/) · [Transaction](https://explorer.solana.com/tx/ee89f6a38b90b545513fca7a906a196c8f3ad0d6b49a9de8d123ec66493888d9?cluster=edgenet) |
| Native SOL transfer, two ML-DSA-44 signers | 2026-12-25 | 1,007,431 | 2 (threshold + standalone) | 7,664 bytes | [Report](experiments/003-solana-edgenet-multi-signer/README.md) · [Verify](experiments/003-solana-edgenet-multi-signer/VERIFICATION.md) · [Evidence](experiments/003-solana-edgenet-multi-signer/evidence/) · [Transaction](https://explorer.solana.com/tx/2c516f02a883232a084c8132fdd8b76b3a8ac90b8d8065aa8852948c1929f237?cluster=edgenet) |
| Native SPL Token TransferChecked | 2026-12-27 | 1,945,301 | 1 (reported as two-party threshold) | 3,962 bytes | [Report](experiments/004-solana-edgenet-spl-transfer/README.md) · [Verify](experiments/004-solana-edgenet-spl-transfer/VERIFICATION.md) · [Evidence](experiments/004-solana-edgenet-spl-transfer/evidence/) · [Transaction](https://explorer.solana.com/tx/f28c07c9563da13574a9f3726e45690534e86b947890a2e81bc88f52d708d239?cluster=edgenet) |

Each experiment directory has a public verifier (`verify.py`), its tests and the recorded evidence. A signature alone cannot show that two parties produced it. The reports describe the evidence we hold for the signing process.

## Research areas

- Threshold ML-DSA signing and distributed key generation.
- Security against malicious participants.
- Post-quantum key derivation and wallet recovery across blockchains.
- Native post-quantum transactions and their size and compute constraints.
- Formal verification of cryptographic protocols in classical and quantum random oracle models.
- Compatibility with independent ML-DSA implementations.

## Repository layout

- `experiments/` holds reproducible network experiments with verifiers and evidence.
- `research-notes/` holds short technical notes. *(planned)*
- `benchmarks/` holds transaction size and compute measurements. *(planned)*
- `research-roadmap/` holds the research roadmap. *(planned)*
- `docs/` holds the [research objectives](docs/RESEARCH-OBJECTIVES.md) and [related work](docs/RELATED-WORK.md).

## Current status

We tested our experimental two-party signer against independent ML-DSA implementations. Formal security analysis is in progress. No complete security proof has been established, in either the classical or the quantum random oracle model.

## Research notice

This work is experimental. It is not intended for production use or for protecting real funds.

## License

This project is licensed under the [Apache License, Version 2.0](LICENSE).

Copyright (c) 2026 Kong Solutions EDPK.
