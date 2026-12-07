<div align="center">

<img src="./qubi.png" alt="Cyan qubi mark on midnight navy" width="144" />

# qubi

**Post-quantum zero-knowledge proof protocol**

[Website](https://qubi-frontend-six.vercel.app/) · [Run the demo](https://qubi-frontend-six.vercel.app/demo/) · [SDK and CLI](https://qubi-frontend-six.vercel.app/developers/) · [npm profile](https://www.npmjs.com/~qubi-protocol)

</div>

qubi seals files for the recipients an owner approves. Recipients open them with their own keys. The proof research asks whether an independent auditor can verify that the exact delivery follows the owner’s approval while the file stays private.

**qubi has logged over 1.06 billion VM cycles, 1,200+ recorded checks and model cases, and 22 verified proof receipts.** The VM cycles measure work inside the research experiments.

## Repositories

| Project | What you can run |
| --- | --- |
| [protocol](https://github.com/qubi-protocol/protocol) | The signed inventory and encrypted delivery format, Node SDK, CLI, conformance suite, and public replay of the V14 proof. |
| [backend](https://github.com/qubi-protocol/backend) | An Express API that runs the SDK against synthetic data and returns a trace of the checks. |
| [frontend](https://github.com/qubi-protocol/frontend) | The lab, integration guide, and developer entry points. |

## How it fits

```mermaid
flowchart LR
    App[Existing application] -->|File and approved recipient keys| Seal[qubi SDK or CLI]
    Owner[Owner signing key] -->|Signed approval| Seal
    Seal -->|Encrypted delivery| Storage[Existing storage or transport]
    Storage -->|Encrypted delivery| Recipient[Recipient opens locally]
    Seal -.->|V14 research receipt| Auditor[Public verifier checks exact delivery]
    Owner -.->|Independent owner key pin| Auditor
```

The SDK can sit between an application’s export boundary and its current object store, queue, or transfer service. It uses **ML-KEM-768** for recipient key establishment, **ML-DSA-65** for owner approvals, **HKDF-SHA-384** for key derivation, and **AES-256-KW** and **AES-256-GCM** for wrapping and payload protection. TLS, SSH, endpoint key custody, and signing infrastructure each have their own security boundaries.

## What we have measured

The live SDK path issues signed inventories, seals complete batches, checks recovery entries locally and opens files. The V14 research verifier accepted real receipts for an encrypted one-byte delivery using public verification inputs, and rejected each receipt against another valid delivery. Those receipts use a pinned RISC Zero verifier. Its end-to-end quantum soundness and transcript privacy remain under research, including the public execution lengths exposed by composite receipts. [Protocol specification and replay](https://github.com/qubi-protocol/protocol)
