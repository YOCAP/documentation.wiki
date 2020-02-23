After getting the Boost Framework setup, I get this error:

```
FAILED: ninja: 'out/target/common/obj/JAVA_LIBRARIES/vendor.qti.hardware.bluetooth_dun-V1.0-java_intermediates/exported-sdk-libs', needed by 'out/target/common/obj/APPS/BluetoothExt_intermediates/exported-sdk-libs', missing and no known rule to make it
```

That @ notation means this is related to a HAL, in this case for Bluetooth DUN (Dial-Up Networking).

Let's look through the code to see what we find:

```
$ grep -r bluetooth_dun *
device/qcom/qssi/config.fs:[vendor/bin/hw/vendor.qti.hardware.bluetooth_dun@1.0-service]
device/qcom/qssi/config.fs:[system/vendor/bin/hw/vendor.qti.hardware.bluetooth_dun@1.0-service]
frameworks/base/packages/SettingsLib/res/values/strings.xml:    <string name="bluetooth_dun_profile_summary_connected">Connected to Dun Server</string>
frameworks/base/packages/SettingsLib/res/values/strings.xml:    <string name="bluetooth_dun_profile_summary_use_for">Use for Dial-up Network access</string>
frameworks/base/packages/SettingsLib/src/com/android/settingslib/bluetooth/DunServerProfile.java:                return R.string.bluetooth_dun_profile_summary_use_for;
frameworks/base/packages/SettingsLib/src/com/android/settingslib/bluetooth/DunServerProfile.java:                return R.string.bluetooth_dun_profile_summary_connected;
vendor/qcom/opensource/core-utils/vendor_framework_compatibility_matrix.xml:        <name>vendor.qti.hardware.bluetooth_dun</name>
vendor/qcom/opensource/interfaces/Android.bp:    name: "vendor.qti.hardware.bluetooth_dun",
vendor/qcom/opensource/interfaces/Android.bp:    path: "vendor/qcom/opensource/interfaces/bluetooth_dun",
vendor/qcom/opensource/interfaces/bluetooth_dun/1.0/types.hal:package vendor.qti.hardware.bluetooth_dun@1.0;
vendor/qcom/opensource/interfaces/bluetooth_dun/1.0/IBluetoothDunServerResponse.hal:package vendor.qti.hardware.bluetooth_dun@1.0;
vendor/qcom/opensource/interfaces/bluetooth_dun/1.0/IBluetoothDunServer.hal:package vendor.qti.hardware.bluetooth_dun@1.0;
vendor/qcom/opensource/interfaces/bluetooth_dun/current.txt:686cdb8d0c7cb31a4222db61ee7967991b513928b65ddf4b268763afb5dfac71 vendor.qti.hardware.bluetooth_dun@1.0::types
vendor/qcom/opensource/interfaces/bluetooth_dun/current.txt:833436d7e9bc1956e5d92d89b546bfc3e585534aecb91d35c3a453a208ae615f vendor.qti.hardware.bluetooth_dun@1.0::IBluetoothDunServer
vendor/qcom/opensource/interfaces/bluetooth_dun/current.txt:3d5fff5c7e0e5ab89abd3ce2166e4dbf08b13bb94a836c5a25d95674dfd7f066 vendor.qti.hardware.bluetooth_dun@1.0::IBluetoothDunServerResponse
Binary file vendor/qcom/opensource/interfaces/.git/index matches
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/Android.mk:LOCAL_STATIC_JAVA_LIBRARIES := vendor.qti.hardware.bluetooth_dun-V1.0-java
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/res/values/strings.xml:    <string name="bluetooth_dun_request">"DUN request"</string>
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/res/values/strings.xml:    <string name="bluetooth_dun_acceptance_dialog_text">%1$s would like to use DUN. Give access to %2$s?</string>
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/src/org/codeaurora/bluetooth/dun/BluetoothDunService.java:import vendor.qti.hardware.bluetooth_dun.V1_0.CtrlMsg;
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/src/org/codeaurora/bluetooth/dun/BluetoothDunService.java:import vendor.qti.hardware.bluetooth_dun.V1_0.Status;
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/src/org/codeaurora/bluetooth/dun/BluetoothDunService.java:import vendor.qti.hardware.bluetooth_dun.V1_0.IBluetoothDunServer;
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/src/org/codeaurora/bluetooth/dun/BluetoothDunService.java:import vendor.qti.hardware.bluetooth_dun.V1_0.IBluetoothDunServerResponse;
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/src/org/codeaurora/bluetooth/dun/BluetoothDunPermissionActivity.java:                p.mTitle = getString(R.string.bluetooth_dun_request);
vendor/qcom/opensource/commonsys/bluetooth/BluetoothExt/src/org/codeaurora/bluetooth/dun/BluetoothDunPermissionActivity.java:            String mMessage1 = getString(R.string.bluetooth_dun_acceptance_dialog_text, mRemoteName,
```

So here we see that we have HIDL definitions for this interface, but apparently the Java stub library is not being built.

So we will need to generate the build file for that interface and put in the right spot.

First build the "hidl-gen" tool:

```
$ m hidl-gen
```

Then generate the Android.bp for that interface and place it in the right spot. By default this generates the Java stub library as well.

```
$ croot
$ hidl-gen -L androidbp -r vendor.qti.hardware.bluetooth_dun:vendor/qcom/opensource/interfaces/bluetooth_dun -v vendor.qti.hardware.bluetooth_dun@1.0
```

And that seems to do the trick.

Next:

```
FAILED: ninja: 'out/target/common/obj/JAVA_LIBRARIES/vendor.qti.hardware.wifi.hostapd-V1.0-java_intermediates/classes-header.jar', needed by 'out/target/common/obj/JAVA_LIBRARIES/wifi-service_intermediates/classes-full-debug.jar', missing and no known rule to make it
```

Looking through the code as above you see that it wants both versions 1.0 and 1.1 of this interface, so we need to generate both.

Fixed with:

```
hidl-gen -L androidbp -r vendor.qti.hardware.wifi:vendor/qcom/opensource/interfaces/wifi -v vendor.qti.hardware.wifi.hostapd@1.0
hidl-gen -L androidbp -r vendor.qti.hardware.wifi:vendor/qcom/opensource/interfaces/wifi -v vendor.qti.hardware.wifi.hostapd@1.1
```

We keep going, I'll skip the details now:

```
hidl-gen -L androidbp -r vendor.qti.hardware.wifi:vendor/qcom/opensource/interfaces/wifi -v vendor.qti.hardware.wifi.supplicant@2.0
hidl-gen -L androidbp -r vendor.qti.hardware.wifi:vendor/qcom/opensource/interfaces/wifi -v vendor.qti.hardware.wifi.supplicant@2.1
```

Ah! /device/qcom/common has a script called "vendor_hal_makefile_generator.sh" that generate all these hals for us! So I just ran that.

Now this problem:

```
FAILED: ninja: 'out/target/product/msm8998/obj_arm/SHARED_LIBRARIES/vendor.qti.hardware.fm@1.0_intermediates/export_includes', needed by 'out/target/product/msm8998/obj_arm/SHARED_LIBRARIES/libfm-hci_intermediates/import_includes', missing and no known rule to make it
```

This it seems is related to FM Radio support. The msm8998 chip supports it, but the OnePlus 5T I'm building for doesn't have it enabled (No antenna at the very least), so we don't need this support. That means will remove the relevant projects from the repo manifest, which hopefully will be enough. Just need to figure out what those might be.

