# Pi NAS observability

**Status:** All four sources collecting (29 December 2026); Phase 1 deployment milestone reached, operational acceptance tests remain.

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
| Vector | Collect journals from NAS, streamer and HAOS |
| systemd | Manage both components as native services |
| Functional checks | Later: lightweight scripts and systemd timers |
| vmalert / notification delivery | Later: evaluate alerts and deliver independent notifications |
| VictoriaLogs MCP server | Later: read-only AI-assisted log investigation |

VictoriaLogs was selected over Grafana Loki, OpenObserve and systemd-journal-remote. OpenObserve offers attractive integrated dashboards, metrics, alerting and MCP functionality, but adds resource and access-control concerns. The NAS has only 2 GiB RAM and is primarily a storage and backup server. VictoriaLogs offers a focused log database, an HTTP query API (LogsQL), a built-in explorer, and an official read-only MCP implementation.

No Docker, Grafana, cloud service or Home Assistant dependency is required for the initial deployment. Home Assistant is a source of logs, **not** the notification layer.

## Phase 1: centralised logging

```mermaid
flowchart LR
    NJ[NAS systemd journal] --> NV[Vector on NAS]
    SJ[Streamer systemd journal] --> SV[Vector on streamer]
    NV --> VL[VictoriaLogs on NAS]
    SV --> VL
    HA[HAOS Vector add-on] --> VL
    U[UniFi SIEM syslog UDP 5514] --> VL
    UN[UniFi Netconsole UDP 5515] --> NV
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

- [x] Record existing NAS memory, CPU, swap and disk usage before installation.
- [ ] Confirm the selected VictoriaLogs and Vector versions run on the target ARM64 systems.
- [ ] Verify the NAS data path and mount dependency; test recovery after a normal reboot.
- [ ] Generate a harmless uniquely identifiable journal message on each Pi and find it in the log explorer with the correct host and timestamp.
- [ ] Query recent logs by host, service, priority and time range.
- [ ] Verify that temporarily interrupted delivery resumes from a bounded local buffer without losing the test events, within the configured limits.
- [ ] Check resource use at idle, during ingestion, during searches and during a normal backup/sync cycle. NAS responsiveness takes priority over observability.
- [ ] Verify retention, storage usage, and that ingestion and the query interface are inaccessible from untrusted networks.
- [x] Add tested NAS installation and recovery commands, service definitions and Vector configuration to this repository.

## NAS deployment record (29 December 2026)

Debian 13.8 (trixie), aarch64, VictoriaLogs v1.57.0 and Vector v0.64.0. Baseline RAM used 554 MiB, available 1.4 GiB; after initial ingestion 755 MiB used, 1.2 GiB available, swap unchanged at 28 MiB. Combined process RSS approximately 215 MiB (may include shared memory). NVMe 832 GiB available; initial database 5.2 MiB and Vector data 58 MiB.

### VictoriaLogs installation

Download the pinned official ARM64 archive, verify its published checksum where available, extract and install:

```bash
VERSION=v1.57.0
curl -fLO "https://github.com/VictoriaMetrics/VictoriaLogs/releases/download/${VERSION}/victoria-logs-linux-arm64-${VERSION}.tar.gz"
tar -xzf "victoria-logs-linux-arm64-${VERSION}.tar.gz"
sudo install -m 0755 victoria-logs-prod /usr/local/bin/victoria-logs
sudo useradd --system --no-create-home --shell /usr/sbin/nologin victorialogs
mountpoint -q /mnt/nasdata && sudo install -d -m 0750 -o victorialogs -g victorialogs /mnt/nasdata/victorialogs
```

Installed service at `/etc/systemd/system/victorialogs.service`:

```ini
[Unit]
Description=VictoriaLogs
After=network-online.target
Wants=network-online.target
RequiresMountsFor=/mnt/nasdata
ConditionPathIsMountPoint=/mnt/nasdata

[Service]
Type=simple
User=victorialogs
Group=victorialogs
ExecStart=/usr/local/bin/victoria-logs \
    -storageDataPath=/mnt/nasdata/victorialogs \
    -retentionPeriod=30d \
    -retention.maxDiskSpaceUsageBytes=10GiB \
    -memory.allowedBytes=256MiB \
    -httpListenAddr=0.0.0.0:9428 \
    -syslog.listenAddr.udp=:5514 \
    -syslog.useRemoteIP.udp=true \
    -syslog.streamFields.udp='["hostname","app_name"]'
Restart=on-failure
RestartSec=5
KillSignal=SIGINT
TimeoutStopSec=60
NoNewPrivileges=true
ProtectSystem=strict
ProtectHome=true
ReadWritePaths=/mnt/nasdata/victorialogs
PrivateTmp=true
UMask=0027

[Install]
WantedBy=multi-user.target
```

Run `sudo systemctl daemon-reload` and `sudo systemctl enable --now victorialogs`. The memory allowance is not a hard RSS limit; disk threshold is not a strict quota. HTTP is unauthenticated: restrict port 9428 to trusted LAN clients at the firewall, never forward it to the internet. Firewall isolation still needs verification. Explorer: `http://nas:9428/select/vmui/`.

### Vector installation

Use the official APT setup script (review before execution), install Vector, stop the default service, and grant journal access:

```bash
curl -fsSL --proto '=https' --proto-redir '=https' https://install.datadoghq.com/vector/setup.sh -o vector-setup.sh
bash vector-setup.sh
sudo apt-get install vector
sudo systemctl stop vector
sudo usermod -aG systemd-journal vector
mountpoint -q /mnt/nasdata && sudo install -d -m 0750 -o vector -g vector /mnt/nasdata/vector
```

Tested version 0.64.0; check installed version before reuse. Baseline `/etc/vector/vector.yaml` for journal collection (add the NAS-only Netconsole extension below):

```yaml
data_dir: /mnt/nasdata/vector

sources:
  system_journal:
    type: journald
    current_boot_only: true
    since_now: false
    exclude_units:
      - vector.service

transforms:
  normalize_journal:
    type: remap
    inputs:
      - system_journal
    source: |
      if exists(.PRIORITY) {
        priority = to_int(.PRIORITY) ?? -1
        level, err = to_syslog_level(priority)
        if err == null {
          .PRIORITY = upcase(level)
        }
      }

sinks:
  victorialogs:
    type: http
    inputs:
      - normalize_journal
    uri: "http://127.0.0.1:9428/insert/jsonline?_stream_fields=host&_msg_field=message&_time_field=timestamp"
    compression: gzip
    encoding:
      codec: json
    framing:
      method: newline_delimited
    healthcheck:
      enabled: false
    buffer:
      type: disk
      max_size: 536870912
      when_full: block
```

Drop-in `/etc/systemd/system/vector.service.d/storage.conf`:

```ini
[Unit]
RequiresMountsFor=/mnt/nasdata
ConditionPathIsMountPoint=/mnt/nasdata
After=victorialogs.service
```

Validate with `sudo -u vector vector validate /etc/vector/vector.yaml`, reload systemd and enable/start Vector. Preserve source/sink IDs and data directory across upgrades. Vector's own journal is excluded to prevent feedback; inspect it locally. Current-boot-only collection is intentional. The deprecated remap_priority option was replaced and INFO, WARNING and ERR mappings tested.

### Verification and recovery

```bash
systemctl is-active victorialogs vector
curl -fsS http://localhost:9428/health
logger -t observability-test "NAS ingestion test"
curl -fsS http://localhost:9428/select/logsql/query --data-urlencode 'query=_time:5m "NAS ingestion test"'
sudo journalctl -u vector -u victorialogs --since today --no-pager
curl -fsS http://localhost:9428/metrics | grep -Ei 'error|drop|discard' | grep -v '^#'
ps -C vector,victoria-logs -o pid,comm,rss,%mem,%cpu,etime
```

Confirmed manual JSON ingestion, journal ingestion, LAN explorer, zero VictoriaLogs error/drop counters at initial check, and recovery of 100 tagged test messages during a temporary database outage and during a graceful Vector restart with the database offline (operator-confirmed). For repeat testing, stop VictoriaLogs, generate 100 uniquely tagged messages with logger, wait 30 seconds, optionally restart Vector, start VictoriaLogs, wait for retries to drain, and query the tag with `| stats count() as received`. Always restore both services after testing. This does not establish crash/power-loss durability.

Known warning: Vector startup statvfs permission denied during partition enumeration. Direct checks as vector confirmed NVMe capacity and writable data directory; cause not established. No permission relaxation made. Connection retries and sustained failure messages during deliberate outages are expected. The unused nas-temps.timer was disabled after its routine lifecycle messages accounted for roughly 82% of the initial log sample.

Pending: reboot/missing-mount test, sustained load during backups, retention behaviour and firewall isolation. Streamer and UniFi deployed (see below); HAOS deployed (see below). UniFi event coverage and sustained volume remain to be assessed.

## Streamer deployment (29 December 2026)

Raspberry Pi 4, ARM64 Debian 13.7, 905 MiB RAM, 5.2 GiB free on local boot filesystem. Vector 0.64.0 installed using the same APT procedure as NAS. Confirmed DNS resolution and HTTP 200 from `http://nas:9428/health`.

Reuse the NAS baseline journal-only Vector YAML (omit the NAS-only Netconsole source, transform and sink input) except:
- `data_dir: /var/lib/vector` (local storage, independent of NFS).
- Sink URI: `http://nas:9428/insert/jsonline?_stream_fields=host&_msg_field=message&_time_field=timestamp`.
- Disk buffer `max_size: 314572800` (300 MiB). The original 256 MiB failed validation because Vector requires at least 268435488 bytes.
- No NAS-specific systemd mount drop-in.

Create the local directory with `sudo install -d -m 0750 -o vector -g vector /var/lib/vector`. Validate and enable with `sudo -u vector vector validate /etc/vector/vector.yaml && sudo systemctl enable --now vector`.

Both hosts confirmed in central log queries:
```bash
curl -fsS http://nas:9428/select/logsql/query --data-urlencode 'query=_time:15m | stats by (host) count() as logs'
```

| Resource | Baseline | Startup | After 3 minutes |
|---|---:|---:|---:|
| RAM used | 257 MiB | 296 MiB | 283 MiB |
| Available RAM | 648 MiB | 609 MiB | 622 MiB |
| Swap used | 0 MiB | 73 MiB | 68 MiB |
| Vector RSS | — | 112.6 MiB | 106.5 MiB |
| Vector lifetime average CPU | — | 3.9% | 1.1% |

Vector data initially 5.8 MiB. No startup errors or statvfs warning. Short vmstat sample showed 98–100% idle, no I/O wait or ongoing swap-out, minor swap-in. No tuning planned. Playback impact, reboot and remote outage recovery remain to be tested; full persistence test not repeated because the same buffering mechanism was tested on NAS.

HAOS log collection is documented below.

## UniFi deployment (29 December 2026)

### SIEM / syslog

UniFi Network forwards activity and device information directly to the NAS VictoriaLogs native UDP syslog listener on port 5514. Enable all available activity categories initially; leave the optional SIEM debug messages disabled to limit noise. Use the NAS IPv4 address or a hostname whose resolution on the sending device has been verified.

The VictoriaLogs systemd unit above contains the three additional syslog flags. After changing the unit, reload systemd and restart VictoriaLogs:

```bash
sudo systemctl daemon-reload
sudo systemctl restart victorialogs
sudo ss -lunp | grep 5514
logger --udp --server 127.0.0.1 --port 5514 \
  --rfc5424 --tag observability-test "Syslog ingestion test RFC5424"
sleep 3
curl -fsS http://localhost:9428/select/logsql/query \
  --data-urlencode 'query=_time:15m "Syslog ingestion test"'
```

Test confirmed RFC5424 ingestion, parsed hostname/app name, severity and remote IP. A test using the default logger format also succeeded with 127.0.0.1, whereas localhost did not; a likely explanation is IPv6 resolution against the observed IPv4 UDP listener (not independently verified). Actual UniFi events were then confirmed in the explorer. Exact CEF field extraction and coverage across all devices/event types have not yet been validated.

```logsql
_time:15m format:* remote_ip:* | stats by (remote_ip, hostname, app_name) count() as logs | sort by (logs) desc
```

### Optional Netconsole extension

Netconsole carries raw device kernel diagnostics independently of SIEM events. The NAS received kernel messages from a real UniFi device, including netpoll setup and console enablement. The payload is not ordinary RFC5424 syslog; use Vector's UDP socket source rather than the VictoriaLogs syslog parser. Configure UniFi Netconsole to send to the NAS on UDP port 5515.

Extend the existing NAS Vector YAML (merge into the existing sources, transforms and sink inputs; do not create duplicate YAML sections). The following describes the intended configuration; the final live YAML has not been captured verbatim.

```yaml
sources:
  unifi_netconsole:
    type: socket
    mode: udp
    address: "0.0.0.0:5515"
    host_key: remote_ip
    decoding:
      codec: bytes

transforms:
  normalize_netconsole:
    type: remap
    inputs:
      - unifi_netconsole
    source: |
      .message = strip_whitespace(string!(.message))
      .source = "unifi_netconsole"
      .host = string!(.remote_ip)

sinks:
  victorialogs:
    inputs:
      - normalize_journal
      - normalize_netconsole
    # Retain all other existing sink settings.
```

Retain the kernel message (including its own prefix and uptime timestamp) and use the receiver timestamp for event time. Do not infer severity from an unverified kernel prefix. The existing bounded NAS disk buffer is shared by both Vector inputs. No extra daemon is needed.

```bash
sudo -u vector vector validate /etc/vector/vector.yaml \
  && sudo systemctl restart vector
sudo ss -lunp | grep 5515
printf 'Netconsole ingestion test\n' > /dev/udp/127.0.0.1/5515
curl -fsS http://localhost:9428/select/logsql/query \
  --data-urlencode 'query=_time:15m source:unifi_netconsole | stats by (host) count() as logs | sort by (logs) desc'
```

Verified 13 Netconsole messages from a real device and one local test message. Keep SIEM debug off for now; review diagnostic volume and relevance before enabling additional verbosity. UDP is best-effort: neither a receiver disk buffer nor downstream retries can recover datagrams lost before receipt. Restrict UDP 5514/5515 to trusted local senders and HTTP 9428 to trusted LAN clients; firewall isolation remains unverified. Never expose these listeners directly to the Internet.

## HAOS deployment (29 December 2026)

Installed the [Thomas Wiebe Vector add-on](https://github.com/twiebe/hassos-addons), stable channel. Operator confirmed ingestion in VictoriaLogs. The built-in VictoriaLogs endpoint uses the NAS HTTP port 9428. A custom YAML override was proposed with journal source, self-container exclusion, stable host field, priority normalization and a 300 MiB disk buffer under /data. The final active configuration and whether the override was applied have not been confirmed; do not assume persistent buffering or self-log exclusion is active. Core, Supervisor and add-on coverage still needs verification. Successful automation runs and entity state changes are not necessarily present in diagnostic logs.

## Full deployment NAS performance baseline (29 December 2026, 20:25)

| Metric | Before deployment | NAS only | All sources |
|---|---:|---:|---:|
| RAM used | 554 MiB | 755 MiB | 872 MiB |
| Available RAM | 1.4 GiB | 1.2 GiB | 1.1 GiB |
| Swap used | 28 MiB | 28 MiB | 34 MiB |
| VictoriaLogs RSS | — | 127 MiB | 248 MiB |
| Vector RSS | — | 88 MiB | 90 MiB |
| VictoriaLogs lifetime average CPU | — | 0.1% | 0.4% |
| Vector lifetime average CPU | — | 2.1% | 0.1% |
| VictoriaLogs disk | — | 5.2 MiB | 30 MiB |
| Vector disk | — | 58 MiB | 58 MiB |

Load averages 0.00/0.00/0.00; vmstat ten-sample observation showed 99–100% CPU idle, zero swap-in/out and zero I/O wait. NVMe 832 GiB available, 11% used. Combined process RSS approximately 337 MiB (may double-count shared pages). systemd MemoryCurrent/MemoryPeak unavailable. VictoriaLogs had run about 61 minutes and Vector 38 minutes. This is an early idle snapshot, not a sustained load or retention test. No performance tuning recommended at present. Backup/sync load, reboot, retention and firewall tests remain open.

## Phase 2: analysis and alerting

After all four sources are collecting, establish common fields and severity conventions, reusable LogsQL queries and normal activity baselines. Evaluate vmalert with LogsQL and independent notification routing (e.g. Alertmanager); avoid installing additional services until resource usage is measured. Prioritise meaningful backup failures, loop protection, repeated authentication failures and service instability. No alerting, metrics stack, API polling or MCP deployed yet.

### Daily Google Drive export and LLM-assisted review (29 December 2026)

The selected approach is asynchronous analysis via Google Drive, rather than a public MCP endpoint. Keep original logs in VictoriaLogs; export aggregates and raw samples without diagnostic suppression. The operator confirmed enabling the daily timer.

Exporter v0.3: `/home/pi/observability-export.sh`, Bash with curl, jq and root-configured rclone via non-interactive sudo. Manual arguments (default 1h) include 1h, 24h and 7d; daily mode selects the previous Europe/London calendar day using a half-open UTC time interval. Manual reports overwrite `latest-report.txt`; daily reports use `daily/YYYY-MM-DD.txt` under the configured private Google Drive observability directory (set BASE to the desired remote path; personal folder name omitted from this public document). The local latest report is retained at `/home/pi/observability-report.txt` with mode 0600.

Report format: header with generation time, window, total events, grouped coverage and row counts; overview grouped by host/hostname, service/container/app and severity; up to 5,000 exact message patterns with counts and first/last timestamps; up to 50 recent raw events per observed source with original fields; end marker. Failed queries abort publication. Daily retention runs only after successful upload, deleting dated TXT reports older than seven completed calendar days within the dedicated daily directory. Manual exports do not rotate files. Raw logs may contain sensitive information; restrict Drive sharing.

Service `/etc/systemd/system/observability-export.service`:

```ini
[Unit]
Description=Daily infrastructure observability export
Wants=network-online.target
After=network-online.target victorialogs.service
Requires=victorialogs.service

[Service]
Type=oneshot
User=pi
Group=pi
Environment=HOME=/home/pi
Environment=TZ=Europe/London
ExecStart=/home/pi/observability-export.sh daily
TimeoutStartSec=30min
Nice=10
UMask=0077
```

Timer `/etc/systemd/system/observability-export.timer`:

```ini
[Unit]
Description=Daily infrastructure observability export timer

[Timer]
OnCalendar=*-*-* 00:15:00 Europe/London
Persistent=true
AccuracySec=1min

[Install]
WantedBy=timers.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl start observability-export.service
sudo journalctl -u observability-export.service -n 100 --no-pager
sudo systemctl enable --now observability-export.timer
systemctl list-timers --all | grep observability
```

Persistent timer catch-up does not reconstruct multiple missed days. Timer enabled per operator; actual v0.3 service output, full-day coverage, half-open query syntax and retention deletion have not been independently verified. The preceding v0.2 one-hour report was successfully retrieved through Drive: 1,611 events, 1,213 patterns, 100% grouped coverage, 313 raw samples across nine observed sources, approximately 580 KB. Full-day coverage may be lower with the current pattern cap. Raw sampling did not include CEF events, so their field extraction remains unresolved.

Initial investigations: obsolete Home Assistant Glances integrations for both Pis were removed after five connectivity errors in the one-hour report; verify absence in a subsequent non-overlapping window. Kitchen AP U6-Lite firmware 6.7.63 generated 124 bond0 interface-check errors in the same hour; SSH inspection confirmed no bond0 interface or configuration reference. The matching vendor release discussion reportedly identifies the message as safe to ignore; root cause and any relationship to loop protection are not established. Preserve these logs rather than suppressing them. Home Assistant journal ERR severity can also contain embedded INFO messages.

Next: manually invoked Infrastructure Review skill (daily, weekly and focused investigation modes), persistent known-issues knowledge outside rotating reports, and full-day export validation. No automated analytical briefing or external notification service deployed. Functional checks and optional MCP remain future work.

## Phase 3: functional checks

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

## Additional source details (phase 1, except metrics)

- UniFi: SIEM syslog and optional Netconsole deployed; evaluate event taxonomy, CEF fields, activity volume and coverage (including loop protection, port changes and WAN interruptions).
- Home Assistant OS: Vector add-on ingestion confirmed; verify journal coverage, final configuration and buffering.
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
