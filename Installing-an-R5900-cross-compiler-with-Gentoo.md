*The [R5900](https://en.wikipedia.org/wiki/PlayStation_2_technical_specifications#Central_processing_unit) is the main processor of the [PlayStation 2](https://en.wikipedia.org/wiki/PlayStation_2) and this R5900 cross compiler guide is specific to [Gentoo Linux](https://gentoo.org/).*

A Gentoo Linux R5900 cross compiler can used to compile a 
[Linux kernel](https://github.com/frno7/linux/wiki/Building-a-PlayStation-2-Linux-kernel), [IOP modules](https://github.com/frno7/iopmod/wiki/Installing-PlayStation-2-IOP-modules), programs and libraries, in addition to building [[Gentoo for the PlayStation 2]] for a complete operating system.

Install the Gentoo Linux package [`sys-devel/crossdev`](https://packages.gentoo.org/packages/sys-devel/crossdev) and review the [crossdev](https://wiki.gentoo.org/wiki/Crossdev) guide on how to configure for example a profile and an overlay. Once these steps have been taken, do

```
crossdev -s4 -t mipsr5900el-unknown-linux-gnu
```

to obtain a `mipsr5900el-unknown-linux-gnu` cross compiler.

Alternatively, by applying the [`r5900-ll-sc.patch`](https://github.com/frno7/gentoo-mipsr5900el/blob/main/patches/musl/r5900-ll-sc.patch) a [Musl](https://en.wikipedia.org/wiki/Musl) C standard library supporting the R5900 can be obtained with the target `mipsr5900el-unknown-linux-musl`. Place the patch in ``/etc/portage/patches/cross-mipsr5900el-unknown-linux-musl/musl/r5900-ll-sc.patch`` and then do

```
crossdev -s4 -t mipsr5900el-unknown-linux-musl
```

to obtain a `mipsr5900el-unknown-linux-musl` cross compiler. Programs compiled with Musl are typically much smaller than with GNU libc, and often also work better with [static linking](https://en.wikipedia.org/wiki/Static_library).

For reference, see the Docker [[crossdev installation script|https://github.com/frno7/gentoo-mipsr5900el/blob/main/scripts/install-crossdev]].