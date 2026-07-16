# Home Network Infrastructure Design
**Devices:** OPNsense (Protectli VP4630 FW4B) · UniFi USW Enterprise 8 PoE · UniFi U7 Pro AP · Synology NAS (UniFi OS controller + storage) · Raspberry Pi (Pi-hole) · UniFi OS 10.4.57

---

## 1. Design Principles

- **Default-deny inter-VLAN routing.** Every VLAN can reach the internet by default; nothing can reach another VLAN unless explicitly allowed.
- **Micro-segmentation by trust tier and device class**, not just "IoT vs trusted." Cameras, voice assistants, and dumb appliances get different blast radii.
- **Two broadcast SSIDs only** (as you asked), with per-device VLAN assignment inside the IoT SSID done via PPSK / MAC override rather than adding more SSIDs.
- **Management plane isolated** from both user traffic and IoT — the switch, AP, and controller live on their own VLAN, separate even from your NAS's file-sharing VLAN.
- **DNS filtering enforced, not optional** — IoT devices are DNS-hijacked to Pi-hole so they can't bypass filtering with hardcoded resolvers.

---

## 2. VLAN List

| VLAN ID | Name | Subnet | Purpose |
|---|---|---|---|
| 1 | Native (unused) | — | Disable/don't use for any traffic — dead-end native VLAN on trunks as a hardening measure |
| 10 | MGMT | 10.10.10.0/24 | Switch, AP, OPNsense LAN mgmt IP, UniFi controller adoption traffic, Pi-hole |
| 15 | SERVERS | 10.10.15.0/24 | Synology NAS (file/photo storage, Surveillance Station) |
| 20 | TRUSTED | 10.10.20.0/24 | Mobile devices, laptops, iPad, TV |
| 30 | IOT-GEN | 10.10.30.0/24 | Fridge, dryer, smart plugs (general low-risk IoT) |
| 40 | IOT-CAM | 10.10.40.0/24 | Cameras |
| 50 | IOT-VOICE | 10.10.50.0/24 | Smart speakers |
| 66 | GUEST (optional) | 10.10.66.0/24 | Future guest Wi-Fi, internet-only |

Why split IoT into three instead of one "IoT" VLAN: a camera compromise shouldn't give an attacker a launchpad to your smart plugs, and a compromised plug/fridge shouldn't be able to sniff/tamper with camera streams. This is the actual micro-segmentation ask — one flat IoT VLAN is segmentation from your trusted LAN, but not from itself.

---

## 3. SSID Plan

| SSID | Broadcast on | Default VLAN | Assignment method | Encryption |
|---|---|---|---|---|
| `SG` | 2.4/5/6 GHz | VLAN 20 | Static SSID→VLAN | WPA3-Personal (or WPA2/WPA3 transition if you have older client devices) |
| `SGNoT` | 2.4/5 GHz only (disable 6 GHz on this SSID) | VLAN 30 (fallback) | PPSK per device class | WPA2/WPA3 transition (many IoT radios don't support WPA3 at all) |

**PPSK mapping under `SGNoT`** (configured in UniFi Network → Wi-Fi → PPSK, no RADIUS server needed):

- Password A → VLAN 30 (fridge, dryer, plugs)
- Password B → VLAN 40 (cameras)
- Password C → VLAN 50 (speakers)

This gives you one SSID for all IoT gear, but each device class still lands on its own VLAN. If a device's Wi-Fi radio doesn't support 6 GHz you're fine; if you ever add a 6 GHz-capable IoT device, use MAC-based VLAN override instead of PPSK for that one, since PPSK isn't available on 6 GHz per Ubiquiti's own documentation.

---

## 4. IP Addressing & DHCP Scopes

| VLAN | Gateway | DHCP Range | Lease Time | DNS Handed Out |
|---|---|---|---|---|
| MGMT (10) | 10.10.10.1 | 10.10.10.100–199 | 24h | 10.10.10.5 (Pi-hole) |
| SERVERS (15) | 10.10.15.1 | none — static only | — | 10.10.10.5 |
| TRUSTED (20) | 10.10.20.1 | 10.10.20.100–250 | 24h | 10.10.10.5 |
| IOT-GEN (30) | 10.10.30.1 | 10.10.30.100–250 | 1h (short — IoT devices churn addresses) | 10.10.10.5 |
| IOT-CAM (40) | 10.10.40.1 | 10.10.40.10–50 (use static DHCP reservations per camera) | — | 10.10.10.5 |
| IOT-VOICE (50) | 10.10.50.1 | 10.10.50.100–200 | 12h | 10.10.10.5 |

Static reservations to set: NAS (10.10.15.10), Pi-hole (10.10.10.5), AP (10.10.10.6), each camera (fixed IPs make Surveillance Station and firewall rules much cleaner).

---

## 5. Switch Configuration (USW Enterprise 8 PoE)

| Port | Connects to | Port Profile | Native VLAN | Tagged VLANs |
|---|---|---|---|---|
| 1 | OPNsense LAN interface | Trunk | 10 (mgmt) | 15, 20, 30, 40, 50 |
| 2 | U7 Pro AP (PoE) | Trunk | 10 (mgmt) | 20, 30, 40, 50 |
| 3 | Synology NAS | Access | 15 | — |
| 4 | Raspberry Pi (Pi-hole) | Access | 10 | — |
| 5–7 | Wired trusted devices (desktop, wired TV, console) | Access | 20 | — |
| 8 / SFP+ | Spare / future 10G uplink | — | — | — |

The AP port must carry the mgmt VLAN untagged (so the AP itself stays manageable) plus every VLAN that has an SSID mapped to it, tagged. The OPNsense port needs every VLAN tagged since routing/firewalling for all of them happens there.

---

## 6. OPNsense Interfaces

Create one VLAN sub-interface per VLAN ID on the physical LAN port connected to switch port 1, then assign each as its own OPNsense interface (MGMT, SERVERS, TRUSTED, IOT_GEN, IOT_CAM, IOT_VOICE). Each gets its own firewall rule tab — this is what makes default-deny-between-VLANs enforceable.

---

## 7. Firewall Rules — East/West (Inter-VLAN) & Egress

General rule ordering per interface: specific allows first, then a final "block all other RFC1918" catch-all, then allow-internet as the last rule. Below, "LAN ranges" = 10.10.0.0/16.

### MGMT (10)
1. Allow MGMT → SERVERS 10.10.15.10 (UniFi controller access, if hosted on NAS)
2. Allow MGMT ↔ AP/switch management protocols (already same subnet)
3. Block MGMT → any other LAN range
4. Allow MGMT → WAN (needed for UniFi cloud check-in, firmware, NTP)

### SERVERS (15) — NAS
1. Allow TRUSTED → SERVERS: TCP 445 (SMB), 5000/5001 (DSM), 5000-range for apps you use
2. Allow IOT-CAM → SERVERS: TCP 5000/5001 or the specific Surveillance Station listening port only (nothing else)
3. Block SERVERS → TRUSTED/IOT-* (NAS shouldn't initiate connections into client VLANs)
4. Allow SERVERS → WAN: DSM updates, package updates (or restrict via alias to Synology's update domains if you want to lock it down further)
5. Block SERVERS → MGMT except responses to established sessions

### TRUSTED (20)
1. Allow TRUSTED → SERVERS (per above)
2. Allow TRUSTED → IOT-VOICE: UDP 5353 (mDNS), TCP 8009/8443 (Chromecast/casting), TCP 1400 (Sonos-style control) — only what's needed for casting/control, not full access
3. Allow TRUSTED → IOT-GEN: only if you run local-control apps (e.g., local Tuya/Matter control) on specific ports; otherwise leave blocked and control IoT via manufacturer cloud apps
4. Block TRUSTED → IOT-CAM (view cameras via NAS Surveillance Station instead, not directly)
5. Allow TRUSTED → DNS (Pi-hole) TCP/UDP 53
6. Allow TRUSTED → WAN

### IOT-GEN (30) — fridge, dryer, plugs
1. Block IOT-GEN → any LAN range (10.10.0.0/16)
2. Force DNS: allow IOT-GEN → 10.10.10.5:53 only; **block** IOT-GEN → any other host on ports 53/853/443-to-known-DoH-providers (prevents devices bypassing Pi-hole with hardcoded DNS)
3. Allow IOT-GEN → WAN (80/443 mainly)
4. Block IOT-GEN → WAN on SMB/NetBIOS/UPnP ports outbound

### IOT-CAM (40) — cameras
1. Allow IOT-CAM → SERVERS: Surveillance Station ingest port only
2. Block IOT-CAM → all other LAN ranges
3. Force DNS same as above
4. If your cameras don't strictly need cloud/remote-view features, **block IOT-CAM → WAN entirely** and rely on local NVR (Surveillance Station) only — this is the single biggest security win for cameras, since consumer cams frequently phone home to third-party clouds
5. If you do need cloud features (remote viewing from your camera vendor's app), allow WAN 443 only, and consider an egress alias limited to the vendor's known domains via a DNS-based alias

### IOT-VOICE (50) — smart speakers
1. Allow IOT-VOICE ← TRUSTED for casting (mirrors rule above)
2. Block IOT-VOICE → SERVERS, IOT-GEN, IOT-CAM, MGMT
3. Force DNS same as above
4. Allow IOT-VOICE → WAN (fully cloud-dependent devices, need broad internet access)

### Cross-VLAN multicast (mDNS/UPnP) for casting
Enable UniFi's built-in mDNS gateway/reflector (Settings → Networks → advanced, or "Multicast DNS") scoped only between TRUSTED and IOT-VOICE (and TRUSTED and IOT-CAM if you want Chromecast-style camera widgets on trusted devices). Don't reflect mDNS to IOT-GEN — nothing there needs it.

---

## 8. DNS Architecture: Unbound + Pi-hole

```
Client (any VLAN)
   │  DHCP-assigned DNS = 10.10.10.5 (Pi-hole)
   ▼
Pi-hole (Raspberry Pi, VLAN 10)
   │  blocks ads/trackers, logs queries
   │  upstream DNS = 10.10.10.1 (OPNsense Unbound), port 53 only
   ▼
Unbound (OPNsense, built-in)
   │  full recursive resolution, DNSSEC validation
   │  forwards to DoT upstream (e.g., Quad9 9.9.9.9@853, or Cloudflare 1.1.1.1@853)
   ▼
Internet root/TLD/authoritative servers
```

- **Pi-hole is what every client actually queries** — this is where ad/tracker blocklists and per-device query logs live.
- **Unbound is Pi-hole's only upstream** — this keeps DNSSEC validation and recursive resolution in your own network rather than trusting a single public resolver's answers, and lets you use DNS-over-TLS to the outside world so your ISP can't see plaintext DNS queries leaving your network.
- Configure Unbound (OPNsense → Services → Unbound DNS → General) with DNSSEC enabled and a forwarding entry to your chosen DoT provider; leave "Register DHCP leases" off since Pi-hole is the client-facing resolver, not Unbound directly.
- **DNS enforcement on IoT VLANs**: add an OPNsense NAT "Port Forward" rule redirecting any outbound TCP/UDP 53 from IOT-GEN/IOT-CAM/IOT-VOICE that isn't already destined for 10.10.10.5 to 10.10.10.5:53. This closes the loophole where an IoT device ignores DHCP-assigned DNS and hardcodes 8.8.8.8 to dodge your filtering.

---

## 9. NAS & Pi-hole Placement Notes

- NAS sits in **SERVERS (15)**, not MGMT — even though it hosts the UniFi controller, keep the controller's *management* function conceptually separate from its role as a file/photo/surveillance server. The controller only needs L3 reachability to MGMT (which routing provides), not L2 co-location.
- Pi-hole sits in **MGMT (10)** since it's core infrastructure every VLAN depends on — treat it with the same protection as the switch/AP/controller.

---

## 10. On NordVPN for IoT

**Recommendation: don't route IoT traffic through NordVPN.**

- A commercial VPN reroutes *where* your traffic exits to the internet — it does nothing to stop an IoT device from talking to its manufacturer's cloud, which is the actual privacy exposure with IoT (the device's own vendor, not your ISP, is typically the bigger data collector).
- It adds a single point of failure: if the tunnel drops, either traffic leaks over the raw WAN (unless you build a strict kill-switch, which then takes your whole smart home offline) or nothing works.
- Camera streaming and speaker responsiveness are latency-sensitive; tunneling through a VPN provider adds jitter and occasional breakage from geolocation-based cloud services.
- The protections that actually matter for IoT — blocking east-west traffic, blocking WAN entirely for cameras that don't need it, forcing DNS through Pi-hole, per-class VLANs — are already built into the design above and don't have these downsides.

If your actual goal is **hiding your home IP/ISP-level tracking for your own trusted browsing** (not IoT), that's a better fit for a WireGuard tunnel from OPNsense to NordVPN, policy-routed just for the TRUSTED VLAN's egress — leaving IoT devices on direct WAN so they stay fast and reliable, but still tightly firewalled as designed above.

---

## 11. Trunk Configuration Walkthrough: OPNsense → Switch → AP

**Step 1 — OPNsense (create the VLAN sub-interfaces on the switch-facing NIC)**

1. Identify the physical NIC connected to switch port 1 (e.g. `igc1`).
2. Interfaces → Other Types → VLAN → New: create one VLAN sub-interface on `igc1` for each VLAN ID — `igc1_vlan10`, `igc1_vlan15`, `igc1_vlan20`, `igc1_vlan30`, `igc1_vlan40`, `igc1_vlan50`.
3. Interfaces → Assignments: assign each VLAN sub-interface as a new OPNsense interface — name them `MGMT`, `SERVERS`, `TRUSTED`, `IOT_GEN`, `IOT_CAM`, `IOT_VOICE`.
4. For each, enable the interface and set a static IPv4: `MGMT = 10.10.10.1/24`, `SERVERS = 10.10.15.1/24`, `TRUSTED = 10.10.20.1/24`, `IOT_GEN = 10.10.30.1/24`, `IOT_CAM = 10.10.40.1/24`, `IOT_VOICE = 10.10.50.1/24`.
5. This makes the physical port to the switch a trunk — all 6 VLAN IDs are now tagged on the wire out of `igc1`.

**Step 2 — Switch port 1 (OPNsense uplink)**

- UniFi Network → Devices → USW Enterprise 8 PoE → Port 1 → Profile: choose **All** (trunk, allow all VLANs) or **Custom** and explicitly tick 10, 15, 20, 30, 40, 50.
- Native/Untagged VLAN: set to **10 (MGMT)** so it lines up with `igc1_vlan10` above.

**Step 3 — Switch port 2 (AP uplink)**

- Create a custom port profile, e.g. **"AP-Trunk"**: Native VLAN = **10 (MGMT)**, Tagged VLANs = **20, 30, 40, 50** (no need to tag 15/SERVERS here — the AP has no reason to see NAS traffic).
- Apply this profile to port 2. Confirm PoE is enabled on the port (PoE+ is enough for the U7 Pro).

**Step 4 — AP configuration**

- Once adopted, the AP takes its management IP untagged on VLAN 10 (visible in UniFi Network → Devices → AP → Overview).
- Settings → WiFi → edit `SG`: set **Network = TRUSTED**.
- Settings → WiFi → edit `SGNoT`: set **Network = IOT_GEN** (this becomes the fallback/default VLAN for anyone who connects without an MPSK-specific entry).

**Step 5 — Validate**

- Connect a laptop to `SG` → confirm it gets a `10.10.20.x` lease.
- Connect a test device to `SGNoT` using the default password → confirm `10.10.30.x`.
- Connect a device using the "Cameras" MPSK key (see next section) → confirm `10.10.40.x`.

---

## 12. UniFi Multi-PSK (PPSK) Walkthrough for `SGNoT`

UniFi calls this feature **Multi-PSK (MPSK)** in the Network app — same concept as PPSK, no RADIUS server required, available natively on UniFi OS 10.4.57.

1. **UniFi Network app → Settings → WiFi → `SGNoT` → edit.**
2. Under **Network**, confirm it's set to **IOT_GEN (VLAN 30)** — this is the default for any client that doesn't match an MPSK entry.
3. Scroll to **Advanced → Multi-PSK** and enable it.
4. Add entries, one per device class:

| Entry Name | Pre-shared Key | VLAN Override |
|---|---|---|
| General-IoT | (strong 16+ char passphrase) | 30 (IOT_GEN) |
| Cameras | (different strong passphrase) | 40 (IOT_CAM) |
| Voice-Assistants | (different strong passphrase) | 50 (IOT_VOICE) |

5. Save. Each physical device joins `SGNoT` using the passphrase matching its class — the fridge and dryer use the "General-IoT" key, cameras use "Cameras," speakers use "Voice-Assistants." The AP places each on the correct VLAN automatically based on which key was used.
6. **6 GHz caveat:** MPSK doesn't apply on the 6 GHz band. Since `SGNoT` is already configured to broadcast only on 2.4/5 GHz (Section 3), this isn't an issue. If you ever add a 6 GHz-capable IoT device, use **MAC-based VLAN override** (Settings → WiFi → Advanced → VLAN assignment by MAC) for that specific device instead of MPSK.
7. Use a password manager or a shared note to track which passphrase maps to which VLAN — MPSK entries aren't self-documenting once you have several.

---

## 13. OPNsense Aliases & Firewall Rule Reference

### 13.1 Aliases (Firewall → Aliases → Add)

| Alias Name | Type | Content | Used For |
|---|---|---|---|
| `NET_MGMT` | Network(s) | 10.10.10.0/24 | Management VLAN rules |
| `NET_SERVERS` | Network(s) | 10.10.15.0/24 | NAS VLAN rules |
| `NET_TRUSTED` | Network(s) | 10.10.20.0/24 | Trusted VLAN rules |
| `NET_IOT_GEN` | Network(s) | 10.10.30.0/24 | IoT general rules |
| `NET_IOT_CAM` | Network(s) | 10.10.40.0/24 | Camera VLAN rules |
| `NET_IOT_VOICE` | Network(s) | 10.10.50.0/24 | Voice-assistant VLAN rules |
| `HOST_PIHOLE` | Host(s) | 10.10.10.5 | DNS-enforcement rules |
| `HOST_NAS` | Host(s) | 10.10.15.10 | NAS-specific rules |
| `GRP_ALL_LAN` | Network Group | NET_MGMT, NET_SERVERS, NET_TRUSTED, NET_IOT_GEN, NET_IOT_CAM, NET_IOT_VOICE | Catch-all "block to any internal VLAN" rules |
| `PORT_SURVSTATION` | Port(s) | (your Surveillance Station port, e.g. 5001) | Camera → NAS ingest rule |
| `PORT_CASTING` | Port(s) | 5353, 8008, 8009, 8443, 1400 | mDNS/Chromecast/Sonos casting from TRUSTED |
| `PUBLIC_DNS_EVADERS` | Host(s) | 8.8.8.8, 8.8.4.4, 1.1.1.1, 1.0.0.1, 9.9.9.9, 208.67.222.222, 208.67.220.220 | Block list of common public resolvers, used in DNS-enforcement block rule |

### 13.2 Rule Syntax (per-interface tab, in the order they should appear — first match wins in pf)

Format below mirrors the OPNsense Firewall → Rules → *Interface* form fields directly, so you can transcribe each row straight into the GUI.

**Interface: MGMT**
```
1. Pass   IPv4   TCP   Source: NET_MGMT        Dest: HOST_NAS        Port: 5000,5001   "MGMT -> UniFi controller on NAS"
2. Block  IPv4   *     Source: NET_MGMT        Dest: GRP_ALL_LAN     Port: *            "Block MGMT to other LANs"
3. Pass   IPv4   *     Source: NET_MGMT        Dest: any (WAN)       Port: *            "MGMT -> Internet (NTP/firmware/cloud)"
```

**Interface: SERVERS**
```
1. Pass   IPv4   TCP   Source: NET_TRUSTED     Dest: HOST_NAS   Port: 445,5000,5001   "Trusted -> NAS file/DSM access"
2. Pass   IPv4   TCP   Source: NET_IOT_CAM     Dest: HOST_NAS   Port: PORT_SURVSTATION "Cameras -> NAS ingest only"
3. Block  IPv4   *     Source: NET_SERVERS     Dest: NET_TRUSTED,NET_IOT_GEN,NET_IOT_CAM,NET_IOT_VOICE  Port: *  "NAS cannot initiate to client VLANs"
4. Pass   IPv4   *     Source: NET_SERVERS     Dest: any (WAN)  Port: 443,80          "NAS -> Internet for updates"
```

**Interface: TRUSTED**
```
1. Pass   IPv4   TCP/UDP  Source: NET_TRUSTED  Dest: HOST_NAS         Port: 445,5000,5001   "Trusted -> NAS"
2. Pass   IPv4   UDP/TCP  Source: NET_TRUSTED  Dest: NET_IOT_VOICE    Port: PORT_CASTING    "Trusted -> Speakers (casting only)"
3. Block  IPv4   *        Source: NET_TRUSTED  Dest: NET_IOT_CAM      Port: *               "Block direct camera access (use NAS viewer instead)"
4. Pass   IPv4   UDP/TCP  Source: NET_TRUSTED  Dest: HOST_PIHOLE      Port: 53              "Trusted -> DNS"
5. Pass   IPv4   *        Source: NET_TRUSTED  Dest: any (WAN)        Port: *               "Trusted -> Internet"
```

**Interface: IOT_GEN**
```
1. Block  IPv4   *        Source: NET_IOT_GEN  Dest: GRP_ALL_LAN            Port: *   "No east-west from general IoT"
2. Pass   IPv4   UDP/TCP  Source: NET_IOT_GEN  Dest: HOST_PIHOLE            Port: 53  "Allow DNS to Pi-hole only"
3. Block  IPv4   *        Source: NET_IOT_GEN  Dest: PUBLIC_DNS_EVADERS     Port: 53,853  "Block hardcoded/DoT DNS evasion"
4. Pass   IPv4   TCP      Source: NET_IOT_GEN  Dest: any (WAN)              Port: 80,443  "General IoT -> Internet, web ports only"
```
*(Optional stricter variant: replace rule 4 with a NAT port-forward that redirects any outbound :53 not addressed to HOST_PIHOLE back to HOST_PIHOLE — this is a belt-and-suspenders enforcement in addition to rule 3's block, described in 13.3.)*

**Interface: IOT_CAM**
```
1. Pass   IPv4   TCP   Source: NET_IOT_CAM   Dest: HOST_NAS   Port: PORT_SURVSTATION   "Cameras -> NAS ingest"
2. Block  IPv4   *     Source: NET_IOT_CAM   Dest: GRP_ALL_LAN                Port: *  "No east-west from cameras"
3. Pass   IPv4   UDP   Source: NET_IOT_CAM   Dest: HOST_PIHOLE                Port: 53 "DNS to Pi-hole only"
4. Block  IPv4   *     Source: NET_IOT_CAM   Dest: any (WAN)                  Port: *  "Block WAN — local recording only (remove/replace with allow 443 if you need vendor cloud features)"
```

**Interface: IOT_VOICE**
```
1. Pass   IPv4   *     Source: NET_IOT_VOICE  Dest: NET_TRUSTED  Port: PORT_CASTING   "Allow return casting traffic (paired with the TRUSTED rule)"
2. Block  IPv4   *     Source: NET_IOT_VOICE  Dest: GRP_ALL_LAN  Port: *              "No east-west otherwise"
3. Pass   IPv4   UDP   Source: NET_IOT_VOICE  Dest: HOST_PIHOLE  Port: 53             "DNS to Pi-hole only"
4. Pass   IPv4   *     Source: NET_IOT_VOICE  Dest: any (WAN)    Port: *              "Voice assistants -> Internet (cloud-dependent)"
```

### 13.3 DNS-Enforcement NAT Rule (belt-and-suspenders)

To guarantee IoT devices can't bypass Pi-hole even if they hardcode a public resolver:

- Firewall → NAT → Port Forward, on each of `IOT_GEN`, `IOT_CAM`, `IOT_VOICE`:
```
Interface: IOT_GEN (repeat for IOT_CAM, IOT_VOICE)
Protocol: TCP/UDP
Source: NET_IOT_GEN
Destination: any, Port: 53   (excluding HOST_PIHOLE — add HOST_PIHOLE as a "Destination not" / separate pass rule above this NAT rule so Pi-hole itself isn't redirected to itself)
Redirect target: HOST_PIHOLE : 53
Description: "Force all DNS to Pi-hole"
```
This transparently redirects any query aimed at 8.8.8.8, 1.1.1.1, etc. back to Pi-hole, regardless of what the device is configured to use.

---

## 14. Summary Checklist

- [ ] Create 6 VLANs on OPNsense + sub-interfaces
- [ ] Create matching networks in UniFi Network app, adopt switch/AP
- [ ] Set switch ports 1–2 as trunk (native VLAN 10), 3–4 as access (15, 10), 5–7 as access (20)
- [ ] Create `SG` (VLAN 20, WPA3) and `SGNoT` (VLAN 30 default, PPSK for 40/50, WPA2/3) SSIDs
- [ ] Set DHCP scopes per VLAN as above; static reservations for NAS, Pi-hole, AP, cameras
- [ ] Build firewall rule sets per interface (deny inter-VLAN by default, explicit allows above)
- [ ] Enable mDNS reflection scoped to TRUSTED↔IOT-VOICE (and optionally IOT-CAM)
- [ ] Point DHCP DNS option at Pi-hole (10.10.10.5); set Pi-hole's sole upstream to Unbound (10.10.10.1)
- [ ] Add NAT redirect rule forcing all outbound port 53 on IoT VLANs to Pi-hole
- [ ] Decide per-camera: block WAN entirely (local-only recording) vs allow 443 for vendor cloud features
- [ ] Skip NordVPN for IoT; optionally policy-route TRUSTED VLAN egress through WireGuard to NordVPN if ISP-level privacy is the goal
