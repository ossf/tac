# 2026 Q4 Sigstore

## Post-quantum cryptographic readiness

Following the community's earlier timeline and design work, we published [Post-Quantum Cryptography for Sigstore](https://blog.sigstore.dev/pqc-sigstore)
in early October to announce our accelerated roadmap for post-quantum cryptographic (PQC) signing ahead of 2029 industry and government migration deadlines.

Over the last quarter, the effort moved from design into active implementation and staging deployment.
We stood up a PQC-enabled `rekor-tiles` instance and an ML-DSA-signed TUF root in staging for the public-good deployment,
and shipped experimental ML-DSA support in `sigstore/sigstore` v1.11.0, Fulcio v1.10.1 (RFC 9881 ML-DSA certificates), and Timestamp Authority v2.2.0 for private deployments. 
Active client implementation is now underway across `sigstore-go`, `sigstore-python`, `sigstore-java`, and `cosign` for ML-DSA and a new v2 bundle,
alongside an ecosystem adoption guide targeting test readiness by the end of 2026 and production-ready infrastructure by mid-2027.

## OpenSSF TI-funded PQC security audit and specification writing

The OpenSSF TAC approved two funding requests this quarter to support the PQC transition ahead of production rollout:

* **[Sigstore PQC Design, Code & Infrastructure Audit](https://github.com/ossf/tac/issues/668) ($90,000):** Funds a comprehensive external audit covering the PQC architectural design and updated threat model, GCP staging infrastructure, and new PQC signing and verification workflows in the Go, Python, and Java clients. This request has been moved to next quarter.
* **[Sigstore PQC Specification Technical Writing](https://github.com/ossf/tac/issues/666) ($50,000):** Engage with a technical writer to author and modernize the Sigstore PQC specifications alongside the engineering rollout.

## Public-good infrastructure hardening and scale

In November, we [hardened](https://blog.sigstore.dev/rekor-public-instance-hardening/) the public-good Rekor instance by disabling uploads for several legacy entry types that are unsupported by Sigstore client tooling and saw minimal usage, reducing the public attack surface with no impact on Cosign or Sigstore SDK users.

Usage of the public-good transparency log continued to grow, crossing 3.22 billion total entries (roughly 359 million entries per month). High-volume adopters are actively transitioning writes from Rekor v1 to Rekor v2 (`rekor-tiles`) to reduce operational load.

## Client releases and Cosign v4 progress

Work toward Cosign v4 accelerated with significant refactoring and cleanup of deprecated flags,
simplifying the codebase ahead of PQC support.
