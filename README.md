<p align="right">
  <img src="https://img.shields.io/badge/EN-active-0A66C2?style=flat-square" height="20" alt="English" />
  <a href="./README.tr.md"><img src="https://img.shields.io/badge/TR-T%C3%BCrk%C3%A7e-555555?style=flat-square" height="20" alt="Türkçe" /></a>
</p>

# MAC Spoofing Detector (Network Anomaly Detection)

A lightweight Java tool that periodically monitors the ARP table and raises an alert whenever the MAC address associated with an IP address changes. It is designed to catch a basic indicator of ARP spoofing / MAC cloning attacks.

## How It Works

1. Detects the operating system and reads the ARP table (`arp -a` on Windows, `arp -n` on Linux/macOS).
2. Validates each line using regex and extracts the IP ↔ MAC mapping.
3. Stores the initially observed IP-MAC mappings in memory.
4. Re-reads the table every 5 seconds. If the MAC address for a known IP changes, it prints an alert to the console (`SPOOFING TESPİT EDİLDİ!`):

```
 SPOOFING TESPİT EDİLDİ!
IP: 192.168.1.1
Eski MAC: aa-bb-cc-dd-ee-ff
Yeni MAC: 11-22-33-44-55-66
-----------------------------
```

## Prerequisites

- JDK 17 or higher (no external dependencies)
- `arp` command available on the system (Windows, Linux, macOS)

## Running

```bash
cd src
javac MacSpoofDetector.java
java MacSpoofDetector
```

Press `Ctrl + C` to stop.

## Limitations

- Detects only the "MAC changed for an IP" condition. Legitimate DHCP or reconnection MAC changes may also trigger false positives.
- Previous state is lost when the application restarts (no persistent storage).
- Alerts are printed only to the console.
- `findFirstDuplicateValue()` is implemented to detect the same MAC appearing across multiple IPs, but it is not yet wired into the alerting logic.

## Roadmap

- [ ] Wire duplicate MAC detection (same MAC across multiple IPs) into alerts
- [ ] Log alerts to a file (with timestamps)
- [ ] Allowlist support (trusted MACs, e.g., gateway)
- [ ] Unit tests (for `parseArpLine` with sample ARP outputs)
- [ ] Configurable scan interval (command-line argument)

## Technologies

Java, `java.util` collections, `Runtime.exec`, regex

## Note

Use only on your own network and for educational/defensive purposes.
