# TB365FC firmware DTB

The qualified local firmware build consumes `Resources/DTBs/tb365fc.dtb` (MT6835, SHA-256 `f74df2f988a0945c08e5e7bc04bdd75ae0f268db459a588ffa8c7d41e69e9b7b`). Supply the matching board input locally and check its digest before building. The binary is ignored. Its original extraction steps still need independent confirmation.

The small `tb365fc.dts` and `mt6835.dtsi` describe an earlier skeleton. They do **not** reproduce the measured input. Do not overwrite it with their output or substitute the iPadOS ADT. See [firmware scope](../../README.md).
