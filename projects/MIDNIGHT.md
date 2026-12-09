# PROJECT MIDNIGHT
## Operation Happy New Fear

**Institute of Computational Irregularities™ | Concept v0.1 | 9 December 2026**

> Questionable hardware. Questionable methods. Legitimate science.

### Mission

Have fun with old hardware. Investigate whether a heterogeneous cluster of supposedly obsolete computers can coordinate a New Year's countdown, share a single partitioned display and execute a scheduled task at the same instant. The event target is **2027-01-01 00:00:00 UTC** (midnight in Scotland).

Status: proposed; no experiments have been run. Participation depends on available working hardware, and Ron's acquisition is not assumed.

### Countdown wall

![Six-panel countdown dashboard mock-up](MIDNIGHT-dashboard.svg)

One screen, six independent logical display partitions. A browser on a display host can compose them over the LAN; no physical video cable from every node is necessary. The mock-up illustrates the intended design, not actual clock synchronisation.

| Participant | Proposed role |
|---|---|
| Manhattan Project | Compute node; controlled CPU-load test |
| Jurassic Park | Legacy compute node |
| Area 51 | Legacy compute node |
| Operation Storm | Additional heterogeneous node |
| Plankton | Management / optional lightweight timing participant |
| Ron | Coordinator and display host, if available |

### Method A — Centralised countdown

```mermaid
flowchart TD
    NTP[Internet time servers / NTP] -.-> M[Manhattan Project]
    NTP -.-> J[Jurassic Park]
    NTP -.-> A[Area 51]
    NTP -.-> S[Operation Storm]
    NTP -.-> P[Plankton]
    NTP -.-> R[Ron]
    M --> R
    J --> R
    A --> R
    S --> R
    P --> R
    R --> D[Shared partitioned display]
```

Each node calculates and publishes its current countdown value and timestamp. Ron receives and renders these updates in a six-panel dashboard, including its own panel. Network delay, queuing, coordinator load and browser rendering may all affect what the audience sees. For a centralised execution trial, Ron also issues the GO message at the target time; nodes log reception and local task start.

### Method B — Independent execution

```mermaid
flowchart TD
    NTP[Internet time servers / NTP] -.-> M[Manhattan Project]
    NTP -.-> J[Jurassic Park]
    NTP -.-> A[Area 51]
    NTP -.-> S[Operation Storm]
    NTP -.-> P[Plankton]
    NTP -.-> R[Ron]
    M --> D[Shared display / independent panels]
    J --> D
    A --> D
    S --> D
    P --> D
    R --> D
```

Each node receives the target timestamp before the event and independently schedules a harmless local task using its synchronised clock. No just-in-time GO message is required. Each node reports its countdown and timing evidence to the display host; the shared screen still has network, composition and refresh latency, even though task execution is independent of Ron. Results can be collected after the deadline.

### Research protocol

- Compare both architectures in repeated short rehearsal countdowns before the one-off New Year's event.
- Synchronise with NTP ahead of time (e.g. chrony on Linux); log estimated clock offset and uncertainty. Internet connectivity is not required continuously after initial synchronisation, but drift must be monitored.
- Distribute a UTC target and unique run ID. Record wall-clock and monotonic timestamps, task start, finish, CPU load and clock-sync status. Use a harmless identical task on each node.
- Test idle conditions, controlled high CPU load (including Manhattan Project), and coordinator load separately. Do not override thermal protection.
- Report per-node signed start error relative to the target, inter-node start spread, run-to-run jitter, missing messages and round-trip latency. Report one-way latency only where clock uncertainty permits.
- Separate execution synchrony from display synchrony. At 60 Hz a frame is approximately 16.67 ms; visible transition timing requires independent observation (e.g. a high-frame-rate recording), rather than treating browser timestamps as physical display measurements.
- Record hardware, OS, time service, network conditions and limitations. No measured values are claimed in advance.

Hypothesis: removing the central GO message reduces network-dependent execution jitter, but it does not remove local scheduler delays, clock errors or screen-rendering delays. Older hardware may or may not exhibit greater timing variability.

Proposed implementation: Python node agents, HTML/CSS dashboard, WebSockets or equivalent local transport, NTP and structured JSON/CSV logs. Bind services to the local network only, use explicit participant configuration, and avoid exposing control endpoints to the internet.

### Midnight ceremony

At 00:00, the countdown panels announce **2027 — THE MACHINES ARE AWAKE.** Ron delivers the ceremonial voice announcement: **INITIATING PROJECT SKYNET.** Optional coordinated playback of the traditional Auld Lang Syne (locally available audio, at reasonable volume).

### Procurement and cosmetic engineering

Target incremental computing hardware budget: £0, subject to availability. RGB lighting is financially irresponsible. Ron's proposed enterprise-grade moustache (1) and googly eyes (2) are funded separately and have no claimed computational benefit. Fan-induced eye movement is an unofficial load indicator, not an instrument.

### Deliverables

- Countdown dashboard mock-up and architecture diagrams (this concept).
- Runnable node agents and dashboard, to be implemented.
- Rehearsal logs, timing analysis and a short reproducible report, to be produced after testing.

The science is serious. The institutional culture is not.
