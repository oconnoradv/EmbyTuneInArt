# Pre-release checks

Use this checklist for each pack or tool release. Record the exact source
revision, release tag, ZIP names and SHA-256 hashes, test environment and
versions, outcomes, evidence references, reviewer, and release decision in the
approved evidence store. Do not store credentials, private logs, or sensitive
diagnostics in this repository. This is a risk-based checklist, not a
certification or a claim of compliance.

The checklist adapts the pre-release baseline and file-processing guidance
from `project-release-checks` revision
`26964554e8953ce5f6d16a61820839c60d10c196`. The repository's contents remain
private; only the reviewed, non-sensitive secret-scanning job is copied here.

## Automated checks

- Run the `Validate` workflow on the exact release revision. It runs the
  Windows offline tests, selected PowerShell security analysis, and Gitleaks
  against full Git history and the checked-out files. A scan failure, missing
  history, download/checksum failure, or finding is not a clean result.
- Review the release diff, security-sensitive code and tests, external
  interactions, and generated content. Human-review AI-assisted changes and
  record any untested behavior; never use real secrets or sensitive data in
  tests or release evidence.
- On the Windows release machine, run the applicable offline tests, including
  the pack-contract test:

  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Scoped-Artwork.Tests.ps1
  powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Category-Artwork.Tests.ps1 -Output "$env:TEMP\category"
  powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Genre-Decades.Tests.ps1 -Output "$env:TEMP\decades"
  powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Genre-PackNaming.Tests.ps1 -Output "$env:TEMP\naming"
  powershell -NoProfile -ExecutionPolicy Bypass -File .\tests\Artwork-PackContract.Tests.ps1 -Output "$env:TEMP\contract-check"
  ```

  The pack-contract test needs local Windows fonts that are not available on
  GitHub hosted runners.
- Run live catalog integration checks when catalog behavior changed. Record
  which tests used fixtures versus the live TuneIn catalog; never treat a
  fixture run as a live-service check.
- Review dependency and runtime scope. This repository has no package-manager
  dependency manifest; record the PowerShell edition/version, Windows/.NET
  image-decoding runtime, fonts, bundled assets, and external catalog or
  geometry data sources used by the release. Check the applicable vendors'
  support and advisories; do not treat the absence of a package manifest as a
  dependency scan.

## Artifact and manual checks

- Build each candidate ZIP from the intended revision. Verify the generated
  manifest, required notices, image hashes, archive contents and sizes, and
  compare the final assets with the release notes. Keep the exact artifact
  hashes in the release evidence.
- Review representative cards visually and inspect any changed artwork,
  licensing/provenance notices, and generated output for unintended content.
- For a pack release, install the actual candidate ZIP on an isolated Emby
  Server with a compatible TuneIn plugin. Record Emby, plugin, OS and runtime
  versions; verify upload, pack discovery and expected artwork after refresh,
  and removal or rollback. The offline generator tests do not prove live host
  compatibility. If no host test can be performed, record it as unverified,
  not as a pass.
- Accessibility testing is N/A for releases that contain only static artwork
  and command-line tooling, with that rationale recorded. If a release changes
  a user-facing web or embedded interface, test applicable WCAG 2.2 Level A
  and AA criteria on supported clients, including keyboard/focus, screen
  reader, labels, contrast, errors, zoom and reflow; record the methods,
  environments and untested criteria. Automated checks alone do not establish
  conformance.
- Review the published files and release metadata, supported plugin/schema
  compatibility, notices and license terms, and installation/rollback
  instructions. Release only when each applicable check passes or the release
  owner approves a documented exception with its risk, mitigation, owner,
  approver and expiry; an exception does not turn a failure into a pass.
  Record the release decision and any remaining risks.

The Gitleaks workflow job is adapted from the guidance revision above and pins
the scanner release checksum and checkout action. It scans fetched Git history
and working-tree files, not external release attachments, unfetched branches,
or deployed hosts. Gitleaks is not exhaustive; inspect repository scanner
configuration and exclusions, and use GitHub secret scanning and push
protection as complementary controls.
