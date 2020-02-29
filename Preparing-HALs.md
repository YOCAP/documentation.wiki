First setup the vendor HALs by:

```
$ croot
$ cd /device/qcom/common
$ ./vendor_hal_makefile_generator.sh
```

Running "make" instead of "m" to build runs the vendor hal generator automatically before calling "m".

Now this problem:

```
FAILED: ninja: 'out/target/product/msm8998/obj_arm/SHARED_LIBRARIES/vendor.qti.hardware.fm@1.0_intermediates/export_includes', needed by 'out/target/product/msm8998/obj_arm/SHARED_LIBRARIES/libfm-hci_intermediates/import_includes', missing and no known rule to make it
```

This it seems is related to FM Radio support. The msm8998 chip supports it, but the OnePlus 5T I'm building for doesn't have it enabled (No antenna at the very least), so we don't need this support. That means will remove the relevant projects from the repo manifest, which hopefully will be enough. Just need to figure out what those might be.

