# Release checklist

## Repository and publisher boundary

- This checklist applies to repositories maintained under `HoneyBadgerUniverseLLC`. Confirm the canonical owner and repository, local checkout remote, intended branch/tag, and destination before a push or release. Do not publish personal projects from this account.
- Keep release artifacts, CI configuration, signing credentials, store publisher accounts and support records associated with the correct project and ownership side. Confirm the intended publisher before submitting to a store; do not transfer a repository, signing identity or listing without James's explicit approval.
- A link, shared name or shared engine does not change ownership or licensing. Cross-account source reuse must preserve the applicable license, copyright, attribution and upstream revision. Keep existing grants and third-party restrictions intact.
- Do not expose private projects, credentials or internal evidence in a public profile, directory or release.

## Qualification and publication

1. Confirm the intended version and scope; use the project's qualification gates.
2. Verify source, license, attribution and supported target platforms.
3. Run the appropriate CI and hardware tests. Do not describe an incomplete test as passing.
4. Build release artifacts from the exact tag; where downloadable files are published, produce SHA-256 checksums and verify them.
5. Write release notes: changes, supported platforms, installation, known limitations, qualification evidence, and links to documentation.
6. Publish through the approved distribution channel. Verify downloads and checksums after publication. Keep submission records, credentials and internal evidence private. No release is required for documentation-only changes.

## Artifact provenance and dependency inventory

- For supported public GitHub Actions release builds, generate provenance for the exact final artifact before publishing, using the official GitHub attestation action and job-scoped OIDC/attestation permissions. Verify with `gh attestation verify <file> --repo OWNER/REPO`. Do not attest a manually downloaded or previously published file as if it were built by the current workflow.
- Produce an SPDX or CycloneDX SBOM from the exact release build or dependency lockfiles where applicable. Validate it and attach it with the release; a GitHub dependency-graph export is a useful current-source inventory but not a release SBOM.
- For offline, hardware or manually built releases, record the source commit, build tools, target hardware, checksum and qualification evidence. Do not claim cryptographic build provenance unless it exists.
- Retain existing license and copyright notices, and recognize actual contributors through GitHub history and applicable attribution files.
