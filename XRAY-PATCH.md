# smoltcp patches for ferrum

Upstream: https://github.com/smoltcp-rs/smoltcp, 0BSD license retained.
Branch `ferrum/smoltcp-main` is upstream `main` (7de3776, after 0.14.0)
plus one commit per change below, each with its tests and the reasons in
its message: `git log origin/main..`. `ferrum/smoltcp-0.14.0` keeps the
earlier single-commit patch on cbfe05f, the commit crates.io smoltcp
0.14.0 was published from.

ferrum applies the branch workspace-wide through its root
`[patch.crates-io]`; its users are the userspace stack `xray-netstack`
(WireGuard inbound/outbound, TUN, MASQUE) and `xray-wireguard`.

Tests: `./ci.sh test stable`, `./ci.sh check stable`, `./ci.sh clippy`,
`./ci.sh netsim`. The netsim snapshots are updated in the commits that
change them; netsim runs without congestion control unless built with
`--features _netsim,socket-tcp-cubic`, which is how ferrum runs. Throughput
and memory measurements against Go peers are in ferrum (`lossy_goodput`,
`slownet.py`, `udp_flow_rss`); the commit messages quote them.

## What ferrum sets

- Features `assembler-max-segment-count-256` and `iface-max-addr-count-64`.
- `tcp::Socket::set_min_rto(200 ms)` on every socket, like Linux and gVisor
  (upstream API since 0.14.0; the default stays at RFC 6298's 1 s).

## Changes

| Commit | Area | Needs `alloc` |
|---|---|---|
| config: allow up to 64 interface addresses and 256 assembler ranges | `gen_config.py`, `Cargo.toml` | |
| tcp: process every acceptable ACK in LAST-ACK | window updates after our FIN | |
| tcp/cubic: grow by every acknowledged byte, stop slow start at ssthresh | stretch ACKs | |
| assembler: keep the ranges on the heap while there are any | socket slot size | yes, inline without |
| tcp: NewReno partial ACKs (RFC 6582) | second loss in a window | |
| tcp: SACK-based loss recovery (RFC 6675, simplified) | burst losses | |
| tcp: an emptied receive buffer restarts at its front | resident memory | |
| tcp: never accept more than the receive buffer holds | upstream bug: assertion after the SYN-ACK | |
| tcp: let a socket grow its buffers | `scale_window_for`, `grow_rx_buffer`, `grow_tx_buffer` | |
| tcp: expose the smoothed RTT | `smoothed_rtt` | |
| udp: let the buffers grow up to a limit | `set_buffer_limits` | yes |
| tcp: restart the RTO only on a recovery's first partial ACK (RFC 6582 Impatient) | many losses without SACK | |
| tcp: no segment shorter than the MSS because of the congestion window | packet-limited queues | |
