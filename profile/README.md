<div align="center">

<img src="./qubi.png" alt="qubi cyan ribbon Q" width="112" height="112" />

# qubi

**Verify the delivery.**

Post-quantum encryption and zero-knowledge proof research for owner-approved file delivery.

[Website](https://qubi-frontend-six.vercel.app/) · [Run the SDK demo](https://qubi-frontend-six.vercel.app/demo/#demo) · [Developer guide](https://qubi-frontend-six.vercel.app/developers/) · [V14 evidence](https://qubi-frontend-six.vercel.app/demo/#evidence) · [npm profile](https://www.npmjs.com/~qubi-protocol)

</div>

An owner signs which files can be sent and who can recover them. qubi seals the files and gives each approved recipient a recovery entry. The proof research asks whether a public auditor can verify that the exact delivery follows the owner’s approval without seeing the file or its private keys.

## Build with qubi

| Repository | Start here |
| --- | --- |
| [**protocol**](https://github.com/qubi-protocol/protocol) | [Batch format](https://github.com/qubi-protocol/protocol/blob/main/docs/PROTOCOL.md), [SDK release](https://github.com/qubi-protocol/protocol/releases/tag/v0.1.0), [CLI walkthrough](https://github.com/qubi-protocol/protocol/blob/main/docs/CLI.md), and public proof replay. |
| [**backend**](https://github.com/qubi-protocol/backend) | Express API for the live synthetic SDK demo and public checks against the archived receipts. [API contract](https://github.com/qubi-protocol/backend/blob/main/docs/api.md) |
| [**frontend**](https://github.com/qubi-protocol/frontend) | The interactive lab, developer guide, and recorded research results. |

## From approval to recovery

```mermaid
flowchart TD
    A["Owner-signed inventory + files"] --> B["qubi SDK or CLI"]
    B --> C["Encrypted delivery"]
    C --> D["Recipient opens with their own key"]
    C --> E["Local audit checks the approval with private witnesses"]

    F["Archived V14 delivery + receipt"] --> G["Public replay checks the exact pairing"]
```

The SDK uses **ML-KEM-768** for recipient key establishment and **ML-DSA-65** for owner approvals. It derives wrapping keys with HKDF-SHA-384 and protects file keys and payloads with AES-256-KW and AES-256-GCM. [Protocol specification](https://github.com/qubi-protocol/protocol/blob/main/docs/PROTOCOL.md)

## Evidence and status

| 1.06 billion+ | 1,200+ | 22 |
| :---: | :---: | :---: |
| Research VM cycles | Recorded checks and model cases | Verified research receipts |

VM cycles measure classical guest execution. The V14 public-only replay accepted two receipts for the exact encrypted one-byte delivery and rejected each against another valid delivery. [Recorded research](https://qubi-frontend-six.vercel.app/#evidence-counts) · [Reproduce V14](https://github.com/qubi-protocol/protocol/tree/main/research/v14)

**Research alpha.** The SDK demo runs encryption, local audit, and recipient recovery. The exact verifier’s quantum soundness and proof-transcript privacy are open research questions. [Security model](https://github.com/qubi-protocol/protocol/blob/main/SECURITY.md)
