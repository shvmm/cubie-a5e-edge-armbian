# Armbian for Radxa Cubie A5E — Ubuntu resolute, XFCE, edge kernel

Images are published under [Releases](../../releases).

Built from [armbian/build](https://github.com/armbian/build) with:

```
./compile.sh build BOARD=radxa-cubie-a5e BRANCH=edge RELEASE=resolute \
  BUILD_MINIMAL=no BUILD_DESKTOP=yes DESKTOP_ENVIRONMENT=xfce DESKTOP_TIER=minimal \
  DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base DESKTOP_APPGROUPS_SELECTED="" \
  KERNEL_CONFIGURE=no REVISION=<pre-release> KERNELBRANCH=tag:v<edge kernel> MAINLINE_MIRROR=github
```

Flash the `.img.xz` with balenaEtcher or `xzcat image.img.xz | sudo dd of=/dev/sdX bs=4M status=progress`.

## How images are built

`.github/workflows/build-image.yml` runs only when you start it: **Actions → Build Armbian image → Run workflow**.
Each run resolves, at that moment:

- the newest [armbian/community](https://github.com/armbian/community/releases) **pre-release** (used as the image version,
  built with the armbian/build `main` commit that was current when it was published), and
- the newest point release of the kernel series the **edge** branch uses.

It builds on the newest Ubuntu arm64 GitHub runner (currently `ubuntu-26.04-arm`) and publishes a pre-release here named `<armbian-version>-edge-<kernel>`,
with the `.img.xz` and its `.sha` checksum. If that release already exists, the run logs "Build already exists" and stops without building.

## DRAM profiles

Some Cubie A5E boards hang in U-Boot SPL right after `Trying to boot from MMC1`, after the DRAM test
has passed. The **dram_profile** option of the workflow picks which DRAM timings U-Boot tries first:

- `armbian` (default): Armbian's own order.
- `vendor-v1.2-2gb`: Radxa's vendor BOOT0 timings for v1.2 2 GiB boards first, with Armbian's sets kept
  as fallbacks. Release tags of such builds end in `-dram-vendor-v1.2-2gb`.

Profiles live in `dram-profiles/<name>/` and replace Armbian patches with the same path. If Armbian moves to a new
U-Boot version, the run stops with "DRAM profile out of date" until the profile is updated.

### Swapping only U-Boot

Run the workflow with **target = uboot** (and the DRAM profile you want). It publishes a pre-release tagged
`uboot-<armbian-version>-dram-<profile>` with `u-boot-sunxi-with-spl.bin`, the `.deb`, the U-Boot `.config` and checksums.
Write it onto an already-flashed SD card (the whole card, not a partition):

```
sudo dd if=u-boot-....bin of=/dev/sdX bs=1024 seek=8 conv=fsync
```
