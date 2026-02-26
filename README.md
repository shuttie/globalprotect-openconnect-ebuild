# globalprotect-openconnect ebuild

Gentoo ebuild for [GlobalProtect-openconnect](https://github.com/yuezk/GlobalProtect-openconnect), an unofficial GlobalProtect VPN client for Linux.

This repo hosts the pre-bundled Rust crates tarball (`globalprotect-openconnect-<version>-crates.tar.xz`) on GitHub Releases, used as `SRC_URI` by the ebuild so Portage can fetch all crate dependencies without network access during build.
