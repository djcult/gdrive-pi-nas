# Pi NAS observability

**Status:** Design agreed, not yet deployed (December 2026).

## Purpose

Introduce a small, independent observability service for the home infrastructure. It should help diagnose incidents across systems, detect genuine operational failures rather than every error message, and ultimately make infrastructure health accessible to an MCP client.

The motivating incident was an rclone Google Drive OAuth failure: systemd reported a running service, but the mounted filesystem was unusable and a streamer backup failed. A process being alive is not evidence that its service is working.

Keep three concerns distinct:

- **Log collection:** retain searchable evidence from services and devices.
- **Failure detection:** evaluate meaningful events and missing expected successes.
- **Functional health:** actively test whether services perform their intended function.

## Selected stack

| Component | Initial role |
|---|---|
| VictoriaLogs | Central structured log store and built-in web log explorer |
| Vector | Collect and forward systemd journal entries from the NAS and streamer |
| systemd | Manage both components as native services |
| Functional checks | Later: lightweight scripts and systemd timers |
| vmalert / notification delivery | Later: evaluate alerts and deliver independent notifications |
| VictoriaLogs MCP server | Later: read-only AI-assisted log investigation |

VictoriaLogs was selected over Grafana Loki, OpenObserve and systemd-journal-remote. OpenObserve offers attractive integrated dashboards, metrics, alerting and MCP functionality, but adds resource and access-control concerns. The NAS has only 2 GiB RAM and is primarily a storage and backup server. VictoriaLogs offers a focused log database, an HTTP query API (LogsQL), a built-in explorer, and an official read-only MCP implementation.

No Docker, Grafana, cloud service or Home Assistant dependency is required for the initial deployment. Home Assistant may eventually be a source of logs, **not** the notification layer.

## Phase 1: centralised logging

```mermaid
flowchart LR
    NJ[NAS systemd journal] --> NV[Vector on NAS]
    SJ[Streamer systemd journal] --> SV[Vector on streamer]
    NV --> VL[VictoriaLogs on NAS]
    SV --> VL
    VL --> UI[LAN log explorer]
```

### Deployment targets

| Item | Proposed setting |
|---|---|
| NAS | Raspberry Pi 5, Raspberry Pi OS, 2 GiB RAM, 1 TB NVMe data disk |
| Streamer | Raspberry Pi 4, Raspberry Pi OS |
| VictoriaLogs data | `/mnt/nasdata/victorialogs` (local SSD, not Google Drive) |
| Retention | 30 days initially |
| Disk budget | Initially target 5–10 GB; monitor actual usage, not a guaranteed cap |
| HTTP listener | Port 9428, restricted to trusted LAN clients |
| Vector inputs | systemd journal on each Pi; selected additional files if necessary |
| Vector delivery | Persistent journal checkpoints, bounded disk buffering and retry |
| Service configuration | Versioned, repeatable configuration and systemd units; secrets excluded |

Install a verified ARM64 release of each component and pin the versions once tested. Use dedicated service accounts with only necessary permissions. Vector needs access to the system journal, typically through the appropriate journal group. Confirm that the VictoriaLogs data directory is on the mounted SSD before creating it; the service must require that mount and must not write to the underlying boot filesystem if the SSD is absent.

The initial ingestion setup should retain the journal message, timestamp, hostname, systemd unit and priority where available. Normalise equivalent fields consistently across machines and use stable host/service identifiers. Choose low-cardinality stream fields; avoid using per-event values such as process IDs as stream identifiers.

Preserve informational events as well as failures, but review journal and application logs for credentials, OAuth tokens, sensitive payloads and excessively verbose or self-generated log loops before forwarding. Do not ingest raw raspiBackup debug files until their contents and redaction requirements have been reviewed. Keep Vector's backlog bounded so prolonged outages cannot fill the boot device.

### Initial acceptance criteria

- [ ] Record existing memory, CPU, swap and disk usage before installation.
- [ ] Confirm the selected VictoriaLogs and Vector versions run on the target ARM64 systems.
- [ ] Verify the NAS data path and mount dependency; test recovery after a normal reboot.
- [ ] Generate a harmless uniquely identifiable journal message on each Pi and find it in the log explorer with the correct host and timestamp.
- [ ] Query recent logs by host, service, priority and time range.
- [ ] Verify that temporarily interrupted delivery resumes from a bounded local buffer without losing the test events, within the configured limits.
- [ ] Check resource use at idle, during ingestion, during searches and during a normal backup/sync cycle. NAS responsiveness takes priority over observability.
- [ ] Verify retention, storage usage, and that ingestion and the query interface are inaccessible from untrusted networks.
- [ ] Add the tested installation and recovery commands, service definitions and Vector configuration to this repository.

## Phase 2: functional checks and alerting

Health checks should run with timeouts and publish structured outcomes including host, check name, status and duration. Do not rely exclusively on systemd's active state.

These are initial alert conditions, to be validated against actual schedules and normal runtime:

| Check | Proposed condition |
|---|---|
| raspiBackup on each Pi | Explicit backup failure or no successful weekly backup within 8 days |
| NAS backup sync to Google Drive | Explicit sync failure or no successful daily sync within 26 hours |
| Google Drive access | Bounded read/list operation against the intended remote fails |
| NAS archive mount | Read of a known small test file fails, even though the mount appears active |
| Streamer music NFS | Known file cannot be read within a timeout |
| NVMe | Capacity above 85%, hardware-health errors, or filesystem errors |
| Service stability | Repeated unexpected restarts |
| Log/check freshness | Expected heartbeat or health result absent beyond its tolerance |

Evaluate explicit failures and overdue successes separately. Test no-data scenarios, avoid alerting on every log at ERROR priority, and provide cooldowns and recovery notices. Do not send secrets or raw sensitive log contents in notifications.

Candidates for alerting include vmalert with appropriate notification routing (for example Alertmanager), email, ntfy or Pushover. The final notification mechanism is deliberately undecided; it must not depend on Home Assistant.

Hosting the central monitor on the NAS creates a blind spot if the NAS itself fails. Eventually run independent availability or heartbeat monitoring on another host or an external service. The monitor should not declare the infrastructure healthy simply because it receives no new errors.

## Phase 3: additional sources

- UniFi: forward syslog/CEF events to the collector, including loop protection, port changes and WAN interruptions.
- Home Assistant: collect integration, automation and unexpected restart errors.
- Loudness: collect application errors and ALSA/playback failures from the streamer journal when it is installed as a service.
- System metrics: consider CPU, memory, temperature, disk and network telemetry separately when needed, subject to the NAS's resource budget.

## Phase 4: cloud-accessible MCP (optional)

The official [VictoriaLogs MCP server](https://github.com/VictoriaMetrics/mcp-victorialogs) provides read-only log search, aggregation and field/stream discovery. It can be evaluated locally before considering cloud access.

Possible future route:

```mermaid
flowchart LR
    C[Cloud MCP client] --> S[ChatGPT Site proxy]
    S --> T[Authenticated HTTPS tunnel]
    T --> M[VictoriaLogs MCP server]
    M --> V[Private VictoriaLogs]
```

Tailscale Funnel is a candidate for HTTPS ingress without router port forwarding or a purchased domain. Funnel is a public endpoint, not private tailnet access. Do not expose VictoriaLogs directly. If using Funnel, expose only a separately authenticated, read-only MCP endpoint, restrict tools and query sizes/time ranges where practical, keep credentials in protected server-side configuration, and test unauthenticated rejection before enabling remote access. A ChatGPT Site could mediate access if compatible with the account and runtime; availability, costs and end-to-end compatibility must be rechecked at implementation time.

MCP is not required for initial deployment and should not be enabled until the local monitoring stack is reliable. Log storage remains local; remotely requested query results may leave the home network.

## References

- [VictoriaLogs documentation](https://docs.victoriametrics.com/victorialogs/)
- [VictoriaLogs releases](https://github.com/VictoriaMetrics/VictoriaLogs/releases)
- [Vector journald source](https://vector.dev/docs/reference/configuration/sources/journald/)
- [Vector documentation](https://vector.dev/docs/)
- [VictoriaLogs MCP server](https://github.com/VictoriaMetrics/mcp-victorialogs)
- [Tailscale Funnel](https://tailscale.com/kb/1223/funnel)
