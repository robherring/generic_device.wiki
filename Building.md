This device repo is a prototype to make a configurable device using kconfig language. The goal is to support multiple platforms with a single build while also being able to customize the build for a specific platform. Most of the platforms are using open source DRM/Mesa graphics stack.

Currently supported platforms:
- Qualcomm Dragonboard 410c (arm64, freedreno)
- Nexus 7 2013 aka flo (arm, freedreno) 
- Raspberry Pi 3 (arm, vc4)
- HiSilicon HiKey (arm64, mali binary)
- QEMU (x86, arm, and arm64; virtio-gpu)

## Install dependent packages
This is for ubuntu and assuming your machine is already setup for building the kernel and QEMU.

`sudo apt-get install libgbm-dev libsdl2-dev libgtk-3-dev libgles2-mesa-dev libpixman-1-dev libtool autoconf libepoxy-dev xutils-dev python-mako zlib1g-dev libglib2.0-dev libfdt-dev`

## QEMU setup
### Build virglrenderer

- `git clone git://anongit.freedesktop.org/virglrenderer`
- `cd virglrenderer`
- `./autogen.sh`
- `make`
- `sudo make install`

### Build QEMU
- fetch current mainline
- Optional performance improvement: Apply the patch “target-arm: A64: fix use 12 bit page tables for AArch64 [!UPSTREAM]”
- HACK: Mouse input with GTK 3.16 and OpenGL appears to be broken. Work-around is edit configure script and force ‘gtk_gl=”no”’.
- `./configure --target-list=aarch64-softmmu,x86_64-softmmu --enable-gtk --with-gtkabi=3.0 --enable-kvm`
- `make`

## Build kernel
### QEMU x86
QEMU works with 4.7+ mainline kernels. For 4.7, the Android config fragments from 4.8+ are needed (or just use 4.8).

- `make defconfig kvmconfig android-base.config android-recommended.config`
- Enable additional config options:
```
CONFIG_DEFAULT_SECURITY_SELINUX=y
CONFIG_DRM_VIRTIO_GPU=y
CONFIG_SECCOMP=y
CONFIG_SW_SYNC=y
CONFIG_SYNC_FILE=y
# CONFIG_ANDROID_LOW_MEMORY_KILLER is not set
```
- `make bzImage`

### Dragonboard 410c:
- Get http://git.linaro.org/landing-teams/working/qualcomm/kernel.git integration-linux-qcomlt
- `make ARCH=arm64 defconfig android-base.config android-recommended.config`
- Enable additional config options (TEMP: patches sent upstream):
```
CONFIG_DEFAULT_SECURITY_SELINUX=y
CONFIG_DRM_VIRTIO_GPU=y
CONFIG_SECCOMP=y
CONFIG_SW_SYNC=y
CONFIG_SYNC_FILE=y
CONFIG_VIRTUALIZATION=y
CONFIG_HYPERVISOR_GUEST=y
CONFIG_PARAVIRT=y
CONFIG_KVM_GUEST=y
CONFIG_VIRTIO=y
CONFIG_VIRTIO_PCI=y
CONFIG_VIRTIO_BLK=y
CONFIG_VIRTIO_CONSOLE=y
CONFIG_VIRTIO_NET=y
CONFIG_SCSI_LOWLEVEL=y
CONFIG_SCSI_VIRTIO=y
CONFIG_VIRTIO_INPUT=y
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

- `make ARCH=arm64 Image.gz dtbs`
- `cat $KBUILD_OUTPUT/arch/arm64/boot/Image.gz $KBUILD_OUTPUT/arch/arm64/boot/dts/qcom/apq8016-sbc.dtb > Image.gz-dtb`
- `mkbootimg --kernel Image.gz-dtb --ramdisk $PATH_TO_ANDROID/out/target/product/linaro_arm64/ramdisk.img --output boot-db410c.img --pagesize 2048 --base 0x80000000 --cmdline 'rw console=ttyMSM0,115200n8'`

### Raspberry Pi
TODO
Using "vendor" kernel

## Build Android
The build is AOSP master plus mainline mesa and libdrm, gbm_gralloc, and modified drm_hwcomposer. 

- `repo init -u https://android.googlesource.com/platform/manifest -b master`
- `cd .repo`
- `git clone https://github.com/robherring/android_manifest.git -b master local_manifests`
- `cd ..`
- `repo sync -j10`
- Add libsync changes (until merged to master)
 - `cd system/core`
 - `git pull https://android.googlesource.com/platform/system/core refs/changes/98/256898/2`
 - Commit changes
 - `cd ../..`
- Configure the device using kconfig:
 - `cd device/linaro/generic`
 - `make menuconfig` or `make defconfig`
 - `make all`
 - `cd ../../..`
- `source build/envsetup.sh`
- `lunch` Select linaro_arm64-userdebug or linaro_x86_64-userdebug
- [Freedreno only] Copy Adreno firmware files a300_pfp.fw and a300_pm4.fw to device/linaro/generic
- `make -j8`

