# smoltcp 0.14.0 local patch

Upstream: https://github.com/smoltcp-rs/smoltcp, crates.io smoltcp 0.14.0,
0BSD license retained. Branch `ferrum/smoltcp-0.14.0` starts at upstream
commit cbfe05f, the one crates.io smoltcp 0.14.0 was published from. ferrum
applies it workspace-wide through its root `[patch.crates-io]`; its users
are the userspace stack `xray-netstack` (WireGuard inbound/outbound, TUN,
MASQUE) and `xray-wireguard`. Diff against upstream:
`git diff cbfe05f -- . ':!XRAY-PATCH.md'`. Tests: `cargo test --lib`.

Hunks 1-3 and 6 only change when TCP segments are sent, hunk 4 which ACKs are
processed; segment formats and options are unchanged. Hunk 5 adds four
methods and caps the receive window; hunk 10 lets UDP buffers grow; hunk 11 exposes the smoothed RTT. They are upstreamable as they are. Tests (virtual-clock
transfers between two `tcp_socket`s, each failing on the stock crate) are in
`crates/proxy/netstack/src/stack.rs`; `lossy_goodput` (ignored) prints the
goodput under random loss.

## 1. Minimum RTO 200 ms

`socket/tcp.rs` (`RTTE_MIN_RTO`): RFC 6298 (2.4) says the RTO SHOULD be at
least 1 s; Linux and gVisor (Go's WireGuard/TUN stack) use 200 ms. A tail
loss, which no duplicate ACK reports, stalled a flow for a full second.
Test: `a_tail_loss_is_resent_after_the_200_ms_minimum_rto`.

## 2. NewReno partial ACKs (RFC 6582)

`socket/tcp.rs` (`recovery_point`): smoltcp resent one segment after three
duplicate ACKs and nothing more until the RTO, so a second loss in the same
window cost a timeout. The highest sequence sent when fast retransmit starts
is kept; an ACK below it that acknowledges new data (a partial ACK) resends
the next unacknowledged segment at once. An RTO clears it (everything is resent
anyway). Test: `a_partial_ack_resends_the_next_hole_without_a_timeout`.

## 3. Cubic counts acknowledged bytes

`socket/tcp/congestion/cubic.rs` (`on_ack`): the window grew by at most one
MSS per ACK, in slow start and in W_est/W_cubic. RFC 9438, Linux and gVisor
count the acknowledged segments. gVisor acknowledges a burst from ferrum with
one stretch ACK (about five segments each in a bulk download), so slow start
was nearly linear. Slow start stops at ssthresh (Linux `tcp_slow_start`,
gVisor `updateSlowStart`), so a stretch ACK after an RTO cannot overshoot it.
Tests: `slow_start_grows_by_the_bytes_a_stretch_ack_covers`, and
`crates/proxy/netstack/tests/smoltcp_cubic.rs`
(`a_stretch_ack_after_an_rto_grows_the_window_only_up_to_ssthresh`, through
smoltcp's public API); in `cubic.rs` (not run by ferrum's CI):
`a_stretch_ack_after_an_rto_stops_slow_start_at_ssthresh`; `slow_start_works`
and `progress_to_ca_via_rto` there are adjusted to both changes. Run them with
`cargo test --lib --features socket-tcp-cubic cubic`.

## 4. Window updates in LAST-ACK

`socket/tcp.rs` (`process`, `State::LastAck`): an ACK that acknowledged
nothing new got a challenge ACK and was otherwise dropped, its window too. A
socket closed after its peer's FIN (a TUN app that half-closed, then stalled)
so ignored the window update and resent its queued data only at the next
zero-window probe, which backs off to a minute: a cut relay's tail reached the
app seconds late, or the 30 s linger reset it. RFC 9293 (3.10.7.4) sends
challenge ACKs only for unacceptable ACK numbers; the ACK is now processed
like in FIN-WAIT-1 and CLOSING.
Tests: `a_closed_socket_sends_its_tail_when_the_peer_window_opens` in
`stack.rs`; in `tcp.rs`: `test_last_ack_window_update_sends_queued_data`
(replacing `test_last_ack_duplicate_ack_challenge_ack`) and
`test_last_ack_ack_not_of_fin`, adjusted.

## 5. Small buffers until a connection is established

`socket/tcp.rs` (`scale_window_for`, `grow_rx_buffer`, `grow_tx_buffer`) and
`storage/ring_buffer.rs` (`grow`): a server socket answers a SYN with 16 KiB
of buffers and gets its full ones once established, so a SYN flood does not
reserve the full buffers for every handshake. The SYN-ACK offers the full
receive buffer's window scale. `grow` keeps the unallocated bytes past the
data, where out-of-order segments wait. `process` caps the receive window at
the buffer's free space: the SYN-ACK's window is unscaled, so shifting it by
the full buffer's scale let one handshake ACK batch overrun the 16 KiB buffer
and abort the process. A send buffer also starts small (32 KiB) and grows
when a write finds it full: its data (unacknowledged, then unsent) moves in
order. Tests: `test_grow_keeps_wrapped_contents_and_unallocated`
and `test_syn_received_ack_with_data_past_the_buffer` here, and
`server_connections_take_the_tunnel_buffer_sizes` and
`dialed_connections_take_the_client_buffer_sizes` in the stack.

## 6. SACK loss recovery (RFC 6675, simplified)

`socket/tcp.rs` (`sacked`, `rtx_next`, `sack_hole`) and
`storage/assembler.rs` (`shift`): smoltcp offered SACK and sent SACK blocks
but ignored the peer's, so after a burst loss (slow start overshooting a full
bottleneck queue or QUIC datagram buffer) NewReno resent one hole per round
trip, for seconds. The peer's blocks are kept in a second `Assembler`,
relative to SND.UNA, for data sent since the last RTO. In recovery every hole
below the highest SACKed byte is resent once, while the bytes in flight
(resent holes, everything past the highest SACK) are below cwnd. Without
blocks the NewReno rule (hunk 2) applies. A fast retransmit no longer
restarts within a recovery (RFC 6582 3.2): it rewound the resend point and
resent every hole again. An RTO forgets the blocks, like gVisor.
A hole that crosses the end of the send ring goes out in two segments.
Tests: `sack_recovery_resends_every_hole_of_a_window_at_once` and
`a_hole_across_the_send_ring_end_is_resent_without_a_timeout` in `stack.rs`,
`test_shift_through_holes_and_data` in `assembler.rs`.

## 7. 256 out-of-order ranges

`Cargo.toml` (feature `assembler-max-segment-count-256`, used by
`xray-netstack`): a receive window kept at most 32 out-of-order ranges and
dropped any segment that would open another one, without an ACK. A gVisor
sender (Go's WireGuard and MASQUE peers) then saw neither an ACK nor a SACK
for those segments and resent them one per RTO: a WireGuard download from Go
over a 20 Mbit link with a 100-packet queue never finished. 256 ranges hold a
512 KiB window that lost every other segment. `storage/assembler.rs` keeps
the ranges on the heap only while there are any (needs `alloc`): a socket
slot is as large as a TCP socket and outlives it, and two inline assemblers
(hunk 6) made it 8.5 KiB instead of under 1 KiB.
Tests: `a_window_with_100_holes_is_kept` and
`a_socket_slot_does_not_hold_256_out_of_order_ranges` in `stack.rs`.

## 8. An emptied receive buffer restarts at its front

`socket/tcp.rs` (`process`): a TCP receive ring kept writing where the last
segment ended, so a bulk flow cycled through, and kept resident, its whole
512 KiB buffer even when the application read every segment at once. When
the buffer is empty and nothing waits out of order, the next segment goes to
its front (`RingBuffer::enqueue_many_with`, which `send` uses, already does
this). WireGuard client, 16 downloads over 20 Mbit: +9.0 -> +5.0 MiB RSS.
Test: `an_emptied_receive_buffer_restarts_at_its_front` in `stack.rs`.

## 9. Any number of interface addresses

`iface/interface/mod.rs` (`ip_addrs`, `update_ip_addrs`): the interface kept its
addresses in a `heapless::Vec` of `IFACE_MAX_ADDR_COUNT`, a build-time number.
Go takes any number of WireGuard `address` entries (gVisor has no cap), so the
list is an `alloc::vec::Vec` (needs `alloc`). `multicast.rs` copies it with
`to_vec`; the crate's tests push without `unwrap`.
Test: `a_client_holds_every_address` in `stack.rs`.

## 10. UDP buffers grow as datagrams queue

`socket/udp.rs` (`set_buffer_limits`, `make_room`) and
`storage/packet_buffer.rs` (`shortage`, `grow_metadata`, `grow_payload`): a
UDP socket needed its largest buffers up front. The WireGuard/MASQUE client
gave every flow 2 x (256 slots, 256 KiB), which an allocator that reuses
memory zeroes whole: 507 KiB of RSS a flow (glibc arena, `udp_flow_rss`),
and a DNS query straight to the tunnel is a flow. With limits set, a
datagram that does not fit (sent, or received in `process`) doubles what
the buffer is short of, up to its limit, instead of being refused or
dropped: the slots when the metadata ring is full (or has fewer than the
two a wrap with padding takes), the bytes when the payload ring cannot
take it; many small datagrams leave the payload ring as it was. The packets
move in order, unwrapped (`RingBuffer::grow`, hunk 5), so padding entries
stay valid. Without limits nothing changes. Tests:
`udp_buffers_start_small_and_grow_to_their_limits` and
`udp_buffers_grow_only_what_is_short` in `stack/tests.rs`,
`test_grow_keeps_padded_packets_and_shortage_agrees` and
`test_shortage_names_the_full_ring` in `packet_buffer.rs`.

## 11. The smoothed RTT is readable

`socket/tcp.rs` (`smoothed_rtt`): the userspace stack grows a dialed
connection's receive buffer when the application read half of it within one
RTT (Linux `tcp_rcv_space_adjust`, gVisor's moderate receive buffer), so it
needs the socket's RTT estimate; the handshake gives the first sample. No
behaviour of the socket changes. Tests: `a_fast_download_grows_the_receive_buffer`
and `a_slow_reader_keeps_the_first_receive_buffer` in `stack.rs`.
