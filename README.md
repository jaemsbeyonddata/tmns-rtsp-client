# TmNS RTSP Client / Conformance Tester

[![License](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)

A Linux command-line tool for testing **IRIG-106 TmNS RTSP server**
implementations (`RTSPDataSource`s). It exercises the full RTSP method set —
`OPTIONS`, `SETUP`, `PLAY`, `PAUSE`, `TEARDOWN`, `DESCRIBE`, `GET_PARAMETER`,
`SET_PARAMETER`, `ANNOUNCE`, `RECORD`, `REDIRECT` — receives and **decodes** the
resulting `TmNSDataMessage` data stream (ApplicationDefinedFields options +
standard-PackageHeader Packages + MeasurementData), and validates the exchange
against the standard with both positive and negative conformance checks.

- **No dependencies** — Python 3.7+ standard library only.
- Includes a **mock TmNS source** so you can try the client without hardware.

## Protocol background

The tool targets the *RTSPControlChannel* / *RTSPDataChannel* defined in
**RCC / IRIG 106 Chapter 26** ("TmNS Data Message Transport"), with data
framed by the `TmNSMessageHeader` from **Chapter 24**. Key points the tool
relies on:

| Aspect | TmNS rule (Ch. 26) |
| --- | --- |
| Control transport | RTSP 1.0 (RFC 2326) over **TCP** |
| Roles | Sink = RTSP **client**, Source = RTSP **server** |
| Default port | **55554** (MDL `ListeningPort`) |
| Required methods | OPTIONS, SETUP, TEARDOWN, PLAY, PAUSE |
| Transport header | `TMNS/TMNSP/{UDP\|TCP};unicast\|multicast;destination=;ttl=;client_port=` |
| TCP data channel | **Separate** TCP channel (no RFC-2326 interleaving); **sink listens, source connects** |
| Range header | PTP form `ptp-clock=<start>-<end>` (`start`/`now`/ts and `end`/`now`) |
| PLAY pacing | `Speed` **or** `Bandwidth` (mutually exclusive) |
| Request URI | `TmNS_Request_Defined_URI` (MDID/PDID/MeasID lists, dest, opts, DSCP) |
| Data | `TmNSDataMessage`s; end signalled by **EndOfDataFlag** (MessageFlags bit 0) or an empty header with `MessageFlags=0x0001`, `MessageLength=24` |

The 24-byte big-endian `TmNSMessageHeader` parsed on the data channel:

```
word0: MessageVersion(4) OptionWordCount(4) Reserved(4) MessageType(4) MessageFlags(16)
word1: MessageDefinitionID(32)
word2: MessageDefinitionSequenceNumber(32)
word3: MessageLength(32)          # whole message length in bytes, incl. header
word4: MessageTimestamp(64)
```
`MessageType` is 0 for a TmNSDataMessage, or 1 for one built per Chapter 24
Appendix 24-A (Chapter 11 data). `MessageFlags` (Ch.24 §24.2.1.5; bit 0 is
the least significant bit, per Chapter 21 Appendix 21-B):

| Bit(s) | Mask | Flag | Meaning when set |
| --- | --- | --- | --- |
| 15–8 | `0xFF00` | reserved | must be 0 on transmission |
| 7 | `0x0080` | `StandardPackageHeaderFlag` | all Packages use the standard PackageHeader |
| 6 | `0x0040` | `PlaybackDataFlag` | playback data (0 = live) |
| 5–4 | `0x0030` | `MessageFragmentationFlags` | `01` first, `10` middle, `11` last fragment (`00` = complete) |
| 3 | `0x0008` | `DataSourceAcquiredDataFlag` | **simulated** data (0 = acquired) |
| 2 | `0x0004` | `DataSourceTimeLockFlag` | source time **NOT locked** to the IEEE 1588 master |
| 1 | `0x0002` | `DataSourceHealthFlag` | **error** in the part of the source that made the message |
| 0 | `0x0001` | `EndOfDataFlag` | End-of-Data message |

A source that combines messages ORs the three DataSource flags of the
originals (Ch.26 §26.5.4), so any lost lock, error or simulated input carries
through.

> Reference: RTSP = RFC 2326 (obsoleted by RFC 7826). TmNS = IRIG 106
> Chapters 21–28.
>
> **Validated against RCC 106-24 (October 2024)**, reading the TmNS chapters
> 21–28 (Chapters 24 and 26 define everything on the wire here). The
> RTSP control/data channel (Ch.26) — methods, Transport/Range headers, URI
> syntax, port 55554, 457, End-of-Data — and the `TmNSMessageHeader` /
> MessageFlags / standard `PackageHeader` (Ch.24) are byte-identical to the
> 106-19/106-20 editions. The only 106-24 addition relevant to the tool is
> ApplicationDefinedFields option-kind `0x89` (Egress Timestamp), which the
> decoder recognizes alongside `0x88` (Ingress Timestamp).

## Files

- `tmns_rtsp_client.py` — the client / conformance tester.
- `tmns_rtsp_server.py` — a playback `RTSPDataSource` that serves `.tmns` recordings.
- `tmns_mock_server.py` — a minimal mock `RTSPDataSource` test fixture.
- `tmns_message.py` — TmNS message builders + `.tmns`/`.index` record helpers.
- `make_sample_tmns_message.py` — generate a `.tmns` PCM recording + `.index`.
- `chapter11.py` — IRIG-106 Chapter 11 packet reader + Appendix 24-A → TmNS mapping.
- `ch10_to_tmns.py` — wrap a Chapter 10/11 `.ch10` file into a `.tmns` recording.
- `make_sample_ch10.py` — generates a small valid `.ch10` file for testing.

## Usage

```
tmns_rtsp_client.py <command> <host> [options]
```

Commands: `test`, `stream`, `method`, `interactive`.

### `test` — run the conformance suite

Runs a **positive phase** (OPTIONS → SETUP → PLAY with data reception → PAUSE →
TEARDOWN) followed by a **negative phase**, asserting the required status codes,
headers, and data behaviour, and reporting a pass/fail summary. Exit code is
`0` only if every check passes (good for CI).

```bash
python3 tmns_rtsp_client.py test 10.0.0.5 \
    --mdid 1-4 --lower UDP --client-port 6970 \
    --dest-ip 10.0.0.9 --range 'ptp-clock=now-' --play-seconds 5 --decode
```

**Positive checks:** OPTIONS 2xx; `Public` advertises the five required
methods; CSeq echo; SETUP 2xx with `Session` + `Transport`; PLAY 2xx with an
active session; data received on the data channel; no per-MDID sequence gaps;
PAUSE 2xx; OPTIONS mid-session (keep-alive path) 2xx; a **second PLAY after
PAUSE** (resume/replay on the same session) 2xx; TEARDOWN 2xx. With
`--lower TCP`, also that the source did not close the data connection before
End-of-Data.

**Negative checks:**

| Check | Expected |
| --- | --- |
| Unknown method (`FLYAWAY`) | 501 Not Implemented / 405 |
| SETUP with a non-TmNS Transport profile | 461 Unsupported Transport / 4xx |
| PLAY with a malformed Range | 457 Invalid Range / 4xx |
| PLAY without an established Session | 454 Session Not Found / 4xx |
| TEARDOWN with an unknown Session id | 454 Session Not Found / 4xx |
| Session-timeout expiry (`--check-timeout`, opt-in) | 454 after the timeout |

Each negative test uses a fresh control connection so it is isolated, and a
dropped connection is accepted as a valid rejection.

Add `--decode` (or `--hexdump`) to see the received payload broken down into
options, Packages, and MeasurementData. Add `--check-timeout` to also verify
session expiry (this waits for the server's advertised timeout).

### `stream` — one full session and receive data

```bash
python3 tmns_rtsp_client.py stream 10.0.0.5 \
    --uri 'rtsp://10.0.0.5:55554/TmNS/1.0/&1' \
    --lower TCP --client-port 6970 --play-seconds 15
```

At the end of the PLAY it prints a **summary** of the data received:

```
==== PLAY summary ====
  duration      : 1:00:00  (3600.0 s)
  messages      : 1,080,000  (avg 300.0 msg/s)
  data          : 4.21 GiB  (avg 1.20 MiB/s)
  packages      : 2,160,000
  MDIDs         : 7  (1 distinct)
  PDIDs         : 200-201  (2 distinct)
  sequence gaps : 3  (est. 12 message(s) lost)
  gaps by MDID  : 7=3 gap(s)/12 lost
  duplicates/reorders : 0
  kernel drops  : 0
  end-of-data   : yes
```

`end-of-data` is `yes` only when the End-of-Data message arrived. If a TCP
source closes the data connection without sending it, the line reads
`no -- data connection closed by the source`. `stream` exits with `1` if SETUP
or PLAY is rejected.

MDIDs/PDIDs are shown as compact ranges (e.g. `1-4,7`). Sequence gaps are
detected per-MDID (`MessageDefinitionSequenceNumber`, Ch.26 §26.5.1); the
**estimated lost-message count** is the sum of the sequence-number deltas
across gaps, with a per-MDID breakdown. Duplicate or out-of-order sequence
numbers are counted separately as `duplicates/reorders` (not as loss).

**Gap log (`--gap-log FILE`).** Writes one CSV row per sequence gap, so you can
see where each gap happened and compare runs. For example, replay the same
closed range twice: identical rows mean the gaps are in the recorded data, not
caused by delivery.

```
recv_time,mdid,prev_seq,next_seq,missing,msg_timestamp
2026-09-16T20:49:13.914594,1,9,13,3,1789572854.000000000
2026-09-16T20:49:13.914937,1,42,50,7,1789572857.000000000
```

`recv_time` is the local receive time, and `msg_timestamp` is the
`MessageTimestamp` (seconds.nanoseconds) of the message *after* the gap. The
file is overwritten at startup and line-buffered, so `tail -f` works during a
long playback. Available on `stream`, `test`, `method` and `interactive`.

**Kernel drops (UDP, Linux).** `kernel drops` (`kdrops=` on one-line totals)
counts datagrams the kernel discarded on the data socket because its receive
buffer was full, i.e. the client could not read fast enough, via the
per-socket `SO_RXQ_OVFL` counter. When `kernel drops` roughly equals the
estimated `lost`, the loss happened on this host, not on the network. Drops
after the last datagram received (e.g. a dropped End-of-Data) can't be
reported, because the count arrives with the next datagram.

**Receive buffer (`--rcvbuf SIZE`).** The data socket requests a 64 MiB
`SO_RCVBUF` by default (`--rcvbuf 64M`; bytes or a `K`/`M`/`G` suffix; `0`
keeps the OS default) so high-rate bursts don't overflow. Linux silently caps
the request at `net.core.rmem_max` (often ~208 KiB). The client warns when
this happens, and you can raise the cap with:

```bash
sudo sysctl -w net.core.rmem_max=67108864
```

(Running with `CAP_NET_ADMIN` bypasses the cap via `SO_RCVBUFFORCE`.) The
granted size is shown as `rcvbuf=` in the interactive `status` command.

**Quiet receive fast path.** Unless `--decode`/`--hexdump`/`-v` is on (and
always for interactive background streaming), the receiver doesn't decode
messages. It reads the message header and PackageHeaders in place and updates
the same totals (messages, bytes, packages, MDIDs/PDIDs, gaps). It also reads
every queued UDP datagram per wake-up instead of one per `select()`. This
keeps a Python client up with high message rates; per-message decoding
switches back on only when it's needed for output.

### Long / continuous playback

For large datasets that take a long time to transfer (e.g. a bounded
`ptp-clock=start-end` range that streams for an hour), three options make this
practical:

| Option | Effect |
| --- | --- |
| `--play-seconds 0` | receive **until End-of-Data** instead of a fixed time (Ctrl-C also stops cleanly and still prints the summary) |
| `--stats-interval N` | print a **running statistics** line every `N` seconds (default 10; `0` disables) |
| `--keepalive N` | send an RTSP keep-alive every `N` seconds so the server doesn't expire the session during the long PLAY. Omit it for **auto** (half the server's advertised session timeout); `0` disables |
| `--keepalive-method` | keep-alive request: `auto` (default — `GET_PARAMETER`, falling back to `OPTIONS` if the server returns 501/405), `options`, `get_parameter`, or `set_parameter`. Use `options` for servers that don't implement `GET_PARAMETER` |

```bash
# Play an entire recorded range to completion, with live stats and keep-alive:
python3 tmns_rtsp_client.py stream 10.0.0.5 --mdid 1 --lower TCP \
    --client-port 6970 --dest-ip 10.0.0.9 \
    --range 'ptp-clock=start-end' --play-seconds 0 --stats-interval 5
```

Running output looks like:

```
* Receiving until End-of-Data, stats every 5s, keep-alive every 30s ...
  [0:00:05] msgs=1,500 (300/s) data=6.05 MiB (1.21 MiB/s) pkgs=3,000 mdids=1 gaps=0
  [0:00:10] msgs=3,000 (300/s) data=12.1 MiB (1.21 MiB/s) pkgs=6,000 mdids=1 gaps=0
  ...
```

These options apply to `stream`, `test`, and `interactive`.

### `method` — run one or more methods on a single session (scriptable)

Give **one or more** methods; they run in order on a single connection,
keeping the session (Session id, CSeq, data channel) across them — the
scriptable counterpart to interactive mode. `SETUP` opens the data channel,
`PLAY` receives data for `--play-seconds` (0 = until End-of-Data) and prints a
summary, and `TEARDOWN` ends the sequence. Full wire dump is shown; `DESCRIBE`
responses are parsed into SDP `m=`/`a=`/`s=` lines.

```bash
# single method probe
python3 tmns_rtsp_client.py method 10.0.0.5 OPTIONS
python3 tmns_rtsp_client.py method 10.0.0.5 DESCRIBE --mdid 1

# a full flow on one session (SETUP..PLAY..PAUSE..PLAY..TEARDOWN)
python3 tmns_rtsp_client.py method 10.0.0.5 --mdid 1 --client-port 6970 \
    --dest-ip 10.0.0.9 --play-seconds 5 \
    OPTIONS SETUP PLAY PAUSE PLAY TEARDOWN

python3 tmns_rtsp_client.py method 10.0.0.5 GET_PARAMETER --param packets_received
python3 tmns_rtsp_client.py method 10.0.0.5 SET_PARAMETER --param rate=100
python3 tmns_rtsp_client.py method 10.0.0.5 ANNOUNCE --body-file stream.sdp
```

It accepts the same transport/receive options as `stream` (`--lower`,
`--client-port`, `--group`, `--range`, `--speed`, `--bandwidth`, `--keepalive`,
`--decode`, …).

### `interactive` — drive the control channel by hand

Keeps one connection (and session) open. Type `help` (or `?`) at the prompt
for the full command list with parameters plus the current URI/transport/
session context. Commands: `help`, `status`, `connect`, `disconnect`,
`options`, `describe`, `setup`, `play [secs]`, `pause`, `resume`, `stats`,
`stop`, `teardown`, `record [range]`, `redirect`, `announce <sdp>`,
`get [param...]`, `set <k> <v>`, `uri <new>`, `range <v>`, `speed <v>`,
`bandwidth <v>`, `config [k [v]]`, `log [file|off]`, `quit`.

The app connects at startup by default. `disconnect` closes the control
channel from inside the app (the session ends, and the loop **won't**
auto-reconnect), and `connect` reopens it — useful for testing drops or
switching a server on/off. (An *unexpected* drop still auto-recovers; a
deliberate `disconnect` does not.)

The PLAY headers — **Range**, **Speed**, and **Bandwidth** (Ch.26 Table 26-1)
— each have a shortcut command (and are also settable via `config`); the next
`play` uses them. Speed and Bandwidth are mutually exclusive, so setting one
clears the other.

`status` shows the session state at a glance — connection, RTSP state
(`INIT`/`READY`/`PLAYING`/`PAUSED`), session id and timeout, keep-alive,
request URI/transport/range, data-channel (transport, port, multicast group,
open, receiving) and received totals, and the current CSeq. (`stats` is just
the received-data totals; `status` is the whole session.)

**Streaming, pause and resume.** Plain `play` (no seconds) streams in the
**background** and returns you to the prompt immediately, so you can
`pause` and then `play` (or `resume`) to control the stream live:

```
tmns-rtsp> setup
tmns-rtsp> play            # streams in the background
tmns-rtsp> stats           # running totals: messages, bytes, packages, gaps
tmns-rtsp> pause           # server stops sending
tmns-rtsp> play            # resume
tmns-rtsp> stop            # stop receiving (keep the session) + print summary
tmns-rtsp> teardown
```

`play N` instead does a **foreground** receive for `N` seconds (blocking, with
per-message output) — handy for a quick look. Background streaming is quiet by
design; use `stats` for totals on demand.

**A TCP data connection lasts until `teardown`.** Once the source connects,
`stop`, `pause` and `play` keep reading from the same connection, and any bytes
of a partly received message are kept so the stream stays aligned. The client
waits for a new connection only after `teardown`, or if the source closes it
(a source that closes after End-of-Data and connects again on the next PLAY
works too).
A quiet connection is never timed out, so a PLAY whose `ptp-clock` range starts
in the future can sit idle until the source starts sending. While stopped,
nothing reads the connection, so the source is held back by TCP flow control
until you `play` again.

**The session is kept alive from `setup` until `teardown`.** A background
keep-alive thread starts at SETUP and runs continuously — through PLAY, PAUSE,
End-of-Data, and while idle at the prompt — so the server never times the
session out. This lets you change the Range (`range …`/`config`) and `play`
again, repeatedly, on the same session without worrying about the timeout.
Keep-alives run **silently** (no per-interval RTSP dump); their status shows in
`help`/`?` and `status` as a `keep-alive:` line, e.g.
`options every 20s — session alive`. It stops on `teardown`, disconnect, or
quit. (Set `--keepalive 0` to disable it, or `--keepalive N` to force an
interval when the server doesn't advertise a timeout.)

**Changing the session context at runtime.** `config` (no args) lists every
context variable; `config <key> <value>` changes one; `uri`/`range` are
shortcuts. Header/behaviour values (`range`, `speed`, `bandwidth`,
`keepalive`, `stats_interval`, …) apply to the **next `play`**; transport
values (`lower`, `cast`, `client_port`, `group`, `interface`, `destination`,
`ttl`) apply to the **next `setup`**. Use `none` to clear an optional value.

```
tmns-rtsp> range ptp-clock=start-end     # set the PLAY Range
tmns-rtsp> config speed 2.0              # 2x
tmns-rtsp> setup
tmns-rtsp> play                          # uses the new Range/Speed
tmns-rtsp> config lower TCP              # switch data transport (next setup)
tmns-rtsp> config group 239.1.2.3        # multicast group (next setup)
tmns-rtsp> config                        # list the full context
```

**Logging.** Add `--log` on the command line to record everything (RTSP
requests/responses, warnings, summaries) to a timestamped file
`rtsp_log_<date>_<time>.txt` (or `--log <file>` for a specific path). In
interactive mode you can also toggle it at runtime: `log` starts a log,
`log <file>` logs to a named file, and `log off` stops. Log lines are
timestamped and stripped of color, so they capture exactly what the server
sent — handy for diagnosing things like a `CSeq`/header quirk.

The prompt supports line editing and **command history** — use the up/down
arrows to recall previous commands. History is saved to
`~/.tmns_rtsp_history`, so it persists across sessions (requires the `readline`
module, standard on Linux/macOS).

If the control connection drops (server restart, idle timeout, network blip),
the session **auto-recovers**: the next command reports the loss, reconnects
the control channel, resets the RTSP session, and (for `options`/`describe`/
`setup`) retries automatically — so you don't have to quit and relaunch. After
a reconnect the server-side session is gone, so re-run `setup` before
`play`/`pause`/`teardown`.

```bash
python3 tmns_rtsp_client.py interactive 10.0.0.5 --mdid 1 --lower UDP --client-port 6970
```

### Building the request URI

Either pass a complete `--uri`, or let the tool build a
`TmNS_Request_Defined_URI` from parts:

| Option | Meaning |
| --- | --- |
| `--mdid N` (repeatable, `A-B` for a range) | MessageDefinitionID request |
| `--pdid N` + `--delivery-mdid M` | PackageDefinitionID request |
| `--measid N` + `--delivery-mdid` + `--delivery-pdid` | MeasurementID request |
| `--dest-ip` / `--dest-port` | where the source should send data |
| `--playback l\|p` | live / playback marking |
| `--timeopt o\|c` | original / current timestamps |
| `--dscp N` | delivery DSCP |

### Transport / data-channel options

`--lower UDP|TCP`, `--cast unicast|multicast`, `--destination`, `--ttl`,
`--client-port`, `--client-port-hi`, `--group <mcast>`, `--interface <ip>`,
`--rcvbuf <size>`.

For **UDP** the client binds `client_port` locally and receives datagrams.
For **TCP** the client **listens** on `client_port` and the source connects to
it (per Ch. 26 §26.4.2.1).

**Multicast:** TmNS DataChannels are frequently UDP multicast. If the server
delivers to a multicast group, the client must **join** that group or the
kernel silently drops the datagrams (you'll see them in `tcpdump` but the app
receives nothing). Pass the group with `--group 239.x.y.z` (or a multicast
`--dest-ip`/`--destination`) so the client joins it; use `--interface <local-ip>`
to pick the receiving NIC. The client also **adopts the server's SETUP
`Transport` response** automatically — if the server's reply specifies a
multicast `destination` or a different `client_port`, the data channel is
re-opened to match before PLAY (and it warns if the server's lower-transport
differs from `--lower`).

## Try it locally with the mock server

```bash
# terminal 1 — start a mock source on the default port
python3 tmns_mock_server.py --port 55554 --mdid 7 --rate 50

# terminal 2 — run the conformance suite against it
python3 tmns_rtsp_client.py test 127.0.0.1 --mdid 7 \
    --lower UDP --client-port 6970 --dest-ip 127.0.0.1 --play-seconds 2
```

Expected: all checks `PASS`. Use `--range 'ptp-clock=start-end'` to exercise
the bounded-range End-of-Data path (`end-of-data: yes`).

## Recording playback server (`.tmns` / `.index`)

`tmns_rtsp_server.py` is a fuller `RTSPDataSource` that plays back **recorded**
TmNSDataMessages from a `.tmns` file, using a `.index` file to binary-search
the Range on PLAY.

The record/index container (defined in `tmns_message.py`) is purpose-built for
this project — there is no standardized TmNS record-file format in IRIG-106
(recordings are normally carried via Chapter 10/11). Its **contents** are
standard Chapter 24 TmNSDataMessages:

- `.tmns` — a 16-byte header then a sequence of Chapter 24 TmNSDataMessages,
  each framed by its `MessageLength`.
- `.index` — a time-ordered table `(MessageTimestamp, file_offset, MDID,
  MessageLength)` for fast Range search. Its header's entry count is kept
  modulo 2^32; readers take the real count from the file size, so an index
  can hold more than 4G entries.

Generate a PCM recording and play it back:

```bash
# make sample.tmns + sample.index (PCM minor frames, IRIG-106 Ch.4 sync)
python3 make_sample_tmns_message.py -o sample -n 500 --rate 100 --mdid 7 --pdid 2305

# serve it (single pair)
python3 tmns_rtsp_server.py --tmns sample.tmns --index sample.index --port 55554

# in another terminal, play it back with the client
python3 tmns_rtsp_client.py stream 127.0.0.1 --mdid 7 --lower UDP \
    --client-port 6970 --dest-ip 127.0.0.1 --play-seconds 0 --decode
```

On PLAY the server reads the `Range` (`ptp-clock=start-end`, where `start`/`end`
resolve to the recording bounds or a PTP timestamp), seeks via the index, and
streams the matching messages (filtered by the request URI's MDID list),
ending with End-of-Data. Playback is **real-time** by default (paced from the
message timestamps; scale with `--speed` or the RTSP `Speed` header, or use
`--asap` for maximum rate).

**Folder mode** — many recordings, played back in time order, with the `.tmns`
and `.index` files in separate directories:

```bash
python3 tmns_rtsp_server.py --tmns-dir recordings/ --index-dir indexes/ --port 55554
```

Each `X.tmns` is paired with `X.index`; recordings are sorted by start time and
streamed in order for the requested Range. Recordings whose time spans overlap
are merged message by message in timestamp order (with the default
`--order timestamp`, below).

**Out-of-order recordings.** A `.tmns` doesn't have to be in time order (a
Chapter 10 file can interleave channels out of order). The index header
records whether it is; an index written before that flag existed is checked
once at start-up. `--order` picks how such recordings play:

- `--order timestamp` (default) — messages go out in timestamp order. An
  out-of-order recording is played by walking the index: back-to-back
  messages are fetched with one read, and an MDID filter is applied from the
  index, before reading. Recordings whose time spans overlap are merged by
  timestamp.
- `--order recorded` — each recording plays *as recorded*, in file order,
  keeping the original interleaving between channels; recordings play one
  after another by start time, never merged. The Range still selects
  messages by timestamp, so the server reads from the lowest to the highest
  file offset of the Range's messages and skips the rest. With real-time
  pacing, a message whose timestamp is behind the schedule (a timestamp going
  backwards) is sent at once.

For a recording already in time order the two are the same.

```bash
python3 tmns_rtsp_server.py --tmns-dir recordings/ --order recorded
```

The server implements the full control channel and **passes the conformance
suite** (20 checks over UDP, 21 over TCP).

### Large recordings (hundreds of GB)

Both ends are built to stream very large recordings without slowing down or
growing in memory:

- **Index is memory-mapped.** Opening a `.index` is instant and takes no RAM
  beyond the page cache, whatever its size; a Range is found by binary search
  on the mapped file. (MDIDs are listed at start-up only for indexes of up to
  50M entries, since listing them reads the whole index.)
- **Zero-copy TCP.** An `--asap` (or `Speed: 0`) PLAY over TCP with no MDID
  filter sends the Range as file bytes straight to the socket with
  `sendfile()`, a few MB at a time so PAUSE still takes effect at once. This
  applies to a time-ordered recording that overlaps no other, and with
  `--order recorded` also to an out-of-order recording when the Range covers
  all of it; the rest are read message by message and sent in batches.
- **Large reads, batched writes.** Every other mode reads the `.tmns` in 4 MB
  chunks and sends messages from them without copying; TCP writes are
  coalesced up to 256 KB.
- **Exact pacing.** Real-time playback follows one fixed schedule from the
  first message's timestamp, so sleep overhead doesn't accumulate. A gap in
  the recording longer than 2 s (after `--speed`) is shortened to 2 s.
- **Index writing.** `RecordWriter` (used by `make_sample_tmns_message.py` and
  `ch10_to_tmns.py`) streams index entries to a temporary file as it writes
  the `.tmns`, so memory stays flat (~50 MB) however large the recording;
  on close a time-ordered recording's entries are copied straight into the
  `.index`, and an out-of-order one is merge-sorted on disk in bounded runs.
- **Client.** The TCP data channel reads into one reusable 4 MB buffer
  (`recv_into`) and accounts every whole message in it in one tight loop; UDP
  datagrams land in a reusable buffer too. Statistics are unchanged.

On one loopback host (Python 3.12), compared with the previous version:

| Playback | Before | After |
| --- | --- | --- |
| TCP `--asap`, 1 KB messages | 110 MiB/s | ~690 MiB/s |
| TCP `--asap`, 84-byte messages | 156k msg/s | ~920k msg/s |
| Open a 10M-entry index | 5 s, 1.7 GB RAM | < 1 ms |
| Paced, 10 kHz recording at 1x / 5x | 5.2k / 9.4k msg/s | 10k / 50k msg/s |

Over UDP every message is its own datagram, so the rate is bounded by the
receiver's socket buffer: raise `net.core.rmem_max` (see `--rcvbuf`) before a
fast UDP playback, or prefer TCP for `--asap`.

### Sessions (both servers)

Chapter 26 sets no number of sessions a source must support, and no rule for
methods sent out of order; both come from RFC 2326. The two servers apply it
like this:

- `--max-sessions N` caps the open sessions. A SETUP past the cap gets
  `503 Service Unavailable`. A session that has gone quiet for longer than
  `--session-timeout` is dropped before counting, so it doesn't hold a slot.
  The default `0` means no cap.
- A SETUP with no `Session` header opens a new session. A SETUP that carries
  the `Session` header of an existing session changes that session's
  transport. While its stream is running (playing or paused) that's refused
  with `455 Method Not Valid in This State`; `teardown` first. An unknown
  session id gets `454`.
- Closing the control connection ends every session set up on it, including
  an earlier one that never got a TEARDOWN.

### Wrapping Chapter 10/11 into a recording (Appendix 24-A)

`ch10_to_tmns.py` converts an IRIG-106 Chapter 10/11 `.ch10` recording into a
`.tmns`/`.index` pair by applying the **Chapter 24 Appendix 24-A** mapping
(Channel ID → MDID, Data Type/Version → PDID, Packet Flags → PackageStatusFlags,
secondary-header time → MessageTimestamp, packet body → Package payload; large
bodies split across Packages). The result is served like any other recording:

```bash
python3 ch10_to_tmns.py flight.ch10 -o flight        # -> flight.tmns + flight.index
python3 tmns_rtsp_server.py --tmns flight.tmns --index flight.index --port 55554
```

(The mock server can also play a `.ch10` **live** via `--ch10`; see below.)

## Chapter 11 playback (Appendix 24-A)

The mock can play back a real **IRIG-106 Chapter 11** (`.ch10`/`.c10`)
recording instead of synthetic data, encapsulating each Chapter 11 packet body
as a TmNS Package using the **Chapter 24 Appendix 24-A** field mapping:

| Chapter 11 field | → TmNS field |
| --- | --- |
| Channel ID (16b) | lower 16 bits of **MDID** (upper 16 via `--mdid-upper`) |
| Data Type (8b) | bits 15..8 of **PDID** |
| Data Type Version (8b) | bits 7..0 of **PDID** |
| Packet Body | TmNS Package payload (MeasurementData) |
| — | **MessageType 1** (TmNSDataMessage per Appendix 24-A) |

```bash
# generate a small valid sample recording (or use your own .ch10)
python3 make_sample_ch10.py -o sample.ch10 -n 12

# terminal 1 — play it back as a TmNS RTSPDataSource
python3 tmns_mock_server.py --port 55554 --ch10 sample.ch10 --rate 30

# terminal 2 — receive and decode the mapped Packages until End-of-Data
python3 tmns_rtsp_client.py stream 127.0.0.1 --lower TCP --client-port 6970 \
    --dest-ip 127.0.0.1 --play-seconds 0 --decode --hexdump
```

Fidelity of the mapping:

- **Large data types are split across multiple Packages** per Appendix 24-A
  A.1.d(2): a body larger than the 16-bit `PackageLength` (or than
  `--max-msg-bytes`) is divided into standard Packages, packed into as many
  messages as needed — nothing is dropped. `--max-msg-bytes` (default 60000)
  caps each message so it fits the transport (e.g. lower it toward the MTU for
  UDP).
- **Package Flags → PackageStatusFlags** and **secondary-header absolute
  (PTP) time → MessageTimestamp** (IEEE-1588 lower 64 bits; the RTC is carried
  in `PackageTimeDelta`, and is used as a relative timestamp when no secondary
  header is present).
- **The request URI's MDID list is honored** — only packets whose mapped MDID
  is requested are streamed (no `&`-list = all MDIDs).
- Delivered messages carry the `PlaybackDataFlag`; `MessageDefinitionSequence
  Number` is a monotonic per-MDID counter (Ch.26 §26.5.1). `--loop` replays the
  file; `--rate 0` sends as fast as possible; End-of-Data is sent when the file
  is exhausted (unless looping).

Remaining limitation: wire-level TmNSDataMessage **fragmentation** (Ch.26
§26.5.3) is not used — instead, message size is bounded via the multi-Package
split above, which is the Appendix 24-A mechanism for oversized data.

Chapter 11 time (RCC 106-24 Ch.11 §11.2.1): the secondary header's time
format comes from Packet Flags bits 3–2. **IEEE 1588** time (nanoseconds
word, then seconds word, per Figure 11-5) becomes the absolute
`MessageTimestamp`. The 64-bit **ERTC** gives a relative timestamp in
nanoseconds. **Chapter 4 binary weighted** time (a time of year, no year)
and packets with no secondary header use the 10 MHz RTC, also relative.
A packet header counts only when its sync pattern **and header checksum**
are right, so a stray `0xEB25` in packet data isn't taken for a packet; a
secondary header with a bad checksum is ignored. `ch10_to_tmns.py` reports
how many bytes it skipped and how many checksums failed.

## Notes & limits

- The mock server is a **test fixture**, not a conformance reference — it
  implements just enough behaviour to drive the client.
- Payload decoding covers the message-level structure: ApplicationDefinedFields
  options (Table 24-1), and **standard** PackageHeaders + MeasurementData
  bytes. Individual measurements inside a Package cannot be split without the
  MDL instance document; those bytes are shown raw (use `--hexdump`). Packages
  using MDL-described (custom) PackageHeaders are reported but not parsed.
- `Speed`/`Bandwidth` are sent as-is; the tool enforces that they are not both
  set on one PLAY.
- Add `-v/--verbose` to any command for the raw RTSP request/response and
  per-message data logging.

## Payload decoding

With `--decode`, each received `TmNSDataMessage` is broken down:

```
  msg mdid=7 seq=0 len=68 v=1 flags=0x0084 (live, std-pkg, TIME NOT LOCKED) ts=1785812738.452373504
    options: PackageCount=1
    package[0] pdid=42 len=36 status=0x00 time_delta=0ns measdata=24B
```

The flags are spelled out (see the `MessageFlags` table above); a message
whose source is not time-locked or reports an error is shown in yellow, and a
MessageType other than 0 is named (`type=1 (TmNSDataMessage per Appendix
24-A)`). Add `--hexdump` to also dump the MeasurementData bytes, and
`--decode-limit N` to cap how many messages are printed (`0` = unlimited).

### DataSource conditions (time lock, health, simulated)

Every receive (`stream`, `method`, `test`, `interactive`) tracks the
DataSource flags, with or without `--decode`:

- **Time lock** is followed per MDID. When an MDID's messages start carrying
  `DataSourceTimeLockFlag`, the client prints a line at once, and again when
  lock returns (the first 20 such events per data channel; later ones are
  counted only):

  ```
  ! MDID 1: source time NOT locked to the IEEE 1588 master (DataSourceTimeLockFlag, message ts 1792459955.288552999)
  * MDID 1: time lock regained (message ts 1792459955.730776786)
  ```

- The running stats line adds `unlocked=N`, as do interactive `stats` and
  `status`, and the PLAY summary reports:

  ```
    time lock     : 272 message(s) NOT locked to the IEEE 1588 master (3 loss event(s))
    unlock by MDID: 1=272
    simulated     : 762 message(s) of simulated data (DataSourceAcquiredDataFlag)
  ```

  With no unlocked message it says `time lock : locked`. Messages with
  `DataSourceHealthFlag` (source error), fragments, and non-zero reserved
  header bits are counted on their own lines when present.
- The conformance suite fails a source that sets Chapter 24 reserved header
  bits. Losing lock, an error or simulated data are conditions of the source,
  not protocol faults, so they are reported, not failed.

To try it, the mock can simulate them: `--unlock-cycle L,U` reports the source
time NOT locked for U seconds after every L locked seconds, and `--simulated`
marks its data as simulated:

```bash
python3 tmns_mock_server.py --port 55554 --rate 200 --unlock-cycle 10,2
```

## License

Licensed under the Apache License, Version 2.0. See [LICENSE](LICENSE) and
[NOTICE](NOTICE).

Copyright 2026 James Y.

This licenses the tool's source code only; it does not cover the RCC/IRIG 106
standard documents, which are published separately by the Range Commanders
Council (DISTRIBUTION A: approved for public release) and are only referenced
here, not redistributed.
