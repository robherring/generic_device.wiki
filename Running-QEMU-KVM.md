## Running QEMU/KVM

### Install necessary dependencies
sudo apt-get install libspice-server1 android-tools-fsutils virt-viewer

From the Android build, the system.img and ramdisk.img files are needed. From the kernel build, the Image (arm64), zImage(arm32), or bzImage(x86) is needed.

### Hardware or Software Rendering

The Android images support either h/w or s/w rendering. 

For h/w rendering, the virgl device must be used by passing '-device virtio-gpu-pci,virgl' on the QEMU command line. 

For s/w rendering, the standard VGA device must be used by passing '-device VGA' on the QEMU command line. The image defaults to h/w rendering, so 'qemu=1' must be set on the kernel command line.

### Remote Display
QEMU supports remote display via VNC or spice, but only with software rendering. 

For viewing with spice, use the remote-viewer from the virt-viewer package:

`remote-viewer spice://localhost:5900/`

The follow script can be used to run QEMU and support the options above:

```
#!/bin/sh

if [ -z "${ANDROID_PRODUCT_OUT}" ]; then
	echo "This must be run from configured Android environment"
	exit 1
fi

while getopts "rs" opt
do
	case "$opt" in
	s)	sw_render='qemu=1';;
	r)	use_remote_display=1;;
	[?])	echo "syntax: `basename $0` [-rs]\n" \
		"  -r Enable remote display (spice)\n" \
		"  -s Use software rendering"
		exit 1;;
	esac
done
shift $((OPTIND-1))

ARCH=$(echo ${TARGET_PRODUCT} | sed -e 's/linaro_\(.*\)/\1/' -e 's/_only//')

QEMU_ARCH=$ARCH

if [ -z "${sw_render}" ]; then
	QEMU_DISPLAY="-device virtio-gpu-pci,virgl"
else
	QEMU_DISPLAY="-device VGA"
fi

if [ -n "${use_remote_display}" ]; then
	QEMU_DISPLAY="${QEMU_DISPLAY} -spice port=5900,disable-ticketing"
else
	if [ -z "${sw_render}" ]; then
		QEMU_DISPLAY="${QEMU_DISPLAY} -display gtk,gl=on"
	else
		QEMU_DISPLAY="${QEMU_DISPLAY} -display gtk"
	fi
fi

case "$ARCH" in
arm)
	QEMU_OPTS="-cpu cortex-a15 -machine type=virt"
	KERNEL_CMDLINE='console=ttyAMA0,38400 nosmp'
	KERNEL=/home/rob/proj/git/linux-2.6/.build-arm/arch/arm/boot/zImage
	;;
arm64*)
	QEMU_ARCH="aarch64"
	QEMU_OPTS="-cpu cortex-a57 -machine type=virt"
	KERNEL_CMDLINE='console=ttyAMA0,38400'
	KERNEL=/home/rob/proj/git/linux-2.6/.build-arm64/arch/arm64/boot/Image
	;;
x86_64)
	KERNEL=/home/rob/proj/git/linux-2.6/.build-x86/arch/x86/boot/bzImage
	QEMU_OPTS="-enable-kvm -smp 4"
	KERNEL_CMDLINE='console=ttyS0'
	;;
x86)
	QEMU_ARCH="x86_64"
	KERNEL=/home/rob/proj/git/linux-2.6/.build-x86/arch/x86/boot/bzImage
	QEMU_OPTS="-enable-kvm -smp 2"
	KERNEL_CMDLINE='console=ttyS0'
	;;
esac

if [ ! -f system_${ARCH}.raw -o ${ANDROID_PRODUCT_OUT}/system.img -nt system_${ARCH}.raw ]; then
	simg2img ${ANDROID_PRODUCT_OUT}/system.img system_${ARCH}.raw
fi

if [ ! -f cache_${ARCH}.raw -o system_${ARCH}.raw -nt cache_${ARCH}.raw ]; then
	rm -f cache_${ARCH}.raw userdata_${ARCH}.raw
	mkfs.ext4 -L cache cache_${ARCH}.raw 256M
	mkfs.ext4 -L data userdata_${ARCH}.raw 1024M
fi

qemu-system-${QEMU_ARCH} \
	${QEMU_OPTS} \
	-append "${KERNEL_CMDLINE} vt.global_cursor_default=0 androidboot.selinux=permissive debug drm.debug=0 ${sw_render}" \
	-m 1024 \
	-serial mon:stdio \
	-tftp /home/rob/tftp \
	-kernel $KERNEL \
	-initrd ${ANDROID_PRODUCT_OUT}/ramdisk.img \
	-drive index=0,if=none,id=system,file=system_${ARCH}.raw \
	-device virtio-blk-pci,drive=system \
	-drive index=1,if=none,id=cache,file=cache_${ARCH}.raw \
	-device virtio-blk-pci,drive=cache \
	-drive index=2,if=none,id=userdata,file=userdata_${ARCH}.raw \
	-device virtio-blk-pci,drive=userdata \
	-netdev user,id=mynet,hostfwd=tcp::5400-:5555 -device virtio-net-pci,netdev=mynet \
	-device virtio-mouse-pci -device virtio-keyboard-pci \
	-d guest_errors \
	-nodefaults \
	${QEMU_DISPLAY} \
	$*

```
