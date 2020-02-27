The CAF source is designed to be built with the SnapDragon optimized Clang compiler.

You have to register with the [Qualcomm Developer Network](https://developer.qualcomm.com/) to obtain it.

Look under Downloads -> Software Development for the" Snapdragon LLVM Compiler - Linux 64bit".

Once you have it, copy the toolchain into your build tree:

> cp -r ./snapdragon-llvm-8.0.6-linux64/toolchains/llvm-Snapdragon_LLVM_for_Android_8.0/prebuilt/linux-x86_64/ <buid_dir>/prebuilts/clang/host/

Set the SDCLANG_PATH and SDCLANG_PATH_2 environment variables to point to the bin dir of the toolchain:

> $ export SDCLANG_PATH=<build_dir>/prebuilts/clang/host/linux-x86_64/bin

> $ export SDCLANG_PATH_2=<build_dir>/prebuilts/clang/host/linux-x86_64/bin

Import other utilities int your environment with:

> <build_dir>$ . ./build/envsetup.sh

Choose your target device. For now i'm using the built-in msm8998-userdebug

> $ lunch msm8998-userdebug

For convenience put all this in your .profile or similar so it all gets setup on login.