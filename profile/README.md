<div align="center">

<a href="https://qubi-frontend-six.vercel.app/"><img src="./hero.jpg" alt="qubi with its cyan ribbon Q in a particle accelerator tunnel" width="100%" /></a>

### Post-quantum encryption and proof research for private file delivery

[Fly the mission](https://qubi-frontend-six.vercel.app/demo/#mission) · [Plan an integration](https://qubi-frontend-six.vercel.app/developers/#architecture) · [Get the SDK](https://www.npmjs.com/package/@qubi-protocol/sdk) · [Inspect proof evidence](https://qubi-frontend-six.vercel.app/demo/#evidence)

</div>

---

An encrypted delivery can be copied today and saved for a future attack. qubi seals new files for the people an owner approves, using post-quantum key establishment and an independent owner signature. The separate proof research asks what an auditor can verify while the file stays private.

```text
Owner approves    →    Sender seals    →    Existing transport    →    Recipient recovers
```

Start with a synthetic export in the live mission, then pick the encryption your team uses today in the integration planner. The lab runs the same public npm SDK you can install. [Live mission](https://qubi-frontend-six.vercel.app/demo/#mission) · [Integration planner](https://qubi-frontend-six.vercel.app/developers/#architecture)

## Repositories

| Project | What lives here |
| --- | --- |
| [**protocol**](https://github.com/qubi-protocol/protocol) | Batch v1 wire specification, Rust Solana registry and operator tooling, and archived proof replay. |
| [**sdk**](https://github.com/qubi-protocol/sdk) | TypeScript SDK, the `qubi` CLI, and conformance tests. |
| [**backend**](https://github.com/qubi-protocol/backend) | Next.js and TypeScript API running the public npm SDK and the archived receipt checks. [API contract](https://github.com/qubi-protocol/backend/blob/main/docs/api.md) |
| [**frontend**](https://github.com/qubi-protocol/frontend) | Next.js and TypeScript flight mission, WebGPU scene, and Tailwind/shadcn integration planner. |

## Follow the delivery

```mermaid
---
config:
  flowchart:
    nodeSpacing: 24
    rankSpacing: 28
---
flowchart TB
    O["Owner signs approval"] --> S("qubi seals files")
    S --> T["Existing transport"]
    T --> R(["Recipient opens file"])
    T --> A(["Local recovery audit"])
    classDef input fill:#172333,stroke:#536b82,color:#e6edf3
    classDef delivery fill:#0b2c3b,stroke:#4cb4cc,color:#ecfeff
    classDef result fill:#123629,stroke:#6ac4a0,color:#ecfdf5
    class O input
    class S,T delivery
    class R,A result
```

**qubi has logged over 1.06 billion VM cycles, 1,200+ recorded checks and model cases, and 22 verified proof receipts.** VM cycles measure classical guest execution. [Recorded research](https://qubi-frontend-six.vercel.app/#evidence-counts)

## Where qubi stands

- The public SDK uses ML-KEM-768 for recipient key establishment and ML-DSA-65 for owner approvals. Its local audit uses private witnesses to check the delivery. [Batch format](https://github.com/qubi-protocol/protocol/blob/main/docs/PROTOCOL.md) · [CLI walkthrough](https://github.com/qubi-protocol/sdk/blob/main/docs/CLI.md)
- The V14 research replay verifies two saved receipts for the exact encrypted delivery. Quantum soundness and transcript privacy for the concrete verifier remain open research questions. [Replay V14](https://github.com/qubi-protocol/protocol/tree/main/research/v14) · [Security scope](https://github.com/qubi-protocol/protocol/blob/main/SECURITY.md)
- The Rust registry is live on Devnet with the batch v1 manifest and a synthetic delivery checkpoint. Sealing, recovery, and proof verification happen off-chain. [Devnet program](https://solscan.io/account/8Ycr8zFYo8EK3McFW5erzBkSJWGpXgpF54s6WKB6FoEL?cluster=devnet) · [Registry specification](https://github.com/qubi-protocol/protocol/blob/main/docs/ARCHITECTURE-SOLANA.md)
