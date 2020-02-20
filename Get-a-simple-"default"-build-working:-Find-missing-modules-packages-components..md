Before getting device specific, let's try and get the built-in msm8998-userdebug target working.

When you try the first build, the first error we get is:

> FAILED: ninja: 'out/soong/missing', needed by 'out/soong/msm8998/dex_bootjars_input/QPerformance.jar', missing and no known rule to make it

So we need to find the QPerformance.jar for our version of Android, and add it to our build:

> dex_import {
>     name: "QPerformance",
>     owner: "qti",
>     jars: ["QPerformance.jar"],

> }