# TB365FC firmware porting record

The active board checkout is `UniXNU-tb365fc`; its `porting.toml` carries the cross-layer record. These notes separate historical observations from unverified firmware assumptions. See [current scope and safety](README.md) before interpreting old measurements.

## Source of every value

The ZUXOS 1.1.10.122 package, LK logs and on-device measurements are distinct sources. Use the board inventory tools on copies of the stock inputs and identify the firmware revision with every capture.

| Data | Origin | Status |
| --- | --- | --- |
| CPU MPIDRs, GIC frames, timer, UART | stock `vendor_boot` base DTB | recorded in `mt6835.dtsi` |
| DRAM base and size | `MemTotal` 7,991,068 kB and `/proc/iomem` ending at 0x23fffffff | measured; the stock DTB carries a 1 GiB LK stub |
| Android header geometry | stock `vendor_boot` header | measured (tags/DTB 0x47C80000, ramdisk 0x66F00000, cmdline `bootopt=64S3,32N2,64N2`, pages 4096) |
| FD base/size | Development FD and LK menu observation | 4 MiB at 0x40000000; recheck each build |
| Panel | stock `dtbo` alternatives and LK log | BOE HX83122B, 1600 × 2560 on the development unit |
| PMIC | stock `dtbo` overlay | MT6377 confirmed; driver is still the MT6358-era placeholder |
| Storage | stock base DTB and scatter | UFS host enabled, both MSDC hosts disabled; scatter has EMMC and UFS layouts; board DSC selects non-eMMC; native XNU storage is separate |
| Device tree | stock DTBs plus hand-written skeleton | CPU/GIC/timer/touch/panel/PMIC recorded |

## Values to verify before changing hardware inputs

1. `Resources/Configs/tb365fc.toml`
   - `[uefi_fd] base` must equal `[boot_image] base + kernel_offset`.
   - `size` must equal the FDF FV size (`FD_SIZE` / `FD_BLOCKS`).
   - Distinguish historical wrapper settings from the stock v4 boot header. Verify the current LK log rather than assuming the header provides physical load addresses.
2. `Platforms/Lenovo/tb365fcPkg/tb365fc.dsc`
   - Check stack, memory size, framebuffer mode and SMBIOS strings. `PcdStorageIsEMMC` is FALSE; that setting does not implement a UEFI UFS driver.
3. `Platforms/Lenovo/tb365fcPkg/Library/MemoryMapLib/MemoryMapLib.c`
   - Review the stack, FD, payload window and MMIO ranges against the target firmware.
4. `Platforms/Lenovo/tb365fcPkg/Drivers/Tb365fcBootMemoryDxe/Tb365fcBootMemoryDxe.c`
   - Compare live device-tree carveouts and published memory ranges before DarwinBoot handoff. Preserve all reserved ranges.
5. `Silicon/MediaTek/MT6835Pkg/Library/*`
   - Clock tree, GPIO numbering, PMIC wrapper and MSDC tables are still the
     MT6833 tables renamed to MT6835. Validate each one against the stock DTB
     before enabling the corresponding DXE driver.
6. `Resources/DTBs/*.dts`
   - CPU MPIDRs, `timebase-frequency` and GIC frames now match the stock DTB;
     the memory node and every node exported with `unixnu,adt-name` still have
     to be reconciled with the live tablet inventory.

## Extraction checklist

Run these on the tablet or with the official firmware package, then fill in
the tables above (see `UniXNU-tb365fc/tools/README.md`):

1. `adb shell getprop ro.board.platform`, `ro.product.device`,
   `ro.boot.hardware` and `ro.boot.hardware.sku`.
2. Dump and unpack the stock `boot.img`/`vendor_boot.img`; record the header
   geometry and the boot cmdline. Done for ZUXOS 1.1.10.122: v4 headers,
   geometry in `Resources/Configs/tb365fc.toml`.
3. Dump `dtbo`/`dtb` partitions, decompile them with `dtc -I dtb -O dts` and
   diff CPU, GIC, timer, memory and reserved-memory nodes against
   `Resources/DTBs/mt6835.dtsi`. CPU, GIC, timer, touch, panel and PMIC are
   done; the memory node is measured (8 GiB at 0x40000000) and the
   reserved-memory carveouts still need reconciliation with `iomem`.
4. Read the stock GPT (`sgdisk --print`) for the userdata window and the
   partition that holds the boot image.
5. Capture an LK/fastboot boot log to confirm the load addresses the
   bootloader uses and whether it enforces verified boot.
6. Distinguish panel alternatives in the stock tree from the BOE panel observed on this unit. Cross-check UFS and PMIC identities against the corresponding board records.

## Boot paths

The development path uses LK and a gzip-compressed firmware FD. The local `BootRamdiskDxe` checks the FDT initrd and has a fallback for an embedded payload. Verify `tb365fc.dsc` and `Include/{APRIORI,DXE}.inc` together. The [shared integration requirements](https://unixnu.com/porting/uefi-firmware#required-integration) should be evaluated separately, not inferred from a successful menu boot.

Plan B is the camellia hot-jump: boot the stock/vendor Linux first, load
`module/uefi_jump` and `module/drm_linear` from an initramfs (`BootImage/`),
then jump to a second FD copy at `0xA0000000` with the CPU stack moved to
`0xA0200000`. Those files are camellia-specific and are kept only as a
reference; if Plan A fails, adapt and validate them before use.
`Resources/MuPatches/Camellia-Essential.patch` (GIC redistributor wake-up,
DXE ordering) belongs to this route and is not applied by the UniXNU
firmware step.

## Mu patch application

The integrated device build uses the single `Resources/MuPatches/TB365FC.patch` against edk2 `cfb93724a06ff86ff5ba971413368a7809ee42a5`. It captures the five applied changes in a replayable form. The standalone path below is an alternative, not an additional step.

`build_uefi.py` applies the five Plan A patches (`AsmMacroLib`, `Auth-Service`,
`Boot-Manager`, `Timer`, `Usb-Bus`) with `git apply --ignore-whitespace`: the
Mu blobs are checked out with CRLF while the patch files use LF, so a plain
`git apply` rejects every hunk. `Camellia-Essential.patch` is Plan B-only and
is deliberately left out of the list; `module/README.md` says the same.

## Submodules

The four required submodules are declared non-recursive in `DeviceBuild.py`,
because stuart's recursive update always clones nested modules directly from
`github.com` and ignores the proxy configured in the superproject. The build
still needs four nested modules: libfdt (FdtLib), mipisyst and brotli (MdePkg
and MdeModulePkg list their include directories in their DECs, and the build
rejects a DEC include path that is missing), and libspdm (SecurityPkg does the
same; AuthVariableLib comes from that package). Initialize them once with

```
git -C Mu_Basecore submodule update --init \
    MdePkg/Library/BaseFdtLib/libfdt \
    MdePkg/Library/MipiSysTLib/mipisyst \
    MdeModulePkg/Library/BrotliCustomDecompressLib/brotli \
    SecurityPkg/DeviceSecurity/SpdmLib/libspdm
```

The commits are the gitlinks pinned by the Mu_Basecore commit, not branches.
cmocka, googletest, subhook, oniguruma and BaseTools' own brotli copy are not
in the package set of this DSC and are intentionally not fetched.

## Framework packages

The DSC and FDF reference `UniXNUPkg` and `DarwinBootPkg`, which live in the
UniXNU framework tree, not in this checkout. The `unixnu build firmware`
driver supplies their roots through `board.toml [firmware] packages`
(`{tree}/package`, `{tree}/drivers/DarwinBoot`). A standalone
`build_uefi.py` run gets them through `TB365FC_PACKAGE_PATHS`, a
path-separator list appended to the platform's package roots:

```
TB365FC_PACKAGE_PATHS=/path/to/UniXNU/package:/path/to/UniXNU/drivers/DarwinBoot
```

The first build used UniXNU `120067ccc43ebb5e76ec62c9219a48c897052838` and
DarwinBoot `3325e352d7df68a9f9ad74832ed94a6acbbd7390`. Without the variable
the DSC cannot resolve `UniXNULib` and the build stops in the pre-build
override check.



## Before publication

- Pin the Mu-Silicium baseline, the exact submodule commits and the
  toolchain in `REPRODUCIBILITY` form.
- Remove any `REQUIRED` placeholder that was actually measured, and record
  the measurement command in `porting.toml`.
- The working board is not an example. Its `example = false` flag is not hardware qualification. Require reproducible firmware builds and reliable B-slot recovery before publication.
