# Israel Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Israel.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 23, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:** Test IP `147.78.2.77` is a live, ICMP-responsive address originated by **AS35758** (`147.78.2.0/24`), geolocated in Tel Aviv, and verified end-to-end via [RIPEstat](https://stat.ripe.net/data/announced-prefixes/data.json?resource=AS35758) and 16 Globalping MTR probes traversing `185.191.205.80` (AS35758, Petah Tikva). Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Israel (Tel Aviv / Petah Tikva / Rosh HaAyin) |
| **Test IP (IPv4)** | `147.78.2.77` (Tel Aviv, IL — AS35758, `147.78.2.0/24`) |
| **Details & Pricing** | [Gowebing Israel Dedicated Server](https://www.gowebing.com/israel-dedicated-server) |
| **Upstream / Peering** | Cogent (AS174), NTT (AS2914), Lumen (AS3356), HE (AS6939), PCCW Global (AS3491), Sparkle (AS6762), GTT (AS3257), Zayo (AS6461), Arelion (AS1299), Tata (AS6453); peering at AMS-IX, DE-CIX, LINX; Israeli last-mile observed on AS12400 (Partner) and AS8551 (Bezeq International) |
| **Port / Bandwidth** | 1 Gbps switchport, 2× Gigabit NICs; 200 Mbps or 500 Mbps unmetered committed traffic |
| **DDoS Protection** | Anti-DDoS included; optional mitigation up to 1.2 Tbps |
| **Routing / SLA** | Juniper MX960 (N+1), Cisco Catalyst 3750-X access; 99.99% yearly uptime; dedicated IPMI |
| **Benchmark Source** | Globalping MTR network (Dec 23, 2026; 16 global probes, 3 packets/hop) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 23, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). All 16 probes reached the target; median latency ~165.9 ms, min ~62.9 ms, max ~320.7 ms.

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Europe** | Frankfurt, DE (AS31898) | ~62.9 ms | 11 | 0.0% | via Lumen (AS3356) / Partner (AS12400) |
| **Europe** | Falkenstein, DE (AS24940) | ~63.1 ms | 13 | 0.0% | via Partner (AS12400) |
| **Europe** | Nuremberg, DE (AS197540) | ~66.1 ms | 16 | 0.0% | via AS47147 / Partner (AS12400) |
| **Europe** | Helsinki, FI (AS24940) | ~90.4 ms | 12 | 0.0% | via Partner (AS12400) |
| **Middle East** | Cairo, EG (AS136907) | ~92.5 ms | 17 | 0.0% | via TE Data (AS8452) / Lumen (AS3356) / Partner (AS12400) |
| **North America** | Buffalo, US (AS36352) | ~132.4 ms | 21 | 0.0% | via Cogent (AS174) / Bezeq Int'l (AS8551) |
| **North America** | Kansas City, US (AS32097) | ~149.6 ms | 17 | 0.0% | via Arelion (AS1299) |
| **Africa** | Lagos, NG (AS214354) | ~165.4 ms | 12 | 0.0% | via AS37271 |
| **Asia** | Mumbai, IN (AS31898) | ~166.4 ms | 11 | 0.0% | via Bezeq Int'l (AS8551) |
| **North America** | Los Angeles, US (AS36352) | ~187.8 ms | 18 | 0.0% | via Arelion (AS1299) |
| **Asia** | Singapore, SG (AS16509) | ~191.6 ms | 14 | 33.3% | via NTT (AS2914) / PCCW Global (AS3491) / Partner (AS12400) |
| **Africa** | Johannesburg, ZA (AS37153) | ~213.9 ms | 19 | 0.0% | via Hurricane Electric (AS6939) / Bezeq Int'l (AS8551) |
| **Asia** | Tokyo, JP (AS3258) | ~277.7 ms | 19 | 0.0% | via Hurricane Electric (AS6939) |
| **Oceania** | Sydney, AU (AS142064) | ~285.1 ms | 20 | 0.0% | via AS7578 / Lumen (AS3356) / PCCW Global (AS3491) |
| **Oceania** | Auckland, NZ (AS61138) | ~320.6 ms | 19 | 0.0% | via Hurricane Electric (AS6939) / Bezeq Int'l (AS8551) |
| **Oceania** | Sydney, AU (AS31898) | ~320.7 ms | 16 | 0.0% | via AS4826 / Lumen (AS3356) / Partner (AS12400) |

### Key Routing Observations
* **Europe & Middle East**: Probes enter Israel mainly via **Lumen (AS3356)** → **Partner Communications (AS12400)** → **AS35758**, delivering **~63–93 ms** RTT.
* **North America**: East/Central US probes observe **~132–150 ms** and US West **~188 ms** via Cogent (AS174) or Arelion (AS1299).
* **Asia & Oceania**: Mumbai reaches Israel in **~166 ms**; East Asia and Oceania traverse DE-CIX (Frankfurt) via HE (AS6939) / PCCW (AS3491) / Lumen (AS3356).
* **Loss Interpretation**: The Singapore (AS16509) snapshot shows 33.3% end-target loss (1 of 3 ICMP packets), which on a 3-packet sample can reflect ICMP rate limiting or transient loss; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Other Israel Test IPs

Same 16-probe Globalping run (3 packets/hop, Dec 23, 2026) comparing three published Israeli Test IPs as a routing sanity check:

| Source Region | Probe Location | Test IP `147.78.2.77` (AS35758) | EDIS `193.182.144.14` (AS61102) | Vultr `64.176.162.16` (AS20473) |
| :--- | :--- | :--- | :--- | :--- |
| Europe (West) | Frankfurt, DE (AS31898) | ~62.9 ms | ~64.6 ms | ~52.1 ms |
| Europe (Central) | Falkenstein, DE (AS24940) | ~63.1 ms | ~63.3 ms | ~55.5 ms |
| Europe (Central) | Nuremberg, DE (AS197540) | ~66.1 ms | ~60.5 ms | ~58.4 ms |
| Europe (North) | Helsinki, FI (AS24940) | ~90.4 ms | ~81.3 ms | ~76.9 ms |
| Middle East | Cairo, EG (AS136907) | ~92.5 ms | ~90.9 ms | ~109.2 ms |
| North America (East) | Buffalo, US (AS36352) | ~132.4 ms | ~153.4 ms | ~135.1 ms |
| Africa (West) | Lagos, NG (AS214354) | ~165.4 ms | ~161.5 ms | ~164.5 ms |
| North America (West) | Los Angeles, US (AS36352) | ~187.8 ms | ~183.9 ms | ~203.0 ms |
| Africa (South) | Johannesburg, ZA (AS37153) | ~213.9 ms | ~210.2 ms | ~239.7 ms |
| East Asia | Tokyo, JP (AS3258) | ~277.7 ms | ~283.7 ms | ~280.5 ms |
| Oceania | Sydney, AU (AS142064) | ~285.1 ms | ~291.5 ms | ~320.4 ms |
| Oceania | Auckland, NZ (AS61138) | ~320.6 ms | ~311.9 ms | ~330.0 ms |
| Oceania | Sydney, AU (AS31898) | ~320.7 ms | ~320.5 ms | ~309.0 ms |

Median across the 13 shared probes: **`147.78.2.77` ~165.9 ms**, EDIS Global ~172.7 ms, Vultr ~193.4 ms.

## Quick Test Commands

```bash
ping -c 10 147.78.2.77
mtr -rwzc 50 147.78.2.77
globalping mtr 147.78.2.77 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 147.78.2.77
tracert -d 147.78.2.77
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST [https://api.globalping.io/v1/measurements](https://api.globalping.io/v1/measurements) \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"147.78.2.77","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 23, 2026)

```text
# Frankfurt, DE (AS31898) -> 147.78.2.77 | Avg: 62.9 ms | Hops: 11 | Loss: 0.0%
9.  AS12400 genie03-166-20.inter.net.il (212.68.149.20)   0.0%  0  3  56.3  0.1  0.1
10. AS35758 185.191.205.80 (185.191.205.80)               0.0%  0  3  63.2  0.1  0.1
11. AS35758 147.78.2.77 (147.78.2.77)                     0.0%  0  3  62.9  0.1  0.1

# Cairo, EG (AS136907) -> 147.78.2.77 | Avg: 92.5 ms | Hops: 17 | Loss: 0.0%
15. AS12400 genie03-166-20.inter.net.il (212.68.149.20)   0.0%  0  3  94.3  0.2  0.2
16. AS35758 185.191.205.80 (185.191.205.80)               0.0%  0  3  92.4  0.2  0.1
17. AS35758 147.78.2.77 (147.78.2.77)                     0.0%  0  3  92.5  0.1  0.1

# Tokyo, JP (AS3258) -> 147.78.2.77 | Avg: 277.7 ms | Hops: 19 | Loss: 0.0%
14. AS???   decix1.bezeqint.net (80.81.192.191)           0.0%  0  3 219.3  1.8  1.1
18. AS35758 185.191.205.80 (185.191.205.80)               0.0%  0  3 265.1  0.3  0.3
19. AS35758 147.78.2.77 (147.78.2.77)                     0.0%  0  3 277.7 20.3 12.1

# Singapore, SG (AS16509) -> 147.78.2.77 | Avg: 191.6 ms | Hops: 14 | Loss: 33.3%
12. AS12400 genie03-166-20.inter.net.il (212.68.149.20)   0.0%  0  3 176.4  0.2  0.1
13. AS35758 185.191.205.80 (185.191.205.80)               0.0%  0  3 191.9  0.1  0.1
14. AS35758 147.78.2.77 (147.78.2.77)                    33.3%  1  2 191.6  0.2  0.2
```

## FAQ

### Who is an Israel dedicated server best suited for?
Ideal for businesses targeting users in Israel and the Eastern Mediterranean / Middle East, workloads requiring Israeli data residency (fintech, healthcare, local e-commerce, `.co.il` services), and European audiences seeking an Eastern Mediterranean foothold (~63–90 ms from Western/Central Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as the 33.3% Singapore snapshot out of 3 packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 147.78.2.77`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Israel Dedicated Server page](https://www.gowebing.com/israel-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
