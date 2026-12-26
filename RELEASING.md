# Release checklist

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
