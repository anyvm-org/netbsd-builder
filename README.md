

[![Build](https://github.com/anyvm-org/netbsd-builder/actions/workflows/build.yml/badge.svg)](https://github.com/anyvm-org/netbsd-builder/actions/workflows/build.yml)

Latest: v2.3.1


The image builder for `netbsd`


All the supported releases are here:



| Release | x86_64(amd64) | aarch64(arm64) | riscv64 | sparc64 | i386 | powerpc(macppc) | alpha |
|---------|---------|---------|---------|---------|---------|---------|---------|
| 11.1 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) |
| 11.1-microvm | ✅ (rsync,scp,sshfs,tar) | — | — | — | — | — | — |
| 11.0 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — |
| 11.0-microvm | ✅ (rsync,scp,sshfs,tar) | — | — | — | — | — | — |
| 10.2 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | ✅ (scp,sshfs,nfs,rsync,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | — |
| 10.1 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | ✅ (scp,sshfs,nfs,rsync,tar) | — | — | — |
| 10.0 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | ✅ (scp,sshfs,nfs,rsync,tar) | — | — | — |
| 9.5 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | — | — | — | — |
| 9.4 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | — | — | — | — |
| 9.3 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | — | — | — | — |
| 9.2 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | — | — | — | — |
| 9.1 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | — | — | — | — |
| 9.0 | ✅ (rsync,scp,sshfs,nfs,tar) | ✅ (rsync,scp,sshfs,nfs,tar) | — | — | — | — | — |

<!-- arch-label: x86_64 = x86_64(amd64) -->
<!-- arch-label: aarch64 = aarch64(arm64) -->
<!-- arch-label: powerpc = powerpc(macppc) -->

> **Note:** `powerpc` is NetBSD/macppc on QEMU `mac99` and `alpha` is QEMU
> `clipper`, both TCG only, with one CPU each. macppc also gets at most
> 256 MB (above that the kernel panics inside OpenBIOS). alpha boots with
> more CPUs, but its sshd then intermittently fails to start, so anyvm caps
> it at one. The alpha disk is on a SCSI adapter (`mptsas1068`, `sd0`)
> rather than the clipper's CMD646 IDE, because NetBSD's cmdide(4) can stop
> all disk I/O after a cache flush. OpenBIOS cannot read FFS, so the
> macppc image carries a
> small ISO9660 boot partition holding the kernel, and anyvm boots it on the
> OpenBIOS from QEMU 11.1, published here as the `openbios-ppc` release asset
> (older QEMU bundles one that cannot find the root disk). clipper has no SRM
> console, so anyvm loads the alpha kernel directly from the
> `netbsd-<release>-alpha-kernel` release asset. powerpc starts at 11.0 and
> alpha at 11.1: the 10.2 macppc kernel prints nothing once OpenBIOS loads
> it from the boot partition, and the 10.2 and 11.0 alpha kernels hang on
> clipper right after attaching `mcclock0` (QEMU 8.2 and 10.2 alike).

> **Note:** NetBSD sparc64 runs under QEMU `sun4u` (TCG only). All releases
> ship a single-IDE-disk image. The CMD646 IDE "lost interrupt" wedge that
> used to make sparc64 boots intermittently fail is fixed at its source: the
> sun4u sabre IRQ-clobber bug present in every upstream QEMU is patched
> (`files/qemu-sabre-irq-clobber.patch`) in the QEMU the images are built on
> AND in the QEMU anyvm downloads at run time (netbsd-builder publishes the
> patched `qemu-10.2.3-sparc64-noble.tar.zst`). On **Linux x86_64** hosts every
> sync method listed above is CI-green (`testsparc64` in anyvm's netbsd.yml).
> 11.0 has no rsync because pkgsrc ships only a sparc64 rsync linked against
> 10.0's `libcrypto.so.15`, which will not install on 11.0's newer OpenSSL.
> CAVEAT: macOS / Windows hosts can't run that x86_64 patched
> tarball, so there sparc64 falls back to the system QEMU and can still wedge
> under heavy concurrent I/O -- a re-run usually succeeds.
> The sparc64 images are not rebuilt from v2.3.0 on: their confs need
> pkgsrc's sparc64 `tree` and `fuse-sshfs` packages, and no mirror has
> served a sparc64 package set with them since 2026-11-16. The v2.2.9
> sparc64 images, and the patched QEMU published beside them, stay in use.

> **Note:** `11.0-microvm` is a fast-boot VARIANT of 11.0 (same install,
> same userspace): anyvm boots NetBSD's official MICROVM kernel directly on
> QEMU's `microvm` machine type (no BIOS/PCI/ACPI, virtio over MMIO), which
> cuts boot-to-ssh about 4x vs the `pc` machine (7.4s vs 29.6s under KVM).
> The kernel ships as the `netbsd-11.0-microvm-kernel` release asset. No
> `nfs` sync: the MICROVM kernel has no NFS client and the GENERIC
> `nfs.kmod` does not load into it; `sshfs` works (puffs is built in).

> **Note:** NetBSD 8.0/8.1/8.2 confs are kept on disk but deliberately
> shelved (undocumented -- no table row, no releases.json entry; verified
> against `git show HEAD:.github/data/table.md`, which has never listed a
> 8.x row). The official 8.0 pkgsrc bulk-build source has gone from
> upstream (commit b6a2576 "revert my last changes. the official 8.0 pkg
> src has gone, we can not build it"), so 8.x cannot produce a working
> image.
<!-- shelved: 8.0 -->
<!-- shelved: 8.1 -->
<!-- shelved: 8.2 -->
<!-- shelved: 10.0-i386 -->
<!-- shelved: 10.1-i386 -->

How the images are built:

Each image is built automatically in the
[anyvm-org/netbsd-builder](https://github.com/anyvm-org/netbsd-builder)
repo's GitHub Actions: it downloads the official NetBSD installer ISO,
boots it in QEMU, drives sysinst unattended over the serial console,
enables ssh, pre-installs the packages listed in the conf, and exports
the installed disk as a compressed qcow2 image.

Upstream install media: current releases from
https://ftp.netbsd.org/pub/NetBSD/ and EOL releases from
https://archive.netbsd.org/pub/NetBSD-archive/.

The `-microvm` variants additionally ship NetBSD's own release MICROVM
kernel (`binary/kernel/netbsd-MICROVM.gz`, SHA512-verified against the
release checksums, gunzipped) as a `netbsd-<release>-microvm-kernel`
asset; anyvm boots it directly on QEMU's `microvm` machine type.




How to build:

1. Use the [manual.yml](.github/workflows/manual.yml) to build manually.
   
    Run the workflow manually, you will get a view-only webconsole from the output of the workflow, just open the link in your web browser.
   
    You will also get an interactive VNC connection port from the output, you can connect to the vm by any vnc client.

2. Run the builder locally on your Ubuntu machine.

    Just clone the repo. and run:
    ```bash
    python3 build.py conf/netbsd-9.5.conf
    ```
   
