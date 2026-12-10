# Security policy

## Reporting a vulnerability

Report vulnerabilities privately through GitHub: https://github.com/nirholas/bitrefill-plugin/security/advisories/new. Please do not open a public issue for a security problem.

## Scope

These handlers receive Bitrefill credentials (a Personal API token, or a Business/Affiliate API ID and secret) in the request body and forward them to `https://api.bitrefill.com/v2`. They also create invoices that spend a Bitrefill balance or request crypto payment. Reports about credential leakage, request forgery, unintended spending, CORS misconfiguration or injection in the standalone storefront (`api/bitrefill-store/app.ts`) are in scope.

The code keeps no state and has no database. Issues in Bitrefill's own API or in the Vercel platform should be reported to those vendors.

## Supported versions

Only the latest commit on `main` is maintained.

<!-- pq-crypto:start -->
## Cryptography and post-quantum readiness

Reviewed 2026-12-10 against NIST FIPS 203 (ML-KEM), FIPS 204 (ML-DSA) and FIPS 205 (SLH-DSA), NIST IR 8547 and NSA CNSA 2.0.

| Area | What this repository uses | Quantum status |
|---|---|---|
| Transport (Node.js) | TLS comes from the OpenSSL bundled with Node. Run it on Node 24 LTS, or Node 22.20 or later. | Node 22.20+ and 24.5+ bundle OpenSSL 3.5, which offers the hybrid X25519MLKEM768 key exchange (X25519 plus ML-KEM-768, FIPS 203) by default. Node 18 and 20 are end of life and bundle OpenSSL 3.0, which cannot negotiate it. |
| Keys and signatures | A scan with three.ws `pq-scan` finds no key exchange, signature or wallet key code in this repository. | Nothing to migrate beyond the transport above. |

Dates that apply: NIST IR 8547 (final, October 2026) deprecates quantum-vulnerable signatures and key establishment (RSA, ECDSA, EdDSA, ECDH) after 2030 and disallows them after 2035, and disallows 112-bit symmetric ciphers in 2030. CNSA 2.0 requires quantum-resistant algorithms in new US National Security System acquisitions from 2027-01-01. AES-256 and SHA-256 or stronger keep their security margin against quantum search.

Report a weakness in this section the same way as any other vulnerability. To re-run the scan: `node scripts/pq-scan.mjs <path-to-this-repo>` from [nirholas/three.ws](https://github.com/nirholas/three.ws).
<!-- pq-crypto:end -->
