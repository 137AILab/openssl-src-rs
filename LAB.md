# 137lab branch: OpenSSL 4.1.1 for `openssl-sys`'s `vendored` feature

This branch exists for one purpose: to let `openssl-sys` 0.9.x's `vendored` feature, which requires
`openssl-src ^300.2.0`, build OpenSSL 4.1.1. 137lab-platform selects it with
`[patch.crates-io] openssl-src = { git = "https://github.com/137AILab/openssl-src-rs", rev = "..." }`
(ADR-0151 in 137AILab/137lab-platform).

What differs from upstream tag `400.1.0+4.1.0` (ae1daee):

- `openssl/` is the source tree of the release tarball `openssl-4.1.1.tar.gz`
  (sha256 `cb6a1080edd2f71fd0cf785d57df479fe67998aa166151f407cb50e50db8fc62`, as published at
  https://github.com/openssl/openssl/releases/tag/openssl-4.1.1), committed as files instead of a
  submodule, so a Cargo git dependency does not clone OpenSSL's history. 6,063 files, the same
  count as the tarball.
- `Cargo.toml`'s version is `300.401.1+4.1.1`: a 300.x number so the patch satisfies `^300.2.0`;
  `401.1` reads "4.1.1".

Nothing in `src/` is changed. To bump: branch from the upstream tag for the new OpenSSL line,
replace `openssl/` with the new release tarball after checking its published sha256, set the
version to `300.<major><minor>.<patch>+<x.y.z>`, and pin the new commit in ADR-0151's record.
