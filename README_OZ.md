# SUSFS OZ — Linux 4.9 / SUSFS v2.4.0 / BakaSU

Copy `.github/` and `Patches/` into the build repository, preserving paths.
Do not apply older combined MemInfo+CPUInfo or StatFS v2/v3 patches as well.
Use a fresh source checkout or reverse the old extensions first.

Call the existing base SUSFS action after BakaSU installation, then call the OZ action before building the kernel and before compiling BakaSU userspace:

```yaml
- name: Patch SUSFS
  uses: ./.github/workflows/patch-susfs
- name: Patch SUSFS OZ
  uses: ./.github/workflows/patch-susfs-oz
  env:
    SUSFS_OZ_ENABLE: 'true'
    SUSFS_OZ_MEM: 'true'
    SUSFS_OZ_CPU: 'true'
    SUSFS_OZ_STATFS: 'true'
```

Requires existing `SUSFS_ENABLE=true`, `KERNEL_VERSION=4.9`, `KERNEL_ARCH`, `DEFCONFIG_NAME` and `GITHUB_WORKSPACE/device_kernel`. The CPU extension requires arm64.
All switches default to false when absent. Optional `SUSFS_OZ_PATCH_DIR` overrides the patch folder. Default search is `/tmp/Patches/Patch/susfs_oz`, then the build repository's `Patches/Patch/susfs_oz`. Set `SUSFS_OZ_BAKASU_ROOT` to the full BakaSU repo when auto-detection via `device_kernel/drivers/kernelsu` is insufficient. Its `kernel/` must be the driver being built, and its `userspace/` must be present. Use patched userspace when building ksud; this action does not build or package ksud.

Each feature consists of one kernel patch and one BakaSU driver+userspace patch. Command IDs: MemInfo 0x60060, CPUInfo 0x60070, StatFS 0x60040. These preserve Balanced and StatFS v3 behavior and ABI. Runtime defaults remain disabled. MemInfo reports additional memory using the previous 65/25/10 and 80% ratios, only in reporting paths; CPUInfo remains limited to eight logical CPUs; StatFS reports bytes with block-size rounding, with no 87% factor. No physical capacity or CPU capability is added. Reporting availability above physical capacity can cause OOM/ENOSPC.

The action fails on missing sources, incompatible version, missing patch or patch conflict. It checks all selected patches before applying them and skips already applied patches. Selected Kconfig options are enabled. Unselected options are disabled if present when at least one extension is selected. Turning all options off skips changes entirely; use a clean checkout to remove previously applied source changes. Patches do not apply over the previous combined extensions.

Validation: Git apply and diff --check on all 15 ordered nonempty subsets in each source tree; local action shell syntax and YAML parsed; local all-features application and repeated run passed. Kernel test tree was reconstructed from supplied SUSFS and patch contexts, not the full LineageOS checkout. BakaSU tests used the supplied source archives, normalized to LF. No complete kernel or Rust build or device runtime test was performed. Existing base action is unmodified (its version log is 2.2.00 although the supplied base header reports v2.4.0).
