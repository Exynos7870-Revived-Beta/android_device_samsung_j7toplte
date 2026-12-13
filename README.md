# OrangeFox for the Samsung Galaxy J7 (2018)

OrangeFox device tree for Samsung Galaxy J7 (2018) (`j7toplte`, Exynos 7870), based on Android 12.1.

## Build
```bash
source build/envsetup.sh
lunch twrp_j7toplte-eng
mka recoveryimage
```
The recovery image is `out/target/product/j7toplte/recovery.img`.
