This guide provides instructions on building [QEMU](#qemu-build), [kernels](#kernel-builds) for various targets, and [Android](#android-build).

## QEMU Build
### Install dependent packages
This is for ubuntu and assuming your machine is already setup for building the kernel and QEMU.

- `sudo apt-get build-dep qemu`
- `sudo apt-get install libgbm-dev libsdl2-dev libgtk-3-dev libgles2-mesa-dev libepoxy-dev python-mako libglib2.0-dev`

### Build virglrenderer

- `git clone git://anongit.freedesktop.org/virglrenderer`
- `cd virglrenderer`
- `./autogen.sh`
- `make`
- `sudo make install`

### Build QEMU
- fetch current mainline
- Optional performance improvement for system emulation of AArch64: Apply the patch “target-arm: A64: fix use 12 bit page tables for AArch64” <https://patches.linaro.org/patch/34539/>
- HACK: Mouse input with GTK 3.16 and OpenGL appears to be broken. Work-around is edit configure script and force ‘gtk_gl=”no”’.
- `./configure --target-list=aarch64-softmmu,x86_64-softmmu --enable-gtk --with-gtkabi=3.0 --enable-kvm`
- `make`

## Kernel Builds
### QEMU (x86/arm64)
The Android build on QEMU/KVM works with 4.7+ mainline kernels. For 4.7, the Android config fragments from 4.8+ are needed (or just use 4.8+).

- **arm64 only**: `export ARCH=arm64; export CROSS_COMPILE=aarch64-linux-gnu-`
- `make defconfig kvmconfig android-base.config android-recommended.config`
- Enable additional config options:
```
# CONFIG_ANDROID_LOW_MEMORY_KILLER is not set

# For s/w rendering support
CONFIG_DRM_BOCHS=y
CONFIG_FRAMEBUFFER_CONSOLE=y
CONFIG_SW_SYNC=y
CONFIG_SYNC_FILE=y
CONFIG_VT=y
```
- **4.7/4.8 only**: enable additional config options:
```
CONFIG_DEFAULT_SECURITY_SELINUX=y
CONFIG_DRM_VIRTIO_GPU=y
CONFIG_SECCOMP=y
```
- `make all`

### Dragonboard 410c:
- Get http://git.linaro.org/landing-teams/working/qualcomm/kernel.git integration-linux-qcomlt
- `make ARCH=arm64 defconfig android-base.config android-recommended.config`
- Enable additional config options:
```
CONFIG_DEFAULT_SECURITY_SELINUX=y
CONFIG_SECCOMP=y
CONFIG_SW_SYNC=y
CONFIG_SYNC_FILE=y
# CONFIG_ANDROID_LOW_MEMORY_KILLER is not set
```
- Fix-up the dts file:
```
diff --git a/arch/arm64/boot/dts/qcom/apq8016-sbc.dts b/arch/arm64/boot/dts/qcom/apq8016-sbc.dts
index 825f489..74862e5 100644
--- a/arch/arm64/boot/dts/qcom/apq8016-sbc.dts
+++ b/arch/arm64/boot/dts/qcom/apq8016-sbc.dts
@@ -18,4 +18,6 @@
 / {
        model = "Qualcomm Technologies, Inc. APQ 8016 SBC";
        compatible = "qcom,apq8016-sbc", "qcom,apq8016", "qcom,sbc";
+       qcom,msm-id = <247 0>;
+       qcom,board-id = <0x10018 0>;
 };
```

- `make ARCH=arm64 all`
- `cat $KBUILD_OUTPUT/arch/arm64/boot/Image.gz $KBUILD_OUTPUT/arch/arm64/boot/dts/qcom/apq8016-sbc.dtb > Image.gz-dtb`
- `mkbootimg --kernel Image.gz-dtb --ramdisk $PATH_TO_ANDROID/out/target/product/linaro_arm64/ramdisk.img --output boot-db410c.img --pagesize 2048 --base 0x80000000 --cmdline 'rw console=ttyMSM0,115200n8'`

### Raspberry Pi
TODO
Using "vendor" kernel

## Android Build
If you are not familiar with building AOSP, start with <https://source.android.com/source/initializing.html>.

The build is AOSP master plus mainline mesa and libdrm, gbm_gralloc, and modified drm_hwcomposer. 

- `repo init -u https://android.googlesource.com/platform/manifest -b master`
- `cd .repo`
- `git clone https://github.com/robherring/android_manifest.git -b master local_manifests`
- `cd ..`
- `repo sync -j10`
- Add libsync changes (until merged to master):
 - `cd system/core`
 - `git fetch git://git.collabora.com/git/user/padovan/android-system-core.git && git cherry-pick FETCH_HEAD~7..FETCH_HEAD`
 - `cd ../..`
- Add fix for s/w rendering:
 - `cd frameworks/native`
 - `git fetch https://android.googlesource.com/platform/frameworks/native refs/changes/01/147401/4 && git cherry-pick FETCH_HEAD`
 - `cd ../..`
- Configure the device using kconfig:
 - `cd device/linaro/generic`
 - `make menuconfig` or `make defconfig`
Note: For QEMU, use defconfig.
 - `make all`
 - `cd ../../..`
- `source build/envsetup.sh`
- `lunch` Select one of linaro_*-userdebug targets
- [Freedreno only] Copy Adreno firmware files a300_pfp.fw and a300_pm4.fw to device/linaro/generic
- `make -j8`
- Take a long break.
