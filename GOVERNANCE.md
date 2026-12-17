# Governance — cruzx-attestor (Aurorax3)

## Decision authority

- Repository owner: @dhe-cruzer69
- All merges to `main` require the Blacksteel CI baseline to pass.
- Security-sensitive changes (attestation format, key handling, provenance claims) require explicit owner review.

## Principles

1. **Evidence over claims** — no attestation capability is advertised until it has a failing test that proves the boundary.
2. **Fail-closed** — missing checks, unsigned artifacts, or untested paths are treated as failures.
3. **SLSA-oriented** — prefer verifiable provenance over trust-by-assertion.
4. **Human control on uncertainty** — high-impact actions remain behind explicit approval until proven safe.

## Change process

1. Open a pull request.
2. CI baseline must be green.
3. For security or attestation changes: document the threat model and the negative test that would catch a bypass.
4. Owner merges after review.

## Security reporting

See [SECURITY.md](SECURITY.md). Do not open public issues for vulnerabilities.

## Brand & naming

This repository is the living implementation of **cruzx-attestor** under the CruzX Blacksteel Protocol.  
Visual identity: Geometric Dragon + Hexagon.
