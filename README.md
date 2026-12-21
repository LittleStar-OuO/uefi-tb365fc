# uefi-tb365fc

Mu-Silicium firmware for the Lenovo Xiaoxin Pad 12.1 (2025), TB365FC, MediaTek MT6835. This is the firmware layer of the UniXNU port, not an Android installation package.

> **Development only.** Android owns slot A; never flash it. The current iPadOS diagnostic layout uses B. Hardware runs are paused pending investigation of an early fastboot return. Do not replay single-system partition recipes or overwrite userdata.

## Scope and evidence

Earlier hardware runs reached the UniXNU menu, Advanced Logger and a 1600 × 2560 BOE HX83122B scanout. Later integrated diagnostic builds reached XNU and SpringBoard. Those observations do not qualify a fresh firmware build or automatic recovery. See [firmware notes](PORTING.md) and the active device repository's `porting.toml` for separate evidence.

- `Platforms/Lenovo/tb365fcPkg`: board DSC/FDF, keypad, memory handoff and boot-volume drivers. The development FD is 4 MiB at `0x40000000`.
- `Silicon/MediaTek/MT6835Pkg`: platform libraries derived from MT6833. Unverified hardware tables must not be treated as measurements.
- `BootRamdiskDxe` tries the FDT initrd before its embedded-payload fallback. The local implementation is not the shared `UniXNURamDiskDxe` recommended by the [current integration guide](https://unixnu.com/porting/uefi-firmware#required-integration). Review that difference before migration.
- `Mu_Basecore` is pinned at `3c9c7b2e21`; check the applied changes against `Resources/MuPatches` before rebuilding. Do not apply a patch twice.

## Build

Use the [UniXNU build guide](https://unixnu.com/building) in a clean environment with Python, the configured EDK II toolchain and the device's firmware submodules. From the **UniXNU framework** checkout, after resolving the board configuration and preparing the tree:

```sh
D=../UniXNU-tb365fc
python3 scripts/porting-record.py check --device "$D"
./unixnu build firmware --uefi ../uefi-tb365fc -D "$D"
```

Place the [measured DTB](Resources/DTBs/README.md) in the ignored input path before building. The device recipe temporarily applies `Resources/MuPatches/TB365FC.patch` to the framework-selected edk2 source. Do not also apply the five standalone patches.

The board's `[firmware]` section supplies the framework packages, including `UniXNUPkg` and `DarwinBootPkg`. The expected DEBUG output is `Build/tb365fcPkg/DEBUG_CLANGPDB/FV/SILICIUM_UEFI.fd`. Check the FD size, reservation map and payload location independently. A successful build is not proof of a hardware boot.

## Provenance

Derived from [Mu-Silicium](https://github.com/Project-Silicium/Mu-Silicium) via the camellia reference tree, with the merlinx direct-boot platform as a starting point. [Building.md](Building.md) describes the generic upstream environment; [PORTING.md](PORTING.md) records TB365FC-specific constraints. Keep machine paths, owner keys, stock images and raw hardware logs outside Git.
