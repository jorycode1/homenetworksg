# OPNsense Aliases & Firewall Rules — Raw XML

## ⚠️ Before you touch anything

1. **Back up your current config first**: System → Configuration → Backups → Download configuration. Do this every time before an XML edit — it's your rollback.
2. There are two ways to apply this:
   - **Safer / native:** re-enter each alias/rule through the GUI using the tables from the previous document (Firewall → Aliases, Firewall → Rules). Aliases also support **bulk import via CSV** (Firewall → Aliases → Import) which avoids raw XML entirely — see Section 3 for a ready-made CSV.
   - **Faster / advanced:** paste the XML blocks below into **Diagnostics → Config File Editor**, at the correct location in your existing `config.xml`, then **Save and Reload**. Only do this if you're comfortable hand-editing the config and have the backup from step 1 ready to restore.
3. **You must replace the placeholder interface identifiers** — `OPT_MGMT`, `OPT_SERVERS`, `OPT_TRUSTED`, `OPT_IOT_GEN`, `OPT_IOT_CAM`, `OPT_IOT_VOICE` — with your *actual* assigned interface names (found under Interfaces → Assignments, typically `opt3`, `opt4`, `opt5`... in the order you created them). Pasting the placeholders as-is will not work.
4. After applying, go to Firewall → Rules and visually confirm every rule landed on the correct interface tab before you trust it.

---

## 1. Aliases

Location in `config.xml`: inside `<aliases>...</aliases>` at the root level (pfSense/OPNsense legacy alias table — still fully supported and the simplest to hand-edit).

```xml
<aliases>
  <alias>
    <name>NET_MGMT</name>
    <type>network</type>
    <address>10.10.10.0/24</address>
    <descr>Management VLAN</descr>
    <detail>Management VLAN||</detail>
  </alias>
  <alias>
    <name>NET_SERVERS</name>
    <type>network</type>
    <address>10.10.15.0/24</address>
    <descr>Servers VLAN (NAS)</descr>
    <detail>Servers VLAN (NAS)||</detail>
  </alias>
  <alias>
    <name>NET_TRUSTED</name>
    <type>network</type>
    <address>10.10.20.0/24</address>
    <descr>Trusted LAN VLAN</descr>
    <detail>Trusted LAN VLAN||</detail>
  </alias>
  <alias>
    <name>NET_IOT_GEN</name>
    <type>network</type>
    <address>10.10.30.0/24</address>
    <descr>General IoT VLAN</descr>
    <detail>General IoT VLAN||</detail>
  </alias>
  <alias>
    <name>NET_IOT_CAM</name>
    <type>network</type>
    <address>10.10.40.0/24</address>
    <descr>Camera VLAN</descr>
    <detail>Camera VLAN||</detail>
  </alias>
  <alias>
    <name>NET_IOT_VOICE</name>
    <type>network</type>
    <address>10.10.50.0/24</address>
    <descr>Voice assistant VLAN</descr>
    <detail>Voice assistant VLAN||</detail>
  </alias>
  <alias>
    <name>HOST_PIHOLE</name>
    <type>host</type>
    <address>10.10.10.5</address>
    <descr>Pi-hole DNS server</descr>
    <detail>Pi-hole DNS server||</detail>
  </alias>
  <alias>
    <name>HOST_NAS</name>
    <type>host</type>
    <address>10.10.15.10</address>
    <descr>Synology NAS</descr>
    <detail>Synology NAS||</detail>
  </alias>
  <alias>
    <name>GRP_ALL_LAN</name>
    <type>network</type>
    <address>NET_MGMT NET_SERVERS NET_TRUSTED NET_IOT_GEN NET_IOT_CAM NET_IOT_VOICE</address>
    <descr>All internal VLANs (nested alias group)</descr>
    <detail>All internal VLANs||||||</detail>
  </alias>
  <alias>
    <name>PORT_SURVSTATION</name>
    <type>port</type>
    <address>5001</address>
    <descr>Synology Surveillance Station port - REPLACE with your actual port</descr>
    <detail>Surveillance Station port||</detail>
  </alias>
  <alias>
    <name>PORT_CASTING</name>
    <type>port</type>
    <address>5353 8008 8009 8443 1400</address>
    <descr>mDNS / Chromecast / Sonos casting ports</descr>
    <detail>mDNS||Chromecast||Chromecast TLS||Chromecast alt||Sonos</detail>
  </alias>
  <alias>
    <name>PUBLIC_DNS_EVADERS</name>
    <type>host</type>
    <address>8.8.8.8 8.8.4.4 1.1.1.1 1.0.0.1 9.9.9.9 208.67.222.222 208.67.220.220</address>
    <descr>Common public DNS resolvers to block on IoT VLANs</descr>
    <detail>Google||Google||Cloudflare||Cloudflare||Quad9||OpenDNS||OpenDNS</detail>
  </alias>
</aliases>
```

---

## 2. Filter Rules

Location in `config.xml`: each `<rule>` block goes inside the root-level `<filter>...</filter>` section. Order matters within each interface — pf uses **first-match-wins** unless a rule is marked "quick" is implied by default in OPNsense's rule model, so keep the same top-to-bottom order shown here.

**Replace `OPT_MGMT` / `OPT_SERVERS` / `OPT_TRUSTED` / `OPT_IOT_GEN` / `OPT_IOT_CAM` / `OPT_IOT_VOICE` with your real interface identifiers before pasting.**

```xml
<!-- ============ MGMT interface ============ -->
<rule>
  <type>pass</type>
  <interface>OPT_MGMT</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>tcp</protocol>
  <descr>MGMT -> UniFi controller on NAS</descr>
  <source><network>NET_MGMT</network></source>
  <destination><address>HOST_NAS</address><port>5000,5001</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_MGMT</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Block MGMT to other internal VLANs</descr>
  <source><network>NET_MGMT</network></source>
  <destination><address>GRP_ALL_LAN</address></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_MGMT</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>MGMT -> Internet (NTP/firmware/cloud)</descr>
  <source><network>NET_MGMT</network></source>
  <destination><any>1</any></destination>
</rule>

<!-- ============ SERVERS interface ============ -->
<rule>
  <type>pass</type>
  <interface>OPT_SERVERS</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>tcp</protocol>
  <descr>Trusted -> NAS file/DSM access</descr>
  <source><network>NET_TRUSTED</network></source>
  <destination><address>HOST_NAS</address><port>445,5000,5001</port></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_SERVERS</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>tcp</protocol>
  <descr>Cameras -> NAS ingest only</descr>
  <source><network>NET_IOT_CAM</network></source>
  <destination><address>HOST_NAS</address><port>PORT_SURVSTATION</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_SERVERS</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>NAS cannot initiate to client VLANs</descr>
  <source><network>NET_SERVERS</network></source>
  <destination><address>NET_TRUSTED</address></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_SERVERS</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>NAS cannot initiate to IoT-Gen</descr>
  <source><network>NET_SERVERS</network></source>
  <destination><address>NET_IOT_GEN</address></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_SERVERS</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>NAS cannot initiate to IoT-Cam</descr>
  <source><network>NET_SERVERS</network></source>
  <destination><address>NET_IOT_CAM</address></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_SERVERS</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>NAS cannot initiate to IoT-Voice</descr>
  <source><network>NET_SERVERS</network></source>
  <destination><address>NET_IOT_VOICE</address></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_SERVERS</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>tcp</protocol>
  <descr>NAS -> Internet for updates</descr>
  <source><network>NET_SERVERS</network></source>
  <destination><any>1</any><port>80,443</port></destination>
</rule>

<!-- ============ TRUSTED interface ============ -->
<rule>
  <type>pass</type>
  <interface>OPT_TRUSTED</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Trusted -> NAS</descr>
  <source><network>NET_TRUSTED</network></source>
  <destination><address>HOST_NAS</address><port>445,5000,5001</port></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_TRUSTED</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Trusted -> Speakers (casting only)</descr>
  <source><network>NET_TRUSTED</network></source>
  <destination><address>NET_IOT_VOICE</address><port>PORT_CASTING</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_TRUSTED</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Block direct camera access - use NAS viewer instead</descr>
  <source><network>NET_TRUSTED</network></source>
  <destination><address>NET_IOT_CAM</address></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_TRUSTED</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Trusted -> DNS (Pi-hole)</descr>
  <source><network>NET_TRUSTED</network></source>
  <destination><address>HOST_PIHOLE</address><port>53</port></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_TRUSTED</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Trusted -> Internet</descr>
  <source><network>NET_TRUSTED</network></source>
  <destination><any>1</any></destination>
</rule>

<!-- ============ IOT_GEN interface ============ -->
<rule>
  <type>block</type>
  <interface>OPT_IOT_GEN</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>No east-west from general IoT</descr>
  <source><network>NET_IOT_GEN</network></source>
  <destination><address>GRP_ALL_LAN</address></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_IOT_GEN</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Allow DNS to Pi-hole only</descr>
  <source><network>NET_IOT_GEN</network></source>
  <destination><address>HOST_PIHOLE</address><port>53</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_IOT_GEN</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Block hardcoded/DoT DNS evasion</descr>
  <source><network>NET_IOT_GEN</network></source>
  <destination><address>PUBLIC_DNS_EVADERS</address><port>53</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_IOT_GEN</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>udp</protocol>
  <descr>Block DoT DNS evasion (port 853)</descr>
  <source><network>NET_IOT_GEN</network></source>
  <destination><address>PUBLIC_DNS_EVADERS</address><port>853</port></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_IOT_GEN</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>tcp</protocol>
  <descr>General IoT -> Internet, web ports only</descr>
  <source><network>NET_IOT_GEN</network></source>
  <destination><any>1</any><port>80,443</port></destination>
</rule>

<!-- ============ IOT_CAM interface ============ -->
<rule>
  <type>pass</type>
  <interface>OPT_IOT_CAM</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>tcp</protocol>
  <descr>Cameras -> NAS ingest</descr>
  <source><network>NET_IOT_CAM</network></source>
  <destination><address>HOST_NAS</address><port>PORT_SURVSTATION</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_IOT_CAM</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>No east-west from cameras</descr>
  <source><network>NET_IOT_CAM</network></source>
  <destination><address>GRP_ALL_LAN</address></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_IOT_CAM</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>udp</protocol>
  <descr>DNS to Pi-hole only</descr>
  <source><network>NET_IOT_CAM</network></source>
  <destination><address>HOST_PIHOLE</address><port>53</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_IOT_CAM</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Block WAN - local recording only (delete this rule, or replace with a pass on 443, if you need vendor cloud features)</descr>
  <source><network>NET_IOT_CAM</network></source>
  <destination><any>1</any></destination>
</rule>

<!-- ============ IOT_VOICE interface ============ -->
<rule>
  <type>pass</type>
  <interface>OPT_IOT_VOICE</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Allow return casting traffic (paired with the TRUSTED rule)</descr>
  <source><network>NET_IOT_VOICE</network></source>
  <destination><address>NET_TRUSTED</address><port>PORT_CASTING</port></destination>
</rule>
<rule>
  <type>block</type>
  <interface>OPT_IOT_VOICE</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>No east-west otherwise</descr>
  <source><network>NET_IOT_VOICE</network></source>
  <destination><address>GRP_ALL_LAN</address></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_IOT_VOICE</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>udp</protocol>
  <descr>DNS to Pi-hole only</descr>
  <source><network>NET_IOT_VOICE</network></source>
  <destination><address>HOST_PIHOLE</address><port>53</port></destination>
</rule>
<rule>
  <type>pass</type>
  <interface>OPT_IOT_VOICE</interface>
  <ipprotocol>inet</ipprotocol>
  <descr>Voice assistants -> Internet (cloud-dependent)</descr>
  <source><network>NET_IOT_VOICE</network></source>
  <destination><any>1</any></destination>
</rule>
```

---

## 3. DNS-Enforcement NAT Rules (port-forward redirect to Pi-hole)

Location in `config.xml`: inside root-level `<nat>...</nat>`, as `<rule>` entries. One block per IoT interface (repeat for `OPT_IOT_CAM`, `OPT_IOT_VOICE` by copying and changing `interface` + `source`/`network`).

```xml
<rule>
  <interface>OPT_IOT_GEN</interface>
  <ipprotocol>inet</ipprotocol>
  <protocol>tcp/udp</protocol>
  <source><network>NET_IOT_GEN</network></source>
  <destination><not>1</not><address>HOST_PIHOLE</address><port>53</port></destination>
  <target>10.10.10.5</target>
  <local-port>53</local-port>
  <descr>Force all DNS from IoT-Gen to Pi-hole</descr>
</rule>
```

`<destination><not>1</not><address>HOST_PIHOLE</address>` means "anything that is *not* Pi-hole" — this excludes legitimate queries already going to Pi-hole from being redirected to themselves. Duplicate this block for `OPT_IOT_CAM`/`NET_IOT_CAM` and `OPT_IOT_VOICE`/`NET_IOT_VOICE`.

**Note:** NAT redirect rules require a matching pass rule on the same interface for the redirected traffic — the pass rules to `HOST_PIHOLE:53` already present in Section 2 cover this.

---

## 4. Alias CSV (safer alternative to XML for aliases)

Firewall → Aliases → Import accepts CSV. This avoids XML editing entirely for the alias step:

```csv
name,type,address,description
NET_MGMT,network,10.10.10.0/24,Management VLAN
NET_SERVERS,network,10.10.15.0/24,Servers VLAN (NAS)
NET_TRUSTED,network,10.10.20.0/24,Trusted LAN VLAN
NET_IOT_GEN,network,10.10.30.0/24,General IoT VLAN
NET_IOT_CAM,network,10.10.40.0/24,Camera VLAN
NET_IOT_VOICE,network,10.10.50.0/24,Voice assistant VLAN
HOST_PIHOLE,host,10.10.10.5,Pi-hole DNS server
HOST_NAS,host,10.10.15.10,Synology NAS
PORT_SURVSTATION,port,5001,Synology Surveillance Station port
```

(`GRP_ALL_LAN`, `PORT_CASTING`, and `PUBLIC_DNS_EVADERS` reference other aliases or need multiple values — create those three through the GUI after importing the CSV above, since nested-alias and multi-value entries aren't reliably supported by the CSV importer.)
