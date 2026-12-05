# Closing the Nmap detection gap: adding Suricata (NIDS)

## Why
Attack 1 (Nmap scan, see [attacks/01-nmap-scan.md](../attacks/01-nmap-scan.md)) was never detected by Wazuh's default setup, because Wazuh's File Integrity Monitoring only watches files, not raw network traffic. A port scan touches no file, so it leaves no trace in the logs Wazuh reads by default.

To close this gap properly, I installed **Suricata**, an open-source network intrusion detection system (NIDS) that inspects traffic directly. Suricata can run standalone and also integrates with Wazuh (it writes alerts to a JSON log, `eve.json`, which Wazuh's log collector can read).

## Where it's installed
On `victim` (10.0.2.4), not on `wazuh-server`. This matters: Suricata needs to watch the network interface where attack traffic actually arrives, which is the victim's own interface (`enp0s3`), not the manager's.

## Installation

```
sudo apt update
sudo apt install -y suricata
```

## Problems encountered

### 1. Wrong network interface in config
**Symptom:** service failed to start repeatedly, with:
```
Error: af-packet: eth0: failed to find interface type: No such device
```
**Cause:** Suricata's default config references `eth0`, a generic placeholder name. Ubuntu uses predictable interface names (`enp0s3` here), so `eth0` doesn't exist on this system.
**Fix:** found the real interface with `ip -brief addr show`, then replaced every **active** (non-commented) `eth0` reference in `/etc/suricata/suricata.yaml` with `enp0s3`. This included the main `af-packet` section and a secondary `pcap` section. A third reference, under a `netmap` section, was left alone since that capture method isn't the one actually used (`--af-packet` is passed at startup) and never gets loaded.

### 2. Zero rules loaded despite a populated rules file
**Symptom:**
```
Warning: detect: No rule files match the pattern /var/lib/suricata/rules/suricata.rules
...
0 signatures processed.
```
even though `wc -l` on the rules file showed 69,625 lines.
**Cause:** the rules file was populated by `suricata-update` only after Suricata had already started once with an empty file; the running service didn't pick up the new content.
**Fix:** ran `sudo suricata-update`, then explicitly restarted the service.

### 3. Startup timeout with the full ruleset
**Symptom:**
```
Job for suricata.service failed because a timeout was exceeded.
...
start operation timed out. Terminating.
```
repeated across multiple restart attempts.
**Cause:** loading and compiling 69,625 rules took around 90-150 seconds on this VM (1.6 GB RAM), right at or past systemd's default 90-second start timeout for the service.
**Fix:** added a systemd override to extend the timeout:
```
sudo mkdir -p /etc/systemd/system/suricata.service.d
sudo nano /etc/systemd/system/suricata.service.d/override.conf
```
```ini
[Service]
TimeoutStartSec=300
```
```
sudo systemctl daemon-reload
sudo systemctl restart suricata
```
This time the service started successfully after about 2 minutes 28 seconds, confirmed by:
```
sudo systemctl status suricata
→ Active: active (running)
```

## Confirming rules actually loaded
```
sudo grep -i "signatures processed" /var/log/suricata/suricata.log | tail -1
→ 53652 signatures processed. 1282 are IP-only rules, 4549 are inspecting packet payload,
  47585 inspect application layer, 110 are decoder event only
```
(53,652 active signatures out of the 69,625 raw rule lines downloaded, the difference is normal: some lines are comments or get merged/deduplicated during compilation.)

## Re-testing the Nmap scan
From Kali, ran a full port-range scan this time (louder than the original single-port `-sV` test):
```
nmap -p- 10.0.2.4
```

**Result:** Suricata's own stats confirm the scan was fully captured at the packet level:
```
"tcp":{"syn":65535,"synack":1,"rst":65535,...,"sessions":65535}
"detect":{"engines":[{"rules_loaded":53647,...}],"alert":0,"alerts_suppressed":4}
```
65,535 SYN packets and 65,535 RST responses, exactly matching a full TCP port scan. So the traffic was seen and processed by the detection engine.

**However: `"alert":0`, with `"alerts_suppressed":4`.** Four alerts were generated internally but suppressed before being logged, meaning something in the configuration (likely a threshold/rate-limiting rule, since scan signatures are often rate-limited to avoid flooding) is filtering them out before they'd normally reach `eve.json` or the dashboard.

## Status
**In progress.** Packet capture is confirmed working with a full active ruleset. The specific cause of the alert suppression is still being investigated (checking `fast.log` and `threshold.config` next). This is itself a meaningful finding: a NIDS can be correctly installed, fully loaded, and still not surface an alert for a textbook attack pattern due to tuning/suppression settings, exactly the kind of gap a detection engineer has to catch in a real deployment.
