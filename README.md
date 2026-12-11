# Moto G Play 2021 (guamna) — Nura/postmarketOS packages and host tools

Companion to [pmaports-motorola-guamna](https://github.com/ShapeShifter499/pmaports-motorola-guamna)
(branch `device-motorola-guamna`), like [lg-v30-joan-pmos-packages](https://github.com/ShapeShifter499/lg-v30-joan-pmos-packages)
for the LG V30. Docs: [moto-g-play-2021-port](https://github.com/ShapeShifter499/moto-g-play-2021-port).

There is no vendor firmware here, and there won't be: on Nura, msm-firmware-loader reads
it from the phone's own partitions at boot.

## tools/guamna-boot

Motorola's bootloader refuses a boot image whose dtb section is not its own SoC DTB set
(see [docs/BOOTLOADER.md](https://github.com/ShapeShifter499/moto-g-play-2021-port/blob/master/docs/BOOTLOADER.md)).
Linux does not use that section (the guamna kernel embeds its mainline DTB), so
`guamna-boot` swaps the phone's own DTBs into a pmbootstrap boot.img and RAM-boots it:

```sh
# once, with the phone in Android (LineageOS userdebug: adb root works)
guamna-boot extract-dtb
# every boot: nothing is flashed
guamna-boot boot boot.img          # e.g. from `pmbootstrap export`
guamna-boot repack in.img out.img  # just write the repacked image
```

Needs Python 3 and android-tools (adb, fastboot, mkbootimg, unpack_bootimg). The DTB is
saved to `~/.local/share/guamna/abl-dtb` (override with `$GUAMNA_ABL_DTB`) and is never
committed anywhere.
