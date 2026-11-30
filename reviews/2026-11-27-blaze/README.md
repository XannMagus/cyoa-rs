# Blaze trial development log

2026-11-27. **Do not adopt Blaze as this repository's build/test replacement.**
No tested version successfully ran hello-world on this Arch Linux x86_64 host,
so this trial establishes neither a performance benefit nor project compatibility.
Cargo, pinned Nextest, doctests and both mutation gates remain unchanged.

## Observed blockers

- Release `0.20261122.0` installed, but its published binary lacked the pinned
  toolchain records. The suggested `blaze-toolchain` utility was a placeholder.
- A source bootstrap generated toolchain records and a matching local executable.
  Both hello-world and this workspace then failed because the release's
  `STD_SCRIPT_CFG` had no `x86_64-unknown-linux-gnu` entry. The project check
  explicitly reported that names/types/borrows had not been checked.
- Older upstream-pinned `0.20261105.4` fetched its toolchain and compiled
  hello-world, but failed at linking: the host's `Scrt1.o` contained a `.sframe`
  section unsupported by `blaze-link`. It also refused the required block-sharing
  clone on tmpfs. Its trial daemon was stopped.
- Sandbox execution hit `io_uring_setup` EPERM. Approved runs outside the sandbox
  still encountered the platform/linker failures above; no host security settings
  were changed to manufacture success.

The source trial used release commit `c4a58c9ecc8611a950ba2d5217f241d91ea212da`.
The generated toolchain and binary were local test artifacts, not a repaired
published release. The CYOA trial used a temporary source copy. Project code,
Cargo configuration, CI and registered test expectations were not changed.

## When reconsideration would be useful

Revisit only after a release supports this host's target and linker inputs and
actually builds/runs the workspace. A faster local loop would still need a
separate integration design: no verified Blaze path for the pinned cargo-mutants,
Nextest and Cargo doctest/compile-fail gates was established. Do not count a Blaze
check as evidence for TESTING-001 or replace the existing completion gate.

Primary references for the investigated release:

- [Toolchain writer](https://github.com/indexable-inc/blaze/blob/v0.20261122.0/scripts/src/bin/toolchain_cut.rs)
- [Placeholder toolchain utility](https://github.com/indexable-inc/blaze/blob/v0.20261122.0/crates/blaze-toolchain/src/bin/blaze-toolchain.rs)
- [Platform configuration](https://github.com/indexable-inc/blaze/blob/v0.20261122.0/crates/blaze-world/src/toolchain.rs)

Only the actionable trial result and reasons are retained here. Temporary build
paths, installer transcripts and superseded intermediate conclusions are not
required for the roadmap; Git history suffices for earlier document versions.
