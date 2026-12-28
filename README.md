<!--
Copyright (c) 2026 Kong Solutions EDPK
SPDX-License-Identifier: Apache-2.0
-->

# 67 Post-Quantum Research

Research on post-quantum threshold signatures, distributed key generation, and formal cryptographic verification.

Our work investigates how multiple participants can jointly produce a standard ML-DSA signature without reconstructing the complete private signing key at any individual participant.

## Experimental results

On December 22, 2026, Solana edgenet finalized a native v2 transfer at slot 1,906,999. We used two processes on one host to produce a single ML-DSA-44 signature. The same address authorized the transfer and paid the fee.

[Read the report](experiments/001-solana-edgenet/README.md) · [Verify the signature](experiments/001-solana-edgenet/VERIFICATION.md) · [Inspect the evidence](experiments/001-solana-edgenet/evidence/) · [View the transaction](https://explorer.solana.com/tx/ee89f6a38b90b545513fca7a906a196c8f3ad0d6b49a9de8d123ec66493888d9?cluster=edgenet)

The public verifier checks the signature and the recorded transfer. The report explains what evidence we have for the two-party signing process.

On December 25, 2026, Solana edgenet finalized a native v2 transfer at slot 1,007,431 that required two ML-DSA-44 signers. The transfer authority signed with our two-party threshold signer, and the fee payer signed with an ordinary single-key ML-DSA-44 signer. Both are standard ML-DSA-44 signatures in one transaction, with no on-chain program.

[Read the report](experiments/003-solana-edgenet-multi-signer/README.md) · [Verify the signatures](experiments/003-solana-edgenet-multi-signer/VERIFICATION.md) · [Inspect the evidence](experiments/003-solana-edgenet-multi-signer/evidence/) · [View the transaction](https://explorer.solana.com/tx/2c516f02a883232a084c8132fdd8b76b3a8ac90b8d8065aa8852948c1929f237?cluster=edgenet)

On December 27, 2026, Solana edgenet finalized a native v2 SPL Token TransferChecked at slot 1,945,301. One ML-DSA-44 typed signer authorized the transfer and paid the fee. The transaction moved one disposable test token, with the signing process reported as two-party threshold ML-DSA-44. The initial mint and account preparation were separate, legacy-signed operations.

[Read the report](experiments/004-solana-edgenet-spl-transfer/README.md) · [Verify the result](experiments/004-solana-edgenet-spl-transfer/VERIFICATION.md) · [Inspect the evidence](experiments/004-solana-edgenet-spl-transfer/evidence/) · [View the transaction](https://explorer.solana.com/tx/f28c07c9563da13574a9f3726e45690534e86b947890a2e81bc88f52d708d239?cluster=edgenet)

## Research areas

- Threshold ML-DSA-44 signing.
- Distributed key generation.
- Security against malicious participants.
- Formal verification of cryptographic protocols.
- Classical and quantum random oracle models.
- Compatibility with independent ML-DSA implementations.

## Current status

We tested our experimental two-party signer against independent ML-DSA implementations.

Formal security analysis remains in progress. A complete security proof in the Quantum Random Oracle Model (QROM) has not yet been established.

## Documentation

- [Research objectives](docs/RESEARCH-OBJECTIVES.md)
- [Related work](docs/RELATED-WORK.md)

## Research notice

This work is experimental. It is not intended for production use or the protection of real funds.

## License

This project is licensed under the [Apache License, Version 2.0](LICENSE).

Copyright (c) 2026 Kong Solutions EDPK.
