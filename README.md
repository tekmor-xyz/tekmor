# Tekmor

> *τέκμωρ — a fixed boundary that brings structure to the formless void; a sure sign, a token of proof.*

Trustless, privacy-preserving KYC for zero-knowledge blockchains.

## The problem

On-chain protocols increasingly need KYC compliance — lending, dark pools, regulated asset trading — but existing approaches force a tradeoff: either users hand over identity documents to every protocol (leaking personal data), or a single trusted intermediary vouches for users (creating a centralization bottleneck). Neither is acceptable for a privacy-first chain.

## How Tekmor works

```
User ──► TEE Enclave (hardware-isolated, operator sees nothing)
           │  submits identity docs / provider session
           ▼
         Enclave calls KYC provider via cert-pinned TLS
           │  provider returns: "verified, age: 34, jurisdiction: EU"
           ▼
         Enclave signs attestation with enclave-held key
           │  (key never leaves the TEE)
           ├──► Commitment written to on-chain registry
           └──► Leaf preimage returned to user (private receipt)

  ── later ──

User generates ZK proof locally (using their receipt + Merkle path):
  "I know a leaf in the KYC tree such that:
    - it has not expired
    - attribute X is true (e.g. age >= 18)"
  ...without revealing WHICH leaf.

Protocol verifies proof → grants access.
```

**Three steps. Full privacy. No trusted middleman.**

1. **Verify once** — submit documents to a KYC provider through the enclave. The provider verifies you. The enclave ensures nobody else sees your data.
2. **Get attested** — the enclave writes a cryptographic attestation to the on-chain registry. Your identity is never stored — only proof that you passed.
3. **Prove anything, reveal nothing** — generate ZK proofs locally: "I'm over 18," "I'm not sanctioned," "I'm accredited" — without revealing which attestation is yours.

## Architecture

### TEE-agnostic issuance

The enclave is written in Rust using [Fortanix EDP](https://edp.fortanix.com/). The same codebase compiles to both **AWS Nitro** and **Intel SGX**. Operators choose their TEE backend. No single-vendor lock-in, no dependency on third-party networks.

### Chain of trust

```
Open-source enclave code
  └─ deterministic build → enclave image
       └─ PCR / MRENCLAVE values published on-chain
            └─ Hardware TEE enforces isolation (operator sees nothing)
                 └─ Cert-pinned TLS → only connects to real KYC providers
                      └─ Enclave re-signs attestation with Ed25519/Falcon
                           └─ On-chain verifier checks signature
                                └─ Attestation stored in registry → users prove via ZK
```

### On-chain verification

TEE attestations use P-384/ECDSA signatures, which are expensive to verify on-chain. Instead, Tekmor uses **enclave re-signing**: the enclave verifies the TEE attestation internally, then re-signs with a key the target chain can verify natively. The enclave's public key is bound to its PCR/MRENCLAVE values on-chain.

### Selective disclosure

Users prove predicates over attributes without revealing the full attestation:

- "I am over 18" — without revealing exact age
- "I am not in a sanctioned jurisdiction" — without revealing which country
- "I am a verified user" — without revealing anything else

### Multi-issuer support

The registry supports multiple KYC providers, each with their own subtree. Protocols choose which issuers they trust:

- Dark pool: "I accept Onfido OR Jumio"
- Neobank: "I only accept Sumsub"
- DEX: "Any issuer in the registry"

## Repos

| Repo | What | Status |
|---|---|---|
| **[tekmor](https://github.com/tekmor-xyz/tekmor)** | Architecture, specs, docs | This repo |
| **[tekmor-enclave](https://github.com/tekmor-xyz/tekmor-enclave)** | Rust enclave — KYC bridge, attestation signing, cert pinning | In progress |
| **[tekmor-contracts](https://github.com/tekmor-xyz/tekmor-contracts)** | Smart contracts — attestation registry, proof verification | In progress |

## License

MIT — see [LICENSE](LICENSE).
