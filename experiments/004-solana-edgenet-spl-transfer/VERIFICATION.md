<!-- Copyright (c) 2026 Kong Solutions EDPK
SPDX-License-Identifier: Apache-2.0 -->

# Verify 67-PQ-EXP-004

Use Python 3.12 and the pinned dependencies.

```sh
python3.12 -m venv .venv
. .venv/bin/activate
pip install -r requirements.txt
python verify.py
python -m unittest -v
```

The offline checks validate the evidence manifest, wire length, SHA-256 digests, typed signer PDA, reconstructed message, BLAKE3 ID, ML-DSA-44 signature, five cryptographic negative variants, and consistency of the saved RPC metadata.

```sh
python verify.py --online
```

This additionally queries the recorded genesis, finalized transfer, signature status, finalized block and legacy setup. It requires the public historical records to remain accessible. A failed or pruned lookup is not an offline cryptographic failure.

The evidence file includes only public transaction and RPC fields. The SHA-256 manifest detects accidental modification and is distributed with the evidence; compare against a trusted Git revision for provenance. For the block comparison, the optional rewards field is excluded because the block request specifies rewards=false.

The verifier is read-only. It does not create keys, request test funds, sign, simulate or send transactions.
