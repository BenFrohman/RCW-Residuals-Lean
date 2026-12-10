# Official CI kernel certificate: run 47098323901 on commit 5f008294

`kernel-certificate-run47098323901.zip` is the GitHub Actions artifact `kernel-certificate`
(artifact id 15714662406) from the push run of the workflow "Kernel certificate":

- Run: https://github.com/BenFrohman/RCW-Residuals-Lean/actions/runs/47098323901 (conclusion: success)
- Commit: 5f008294ee7f653ad5c988712980e5aea839b982 (main, "Merge pull request #3 from BenFrohman/ga50-ci-layout")
- Run date: 2026-12-03 05:41 CT (11:41 UTC)
- Artifact expires on GitHub: 2027-03-03
- Zip SHA-256: 446e4cc5d0b8089b11fe725f3672b9438fd0957aaa5ac7a83effa8afbfba2425

The zip is committed byte-for-byte as GitHub produced it (downloaded from the artifact API; its
members were checked against `gh run download` of the same artifact). The Lean sources, lakefile,
lake-manifest.json and lean-toolchain at 5f008294 are identical to those on `main` when this file was added.

Contents (10 files, unmodified; SHA-256 of each in `SHA256SUMS.txt`):
KernelCertificateAudit.lean, axioms.raw.txt, axioms.txt, build.log, environment.txt, lake-manifest.json, lake-manifest.json.sha256, leanchecker.txt, modules.txt, sorry-scan.txt.

Result lines, quoted from the files:
- environment.txt: `lean-toolchain: leanprover/lean4:v4.14.0`
- build.log: `Build completed successfully.`
- sorry-scan.txt: `RESULT: 0 hits`
- axioms.txt: `AUDIT PASS: 8 theorems in 2 modules depend only on propext, Classical.choice, Quot.sound (or on no axioms)`
- leanchecker.txt: `RESULT: 3 of 3 modules replayed through the kernel, 0 failures`

Why a zip and not the extracted files: the artifact's generated `KernelCertificateAudit.lean`
has no module header and is not a built module, so committing it extracted would put an
unbuilt `.lean` file in the tree. The zip keeps every artifact file exactly as CI produced it.

The older certificate files elsewhere in certificates/ (run 43937933851) are unchanged and kept as history.
