# Changelog

All notable changes to `netlink_wire` will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Constants & Zero-Allocation Error Taxonomy (`constants.blood`, `error.blood`):**
  - `@derive(Copy, Eq, Show)` `NetlinkError` covering framing truncation, invalid `nlmsg_len`/`nla_len`,
    `NLMSG_ERROR`/`NLMSG_DONE` payload validation, embedded header checks, UTF-8 / C-string validation,
    subsystem header truncation, nesting depth, frame lifecycle, and checked arithmetic overflow.
  - Complete RFC 3549 & Linux UAPI constants: `NETLINK_HEADER_LEN (16)`, `NLA_HEADER_LEN (4)`,
    `NLMSG_NOOP`/`ERROR`/`DONE`/`OVERRUN`/`MIN_TYPE`, all `NLM_F_*` flags (`REQUEST`, `MULTI`/`MULTIPART`,
    `ACK`, `ECHO`, `DUMP_INTR`, `DUMP_FILTERED`, `ROOT`, `MATCH`, `ATOMIC`, `DUMP`, `REPLACE`, `EXCL`,
    `CREATE`, `APPEND`, `NONREC`, `BULK`, `CAPPED`, `ACK_TLVS`), `NLMSGERR_ATTR_*`, `NLA_F_NESTED`,
    `NLA_F_NET_BYTEORDER`, `NLA_TYPE_MASK`, `NETLINK_*` families, `GENL_*`/`CTRL_*`, `RTM_*`, `IFLA_*`,
    `IFA_*`, `RTA_*`, `NDA_*`, `IFF_*`, `RTN_*`, `RT_SCOPE_*`, `NUD_*`, and `nlmsg_align`/`nla_align`.
- **Zero-Alloc Message Framing & Control Payloads (`message.blood`):**
  - 16-byte `NetlinkHeader` (`parse`, `write_into`, all flag predicates).
  - `@derive(Copy)` `NetlinkMessageView` and `NetlinkMessageIter` traversing multi-message `NLM_F_MULTI`
    streams respecting `NLMSG_ALIGN(header.length)` in **0 heap allocations**.
  - Zero-alloc `ErrorMessageView` (`code: Option<i32>` with `.None` for ACK `code == 0`, `raw_code`,
    overflow-safe `errno()`, `orig_header`, `ext_ack_nlas`, `NLM_F_CAPPED` + `NLM_F_ACK_TLVS` splitting,
    and extended ACK lookup helpers), `DoneMessageView` (supporting both 4+B coded and 0B zero-sized
    `NLMSG_DONE`), `OverrunMessageView`, `ExtAckAttrView`, and `ControlPayloadView`.
- **Zero-Alloc Netlink Attributes (`nla.blood`):**
  - `@derive(Copy)` `NlaView` (`kind`, `kind_raw`, `is_nested`, `is_net_byteorder`, `nested_iter`,
    `nested_iter_validated`), `NlaIter` (`new`, `new_validated`, `next`, `find`, `count`), and `find_nla`.
  - Complete zero-alloc typed value readers (`as_u8`/`i8`/`u16`/`i16`/`u32`/`i32`/`u64`/`i64`,
    `as_u16_be`/`u32_be`/`u64_be`, `as_flag`, `as_cstr`, `as_cstr_strict`, `as_str`, `as_ipv4`,
    `as_ipv6`, `as_ip`, `as_mac`).
- **Subsystem Headers (`subsystems.blood`):**
  - Zero-alloc `GenlHeader` / `GenlMessageView` (`genlmsghdr`, standard and custom aligned user headers),
    `IfInfoHeader` / `IfInfoMessageView` (`ifinfomsg`), `IfAddrHeader` / `IfAddrMessageView` (`ifaddrmsg`),
    `RouteHeader` / `RouteMessageView` (`rtmsg`), `NeighbourHeader` / `NeighbourMessageView` (`ndmsg`),
    and unified `RtnetlinkHeader`.
- **Canonical Backpatching Encoders (`writer.blood`):**
  - Growable `NlaWriter` & `NetlinkWriter` over `std.bytes.Bytes` and zero-allocation `SliceNlaWriter`
    & `SliceNetlinkWriter` over `mut [u8]` with 16-level `begin_nested`/`end_nested` backpatching,
    `begin_message`/`end_message` backpatching + 4B alignment padding, and `write_noop`/`write_overrun`/
    `write_error`/`write_done`/`write_genl`/`write_rtnetlink` helpers.
- **Verification Suite (39 tests):**
  - Real Linux `tcpdump` (`ip link show`) and `nlmon` (`NLMSG_ERROR` & `NLMSG_DONE` extended ACK)
    captures with byte-exact round-trip, 3-level nested NLAs, all subsystem headers, exhaustive error
    rejections, `@budget(max_heap_allocs: 0)` proofs for both decoding AND slice encoding, and
    `std.Tape` property & zero-trap fuzz tests.
