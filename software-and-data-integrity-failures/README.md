# Software or Data Integrity Failures — OWASP Top 10 (A08)

**Category:** Security Design Principles — Software and Data Integrity Failures (OWASP Top 10, A08:2021)
**Platform:** Conceptual / Methodology Notes

## Overview

**Software or Data Integrity Failures** occur when an application relies on code, updates, or data it assumes to be safe — without actually verifying its authenticity, integrity, or true origin. Unlike injection or access-control flaws, this category is fundamentally about **misplaced trust**: trusting that something hasn't been tampered with, instead of proving it.

## What Falls Under This Category

- **Trusting software updates without verification** — auto-update mechanisms that pull and install new code without checking a cryptographic signature against a known-good publisher key, opening the door to a compromised update server pushing malicious code directly to every client.
- **Loading scripts or configuration files from untrusted sources** — e.g. pulling a JavaScript library from a third-party CDN, or reading a configuration file from a shared/writable location, without validating its integrity before execution.
- **Failing to validate data that impacts application logic** — accepting input (feature flags, pricing data, permission flags) that directly drives security-relevant decisions, without checking whether that data has been altered in transit or at rest.
- **Accepting binaries, templates, or JSON files without confirming integrity** — deserializing or executing structured data (serialized objects, document templates, configuration bundles) sourced externally, with no signature or checksum verification, creating a path for insecure deserialization or template-injection style attacks layered on top of the base trust failure.

## Why This Category Matters

This class of vulnerability is particularly dangerous because it often sits **upstream** of the application's own code — a vulnerability here doesn't require finding a bug in the application logic itself; it requires compromising something the application already trusts implicitly (a CI/CD pipeline, a third-party dependency, an update channel, a plugin marketplace). The 2021 Solarwinds-style supply-chain compromise pattern is the canonical real-world example of this category at scale: attackers don't need to breach the target directly if they can poison something the target already trusts and pulls in automatically.

## Key Takeaways

- **"Where did this come from, and can I prove it hasn't changed?" is the core question this category is built around** — every other detail (updates, scripts, configs, binaries) is just a different surface where that question goes unasked.
- **This is fundamentally a supply-chain and trust-boundary problem**, not a code-level bug — fixing it usually means adding a verification step (signatures, checksums, provenance tracking) at a trust boundary, rather than patching application logic.
- **Automated, unattended update/load mechanisms are the highest-risk instances of this pattern** — anything that pulls and executes/incorporates external content without a human in the loop needs integrity verification baked in by design, since there's no manual check to catch tampering otherwise.
- **This category frequently compounds with others** — untrusted data accepted without integrity checks often then gets deserialized (insecure deserialization), executed (RCE), or trusted for authorization decisions (broken access control), making it a common root cause behind more specifically-named downstream vulnerabilities.

## Mitigation

- Verify **cryptographic signatures** on all software updates before installation, using a securely managed, offline-rooted trust chain for the signing keys.
- Use **Subresource Integrity (SRI)** hashes when loading third-party scripts/styles from CDNs, so the browser refuses to execute content that doesn't match the expected hash.
- Validate checksums/signatures on any configuration file, template, or data bundle loaded from a source outside the application's own trusted deployment pipeline.
- Apply strict **schema validation** to any externally sourced JSON/structured data before it's allowed to influence application logic or security decisions.
- Maintain a **Software Bill of Materials (SBOM)** and continuously monitor dependencies for known-compromised versions or unexpected changes.
- Secure the CI/CD pipeline itself (build servers, artifact repositories, signing infrastructure) as a high-value target in its own right, since a compromise there undermines every downstream integrity check.
- Avoid insecure deserialization of untrusted data entirely where possible; where unavoidable, use formats/libraries that don't permit arbitrary code execution during deserialization.

## Tools / Frameworks Referenced

- OWASP Top 10 (A08:2021 — Software and Data Integrity Failures)
- Subresource Integrity (SRI)
- SBOM tooling (e.g. Syft, CycloneDX) for dependency/provenance tracking

---
*Write-up by Fathy Nasef — Red Team / Penetration Testing practice notes.*
