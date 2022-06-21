# Gentoo USB image

If you wish to test Gentoo out on the PS2 then an image is provided which is still in the alpha stage, so while it works there are still issues such as networking not fully working yet.

Please report any issues and bugs you find to here as it will speed up development.

## Setup

Download image at https://www.immolo.co.uk/Images/PS2/gentoo-ps2-liveusb-alpha1.tar.xz

Note this is on a slow mirror while a faster one for Gentoo PS2 package building and hosting is being built. 

### Linux Users

Use the follow commands to write the image to a USB flash drive (currently a minimum of 8GB is required):

`$ tar xvf gentoo-ps2-liveusb-alpha1.tar.xz`

`$ sudo dd if=gentoo-ps2-liveusb-alpha1.img of=/dev/sdX status=progress` 

Replace sdX with the correct name for your drive on your system i.e. /dev/sdc but make sure you write this to the correct device as dd will happily replace your main OS install with this image if you select the wrong drive.

### Windows Users

Uncompress the image using [7zip](www.7-zip.org) and write the image to the flash drive (currently a minimum of 8GB is required) using [win32diskimager](https://sourceforge.net/projects/win32diskimager/).

## Running

This guide assumes you already have your PS2 softmodded but if you haven't then check out this [guide](https://www.ps2-home.com/forum/viewtopic.php?t=1248).

On the PS2 use your ELF launch such as wlaunchELF and navigate to the mass:// option and from there select either the NTSC or PAL elf depending on which your TV supports.

Once booted just login as root to enter the system.

# Build Your Own

Make sure that you have a working R5900 crossdev compiler, or begin by [[installing an R5900 cross compiler with Gentoo]].

Review the [[cross build environment|https://wiki.gentoo.org/wiki/Cross_build_environment]] guide and build an R5900 Gentoo Linux base system with ::

 mipsr5900el-unknown-linux-gnu-emerge -uva --keep-going @system

The root filesystem in ``/usr/mipsr5900el-unknown-linux-gnu`` can now be used with [[R5900 QEMU|https://github.com/frno7/qemu]] user mode emulation, or directly to have Gentoo Linux on the PlayStation 2.