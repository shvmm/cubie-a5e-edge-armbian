# Armbian for Radxa Cubie A5E — Ubuntu resolute, XFCE, edge kernel 7.3.6

Images are published under [Releases](../../releases).

Built from [armbian/build](https://github.com/armbian/build) with:

```
./compile.sh build BOARD=radxa-cubie-a5e BRANCH=edge RELEASE=resolute \
  BUILD_MINIMAL=no BUILD_DESKTOP=yes DESKTOP_ENVIRONMENT=xfce DESKTOP_TIER=minimal \
  DESKTOP_ENVIRONMENT_CONFIG_NAME=config_base DESKTOP_APPGROUPS_SELECTED="" \
  KERNEL_CONFIGURE=no KERNELBRANCH=tag:v7.3.6 MAINLINE_MIRROR=github
```

Flash the `.img.xz` with balenaEtcher or `xzcat image.img.xz | sudo dd of=/dev/sdX bs=4M status=progress`.

## Building a new image

Go to **Actions → Build Armbian image → Run workflow**. The job builds on a native arm64 GitHub runner
and publishes the image (`.img.xz` plus its `.sha` checksum) as a new pre-release here.
