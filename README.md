# `netlink_wire` — Pure Blood Zero-Alloc Linux Netlink (RFC 3549) Wire Codec

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/netlink-wire/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/netlink-wire/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/netlink-wire@v0.1.0 --name netlink_wire`
> **Docs & Benchmarks:** [blood-libs.github.io/netlink-wire/](https://blood-libs.github.io/netlink-wire/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.153 ms | 0.156 ms | **Blood 1.02× faster** |
| WASM32 `Oz` gz | 2.4 KiB | 15.7 KiB | -85% |
| Native ELF / RSS | 145.6 KiB / 1860 KiB | 306.5 KiB / 2412 KiB | -53% ELF |
| LLVM Tests | 39/39 passed (1.01s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Clean-room, zero-allocation binary codec for the Linux Kernel **Netlink (RFC 3549)** protocol,
**Netlink Attributes (`nlattr` / NLA)**, **Generic Netlink (`genlmsghdr`)**, and **Route Netlink**
(`ifinfomsg`, `ifaddrmsg`, `rtmsg`, `ndmsg`) in pure **Blood `v0.0.26`**, inspired by
`rust-netlink/netlink-packet-core` (`v1.0.0`).

## Features

- **Netlink Header & Multi-Message Framing (`message.blood`):**
  - 16-byte `NetlinkHeader` (`nlmsghdr`: `length`, `message_type`, `flags`, `sequence_number`, `port_number`) with all `NLM_F_*` predicates.
  - Zero-allocation `@derive(Copy)` `NetlinkMessageView` and `NetlinkMessageIter` traversing multi-message `NLM_F_MULTI` streams up to `NLMSG_DONE` while respecting `NLMSG_ALIGN(header.length)`.
  - Zero-allocation control payload decoders:
    - `ErrorMessageView`: distinguishes ACKs (`raw_code == 0` -> `code: .None`, `is_ack() == true`) from `-errno` failures (`code: .Some(raw_code)`), handles `NLM_F_CAPPED` and `NLM_F_ACK_TLVS` embedded-request alignment/splitting, and decodes `ExtAckAttrView` (`NLMSGERR_ATTR_MSG`, `OFFS`, `COOKIE`, `POLICY`, `MISS_TYPE`, `MISS_NEST`).
    - `DoneMessageView`: supports both coded (`code: i32` + optional extended ACK NLAs) and zero-sized kernel `NLMSG_DONE` payloads.
    - `OverrunMessageView`: raw overrun payload slice.
- **Zero-Alloc Netlink Attributes (`nla.blood`):**
  - `@derive(Copy)` `NlaView` (`raw_len`, `nla_type_raw`, `kind() = & 0x3FFF`, `is_nested()`, `is_net_byteorder()`, `value`) and `NlaIter` with strict `raw_len >= 4`, `pos + raw_len <= buf.len()`, `NLA_ALIGN` advancement, `NlaIter.new_validated`, `find_nla`, and recursive `nla.nested_iter()`.
  - Full typed zero-alloc readers: `as_u8`, `as_i8`, `as_u16`, `as_u16_be`, `as_i16`, `as_u32`, `as_u32_be`, `as_i32`, `as_u64`, `as_u64_be`, `as_i64`, `as_flag`, `as_cstr` (UTF-8 validated, NUL-terminated), `as_cstr_strict`, `as_str`, `as_ipv4`, `as_ipv6`, `as_ip`, `as_mac`.
- **Generic Netlink & Route Netlink Headers (`subsystems.blood`):**
  - `GenlHeader` (`genlmsghdr`, 4B) + `GenlMessageView` (standard and custom aligned user headers).
  - `IfInfoHeader` (`ifinfomsg`, 16B), `IfAddrHeader` (`ifaddrmsg`, 8B), `RouteHeader` (`rtmsg`, 12B), `NeighbourHeader` (`ndmsg`, 12B), each exposing direct zero-copy `nlas: [u8]` and `.nla_iter()`.
- **Canonical Backpatching Encoders (`writer.blood`):**
  - Growable `NlaWriter` & `NetlinkWriter` over `std.bytes.Bytes`, plus zero-allocation `SliceNlaWriter` & `SliceNetlinkWriter` directly into caller-supplied `mut [u8]`.
  - Automatic 4-byte zero padding, `begin_nested` / `end_nested` backpatching `u16` length with `NLA_F_NESTED` (up to 16 levels deep), `begin_message` / `end_message` backpatching `nlmsg_len`, and `write_noop`, `write_overrun`, `write_error`, `write_done`, `write_genl`, `write_rtnetlink`.
- **Pure, Freestanding & Proven Zero-Alloc:**
  - `caps: []`, `0 unsafe`, `0 extern service`, zero external dependencies (`std` only), 100% compatible with native LLVM, BIR VM, and freestanding `wasm32-unknown-unknown` (`0` host imports).
  - `@budget(max_heap_allocs: 0)` proven across `NetlinkMessageIter`, 3-level nested `NlaIter`, control messages, subsystem headers, error paths, AND `SliceNetlinkWriter` encoding + decoding.

## Installation

Add `netlink_wire` to your `package.blood`:

```blood
Package {
    name: "my_netlink_client"
    src: "."
    deps: [
        Dep { name: "netlink_wire", git: "https://github.com/Blood-Libs/netlink-wire", tag: "v0.1.0", caps: [] }
    ]
    caps: []
}
```

## Quick Start

### Zero-Alloc Multi-Message & Nested NLA Parsing

```blood
let it: netlink_wire.NetlinkMessageIter = netlink_wire.NetlinkMessageIter.new(stream_bytes)
loop {
    let .Some(msg) = it.next()? else { break }
    match msg.as_payload()? {
        .Error(err) => {
            if !err.is_ack() {
                let _ = (err.errno(), err.ext_ack_msg()?)
            }
        },
        .Done(done) => {
            let _ = (done.code, done.ext_ack_msg()?)
            break
        },
        .Inner(payload) => {
            if msg.header.message_type == netlink_wire.RTM_NEWLINK {
                let link: netlink_wire.IfInfoMessageView = netlink_wire.IfInfoMessageView.parse(payload)?
                let nit: netlink_wire.NlaIter = link.nla_iter()
                loop {
                    let .Some(nla) = nit.next()? else { break }
                    if nla.is_nested() {
                        let sub: netlink_wire.NlaIter = nla.nested_iter()
                        let _ = sub.count()?
                    }
                }
            }
        },
        .Noop => (),
        .Overrun(ov) => { let _ = ov.data.len() },
    }
}
```

### Canonical Encoding (`NetlinkWriter` & `NlaWriter`)

```blood
let w: netlink_wire.NetlinkWriter = netlink_wire.NetlinkWriter.new()
w.begin_rtnetlink(
    netlink_wire.RTM_NEWLINK,
    netlink_wire.NLM_F_MULTI,
    1u32,
    4242u32,
    .IfInfo(netlink_wire.IfInfoHeader.new(netlink_wire.AF_UNSPEC, 1u16, 2i32, netlink_wire.IFF_UP, 0u32)),
)?
w.write_nla_str(netlink_wire.IFLA_IFNAME, "eth0")?
w.write_nla_u32(netlink_wire.IFLA_MTU, 1500u32)
w.begin_nested(netlink_wire.IFLA_LINKINFO)?
    w.write_nla_str(1u16, "vxlan")?
    w.write_nla_u32_be(2u16, 4789u32)
w.end_nested()?
w.end_message()?
w.write_done(0u16, 1u32, 4242u32, .Some(0i32), [])?
let wire: Vec<u8> = w.finish()?
```

## Module Overview

| File | Responsibility |
|---|---|
| `constants.blood` | RFC 3549 & Linux UAPI constants (`NLMSG_*`, `NLM_F_*`, `NLMSGERR_ATTR_*`, `NLA_F_*`, `NETLINK_*`, `GENL_*`, `RTM_*`, `IFLA_*`, `IFA_*`, `RTA_*`, `NDA_*`) |
| `error.blood` | `@derive(Copy, Eq, Show)` `NetlinkError` taxonomy + checked arithmetic, `nlmsg_align`/`nla_align`, and `slice_eq` |
| `nla.blood` | Zero-alloc `NlaView`, `NlaIter`, `find_nla`, recursive `nested_iter`, `Ipv4Addr`/`Ipv6Addr`/`IpAddr`/`MacAddr`, and typed readers |
| `message.blood` | `NetlinkHeader`, `NetlinkMessageView`, `NetlinkMessageIter`, `ErrorMessageView`, `DoneMessageView`, `OverrunMessageView`, `ExtAckAttrView`, `ControlPayloadView` |
| `subsystems.blood` | `GenlHeader`/`GenlMessageView`, `IfInfoHeader`/`IfInfoMessageView`, `IfAddrHeader`/`IfAddrMessageView`, `RouteHeader`/`RouteMessageView`, `NeighbourHeader`/`NeighbourMessageView`, `RtnetlinkHeader` |
| `writer.blood` | Growable `NlaWriter`/`NetlinkWriter` (`std.bytes.Bytes`) and zero-alloc `SliceNlaWriter`/`SliceNetlinkWriter` (`mut [u8]`) |
| `message_tests.blood` | 13 tests: real `tcpdump`/`nlmon` captures, multipart streams, ACK/errno/ext-ack, zero-sized `NLMSG_DONE`, error rejections, alignment overflow |
| `nla_subsystems_tests.blood` | 18 tests: 0..3B padding, `NLA_F_NET_BYTEORDER`, 3-level nested NLAs, C-string/UTF-8, IP/MAC, all 5 subsystem headers, slice writers, max-length 65535B, writer invariants |
| `property_tests.blood` | 8 tests: 3× `@budget(max_heap_allocs: 0)` proofs, `std.Tape` round-trip suites, and zero-trap fuzzing |

## Feature Parity vs Upstream (`rust-netlink/netlink-packet-core 1.0.0`)

| Feature | Status | Notes |
|---|---|---|
| 16B `NetlinkHeader` (`nlmsghdr`) + all `NLM_F_*` flags | Full | Exact wire parity verified against real `tcpdump` / `nlmon` captures |
| Multi-message `NLM_F_MULTI` stream iteration (`NLMSG_ALIGN`) | Beyond upstream | Dedicated zero-alloc `NetlinkMessageIter` (upstream parses one `NetlinkBuffer` at a time) |
| `NLMSG_ERROR` (ACK `code=0`, `-errno`, `NLM_F_CAPPED`, `NLM_F_ACK_TLVS`, `ExtAckAttrView`) | Full | Zero-alloc `ErrorMessageView` (`netlink-packet-core`'s `ErrorMessage` clones `Vec<u8>` & `Vec<ExtendedAckAttribute>`) |
| `NLMSG_DONE` (4+B coded, extended ACK TLVs, and zero-sized 0B) | Full | Exact parity with `DoneBuffer` / `DoneMessage`, zero-alloc |
| `NLMSG_NOOP` / `NLMSG_OVERRUN` | Full | Zero-alloc `OverrunMessageView` |
| NLA (`nlattr`) parsing, `NLA_F_NESTED`, `NLA_F_NET_BYTEORDER`, recursive iteration | Full | Both lazy (`NlaIter.new`) and upfront-validated (`NlaIter.new_validated`), 0 heap allocations |
| Typed NLA readers (`u8`..`u64`, `i8`..`i64`, BE, C-str, UTF-8, IPv4/IPv6/MAC) | Full | Includes zero-alloc UTF-8 validated `as_cstr` in addition to owned `as_str` |
| Generic Netlink (`genlmsghdr`) & Route Netlink (`ifinfomsg`, `ifaddrmsg`, `rtmsg`, `ndmsg`) | Beyond upstream | Built directly into `subsystems.blood` (split into separate crates in `rust-netlink`) |
| Backpatching Writers (`std.bytes.Bytes` + zero-alloc `mut [u8]`) | Full | Both growable and zero-alloc fixed-slice writers with 16-level nesting stack |

## Limitations

- Host byte order assumes little-endian targets (`x86_64`, `aarch64`, `wasm32`), matching Linux modern targets and `netlink-packet-core`'s little-endian wire vectors; network-byte-order attributes (`NLA_F_NET_BYTEORDER`) use explicit big-endian readers/writers.
- Socket I/O (`AF_NETLINK` syscalls) is intentionally out of scope to keep the core codec `caps: []` and freestanding `wasm32-unknown-unknown` compatible.

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `netlink-packet-core` 1.0.0 using identical fixtures, identical FNV-1a 64-bit output checksums (`9210026763045938511`), ABBA interleaving, and `5×` liveness gates. Full harness and all 164 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 160-netlink-wire Benchmark Workload (Linux Kernel Netlink RFC 3549 + NLA + Genl + Rtnetlink)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.153 ms/call | 0.156 ms/call | **Blood 1.02× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1860 KiB | 2412 KiB | -23% |
| **Native ELF binary** (stripped release) | 145.6 KiB | 306.5 KiB | -53% |
| **Release build time** (cold) | 1.6s | 2.4s | 1.5× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.160 ms/call | 0.204 ms/call | **Blood 1.28× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 6.4 KiB / **2.9 KiB** | 39.8 KiB / 16.0 KiB | -82% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 4.8 KiB / **2.4 KiB** | 35.8 KiB / 15.7 KiB | -85% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=39 executed=39 passed=39 failed=0 skipped=0 refused=0` (1.01s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 1.02× faster natively** (`0.153 ms` vs `0.156 ms`) and **Blood is 1.28× faster in WASM32** (-85% `Oz` gz), with `0 unsafe`, `caps: []`, -53% native ELF, and -23% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

Licensed under the MIT License (`LICENSE`). See `NOTICE.md` for upstream attribution to `rust-netlink/netlink-packet-core`.
