# PitchBlack Recovery Project (PBRP) for the Samsung Galaxy J7 (2018)

PitchBlack Recovery Project (PBRP) device tree for Samsung Galaxy J7 (2018) (`j7toplte`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch pb_j7toplte-eng
mka pbrp
```
The recovery image is `out/target/product/j7toplte/recovery.img`.
