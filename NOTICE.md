# NOTICE

`netlink_wire` (`Blood-Libs/netlink-wire`) is an independent, clean-room pure Blood
implementation of the Linux Kernel Netlink binary wire protocol (RFC 3549), Netlink
Attributes (`nlattr` / NLA), Generic Netlink (`genlmsghdr`), and Route Netlink
(`ifinfomsg`, `ifaddrmsg`, `rtmsg`, `ndmsg`) headers and canonical backpatching encoders.

## Upstream Reference Studied

- **Project:** `rust-netlink/netlink-packet-core`
  - **Repository:** <https://github.com/rust-netlink/netlink-packet-core>
  - **Version / Tag studied:** `v1.0.0` (`netlink-packet-core 1.0.0` on crates.io, 55.7M+ downloads)
  - **Commit SHA studied:** `3d42ba0a6ab0e352971730091f9ea794277a5124`
  - **Original Authors / Copyright:** Corentin Henry and The `netlink-packet-core` Contributors
  - **Original License:** `MIT`

## Specifications & Linux UAPI References Implemented

- **RFC 3549** — Linux Netlink as an IP Services Protocol (`nlmsghdr`, `NLMSG_*`, `NLM_F_*`, `NLMSG_ALIGN`)
- **Linux Kernel UAPI `linux/netlink.h`** — `nlmsghdr`, `nlmsgerr`, `enum nlmsgerr_attrs` (extended ACK TLVs, `NLM_F_CAPPED`, `NLM_F_ACK_TLVS`), `nlattr`, `NLA_F_NESTED`, `NLA_F_NET_BYTEORDER`, `NLA_TYPE_MASK`, `NLA_ALIGN`
- **Linux Kernel UAPI `linux/genetlink.h`** — Generic Netlink (`genlmsghdr`, `GENL_ID_CTRL`, `CTRL_CMD_*`, `CTRL_ATTR_*`)
- **Linux Kernel UAPI `linux/rtnetlink.h`, `linux/if_addr.h`, `linux/neighbour.h`** — Route Netlink headers (`ifinfomsg`, `ifaddrmsg`, `rtmsg`, `ndmsg`)

This repository contains no code copied verbatim from any upstream Rust crate; all Blood
source files are original clean-room implementations written to conform byte-for-byte with
RFC 3549 and the Linux Netlink wire ABI, licensed under the MIT License (see `LICENSE`).
