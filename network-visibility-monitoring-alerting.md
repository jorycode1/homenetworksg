# Network Visibility, Monitoring & Alerting

Companion to the infrastructure design — covers real-time traffic visibility per VLAN, top-talker views, WAN/DNS health alerting (email + Slack/Discord), and API-based status queries.

---

## 1. Real-Time Traffic & Top Talkers

### 1.1 Built into OPNsense already (no extra install)

- **Diagnostics → pfTop**: live, `top`-style view of active states, sortable by bandwidth — the fastest way to answer "what's eating bandwidth right now." Filter by interface to see just one VLAN.
- **Interfaces → Overview / Lobby dashboard widgets**: live throughput graphs per interface (i.e., per VLAN, since each VLAN is its own OPNsense interface in this design).
- **Reporting → Health (RRD Graphs)**: historical per-interface throughput, states, packet loss — good for "what happened overnight."

### 1.2 Install the Netflow (Insight) plugin — the real answer to "traffic flow per VLAN"

1. System → Firmware → Plugins → install **os-netflow**.
2. Reporting → Settings → enable the local Netflow collector, capture on **all 6 VLAN interfaces**.
3. Reporting → Insight: gives top talkers, top conversations, and protocol breakdowns — filterable by interface, so switching the filter to `IOT_CAM` or `TRUSTED` shows that VLAN's traffic in isolation. This is native to OPNsense, no external server required, and directly satisfies "clearly see traffic flow from each VLAN segment."

### 1.3 UniFi side (already available, complements OPNsense)

- UniFi Network app → each network/VLAN → **Insights** tab: per-client traffic, top applications (DPI), historical bandwidth per SSID/VLAN — useful for the wireless side specifically (which device is chewing Wi-Fi airtime, not just IP traffic).

### 1.4 Optional — deeper, "modern observability stack" option

If you want dashboards rather than point-in-time views:

- **unpoller** (aka `unifi-poller`): open-source Prometheus/InfluxDB exporter for the UniFi controller — exposes per-VLAN client counts, per-AP throughput, RSSI, and switch port stats as time-series metrics. Run as a small Docker container on the NAS, pointed at your UniFi controller.
- **os-telegraf** (OPNsense plugin): exports OPNsense metrics (interface throughput, states, gateway RTT) to InfluxDB or Prometheus.
- **Grafana**: single dashboard combining unpoller + os-telegraf + Pi-hole metrics (via the community `pihole-exporter`), with one panel per VLAN. This is the "modern network visibility" stack in the fullest sense — worth it if you want history and trend lines rather than just live snapshots; overkill if pfTop + Insight already answers your day-to-day questions.
- **ntopng** (alternative to Grafana for this specific purpose): ingest the same Netflow stream from OPNsense into ntopng (Docker on the NAS) for a purpose-built top-talkers/flows UI — arguably nicer for "who's talking to whom right now" than Grafana, which is better for trends over time. Either is optional since 1.2 already covers the core ask natively.

**Recommendation:** start with 1.1–1.3 (all free, already available, zero extra containers). Add unpoller + Grafana later only if you find yourself wanting historical trend graphs rather than live snapshots.

---

## 2. Alerting: Internet (WAN) Down or DNS Failing

### 2.1 Recommended core: Uptime Kuma (self-hosted, on the NAS)

[Uptime Kuma](https://github.com/louislam/uptime-kuma) is a lightweight, self-hosted uptime monitor with native Email, Slack, and Discord notification support built in — no scripting required. Run it as a Docker container on the Synology NAS (Container Manager → create container from `louislam/uptime-kuma` image).

Set up these monitors:

| Monitor | Type | Target | What it catches |
|---|---|---|---|
| WAN reachability | TCP Ping or HTTP(s) | e.g. `1.1.1.1` or a stable HTTPS endpoint | Internet down |
| Unbound health | DNS Monitor | Resolver = OPNsense's IP (10.10.10.1), resolve a known hostname (e.g. `cloudflare.com`) | Unbound not answering queries |
| Pi-hole health | DNS Monitor | Resolver = Pi-hole's IP (10.10.10.5), resolve the same hostname | Pi-hole not answering / crashed |
| Pi-hole web admin | HTTP(s) | Pi-hole admin UI URL | Pi-hole service itself down even if DNS somehow still resolves |
| Gateway (OPNsense) | TCP Ping | 10.10.10.1 | Firewall itself unreachable |

Each monitor gets its own notification profile — attach **Email** (SMTP) and **Slack/Discord webhook** to all of them, or route WAN-down to all channels and DNS-only issues to just Slack/Discord if you want email reserved for the more critical WAN outage.

Uptime Kuma also gives you a **status page** (private or public URL) you can bookmark for an at-a-glance view without opening Slack.

### 2.2 Native OPNsense alerting (complementary, catches things at the firewall level)

- **System → Settings → Notifications**: OPNsense has built-in SMTP email alerting for system events (gateway state changes, cron failures, etc.) — configure this as a second, independent layer so you're not solely dependent on the NAS/Docker stack being up.
- **Gateway monitoring (dpinger)** already runs by default and flags gateway up/down on the Dashboard; you can hook a script into `/usr/local/etc/rc.syshook.d/monitor/` that fires whenever the gateway alarm state changes, to post directly to a Slack/Discord webhook:

```bash
#!/bin/sh
# /usr/local/etc/rc.syshook.d/monitor/10-notify-slack.sh
WEBHOOK_URL="https://hooks.slack.com/services/XXX/YYY/ZZZ"
curl -s -X POST -H 'Content-type: application/json' \
  --data "{\"text\":\"⚠️ OPNsense gateway state changed: $1 $2\"}" \
  "$WEBHOOK_URL"
```
(Discord webhooks accept the same JSON `{"content": "..."}` shape — just swap the field name and URL.)

This gives you alerting that survives even if the NAS/Docker host running Uptime Kuma is itself the thing that's down — a real scenario worth covering since your NAS hosts the UniFi controller too.

### 2.3 Optional: os-monit plugin

`os-monit` (OPNsense plugin) can watch individual services (`unbound`, `dhcpd`, etc.) and restart or alert on failure, with email built in and a custom "exec" action for a Slack/Discord curl call similar to above. Redundant with 2.1/2.2 for most home setups — worth adding only if you want service-level (not just reachability-level) monitoring of Unbound specifically.

---

## 3. Answering Questions via Slack/Discord/Email (API Queries)

**Short answer: yes, but it needs a small bridge — Slack/Discord/email don't call APIs on their own, something has to sit in between.** Here's the realistic, low-effort way to do it:

### 3.1 What data is available, and from where

| Data | Source API |
|---|---|
| WAN/gateway status | OPNsense REST API — `/api/routes/gateway/status` |
| Interface stats | OPNsense REST API — `/api/diagnostics/interface/getInterfaceNamesModel`, `/api/diagnostics/interface/getInterfaceStatistics` |
| DNS/query stats | Pi-hole API (v6+ has a proper authenticated REST API) — query counts, blocked counts, top clients |
| Active device count (overall + per VLAN) | UniFi Network API (`/proxy/network/api/s/default/stat/sta` for active clients, filterable by network/VLAN) — or unpoller if you've already deployed it, since it re-exposes the same data as clean metrics |

OPNsense's API requires an API key/secret (System → Access → Users → generate API key) — treat it like a credential.

### 3.2 The bridge: a small bot, not native to Slack/Discord

The practical way to get "ask a question, get live status back" is a lightweight always-on script that:

1. Listens for a Slack **slash command** (e.g. `/netstatus`) or a Discord **bot command**, and
2. On trigger, calls the three APIs above, and
3. Replies with a formatted summary (WAN up/down + latency, Pi-hole queries blocked today, active clients per VLAN).

The most approachable way to build this without writing much code:

- **Node-RED** (Docker container on the NAS) — has ready-made nodes for HTTP requests, Slack, and Discord, wired together visually with a scheduler or webhook trigger node. This is genuinely low-code and a good fit for a home setup.
- Alternatively a ~50-line Python script (Flask + `slack-bolt` or `discord.py`) if you're comfortable with that — more flexible, marginally more effort.

I can draft the actual Node-RED flow or Python script for this if you want to go ahead with it — happy to build either as a next step.

### 3.3 Email

Two-way "email in, status out" isn't really a thing without a mail-parsing bot watching an inbox, which is more moving parts than it's worth for a home setup. What *is* easy and worth doing: a **scheduled outbound email report** — either Uptime Kuma's own reporting, or a small cron job on the NAS that queries the same three APIs on a schedule (e.g. daily at 8am) and emails you a summary. That covers "get a status update via email" even though true on-demand email queries don't.

---

## 4. Summary

| Need | Tool | Effort |
|---|---|---|
| Live top talkers, per-VLAN traffic | OPNsense pfTop + Netflow/Insight plugin | Low (built-in, one plugin install) |
| Per-client wireless insight | UniFi Network app Insights tab | None (already there) |
| WAN down / DNS down alerting, Email+Slack+Discord | Uptime Kuma (Docker on NAS) | Low-medium (one container, a few monitors) |
| Alerting resilient even if NAS is down | OPNsense native SMTP notifications + gateway syshook script | Low |
| On-demand status via Slack/Discord command | Small bot (Node-RED recommended) calling OPNsense + Pi-hole + UniFi APIs | Medium (one-time build) |
| Scheduled status via email | Cron script or Uptime Kuma reporting | Low |
| Historical trend dashboards (optional) | unpoller + os-telegraf + Grafana | Medium-high, optional |
