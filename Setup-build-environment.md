The CAF source is designed to be built with the SnapDragon optimized Clang compiler.

You have to register with the [Qualcomm Developer Network](https://developer.qualcomm.com/) to obtain it.

Look under Downloads -> Software Development for the" Snapdragon LLVM Compiler - Linux 64bit".

Once you have it, copy the toolchin into your build tree:

> cp -r ./snapdragon-llvm-8.0.6-linux64/toolchains/llvm-Snapdragon_LLVM_for_Android_8.0/prebuilt/linux-x86_64/ <buid_dir>/prebuilts/clang/host/

