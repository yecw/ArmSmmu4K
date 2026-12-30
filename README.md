# ArmSmmu4K

ARM SMMU translation with 4 KiB pages, 2 MiB L2 block descriptors, and 64 KiB L3 contiguous runs (bit 52) with partial-unmap splitting and single-pass leaf publishing.

UniXNU uses this kit for GPU and peripheral SMMU paths in both the default 16 KiB CPU hybrid and the optional 4 KiB CPU mode.

Sources match [UniXNU/ArmSmmu4K](https://github.com/UniXNU/ArmSmmu4K) at `caa70b01196ddc4c19f464076478aece48e1e389`. The older kebab-ios16-gpu vendored copy was not used.

Build and interface details: [documentation](https://unixnu.com/reference/components). Page-table rules: [page tables](https://unixnu.com/porting/page-tables). Component sources and dependencies: [catalog](https://unixnu.com/reference/components).
