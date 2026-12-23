# Pakistan Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Pakistan.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 23, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; All benchmark targets are IP addresses of Pakistan's largest domestic telecom operators — **PTCL** (`59.103.225.37`, AS17557, Karachi), **Zong / CMPak** (`111.119.182.1`, AS59257, Karachi) and **Telenor Pakistan** (`37.111.135.10`, AS24499, Lahore). Each address is live and ICMP-responsive, geolocated in Pakistan, and its origin ASN was verified via [RIPEstat prefix-overview](https://stat.ripe.net/data/prefix-overview/data.json?resource=59.103.225.37) and ipinfo before running 16-probe Globalping MTR traces. Jazz / Mobilink (AS45669) was excluded because its announced ranges do not respond to ICMP. Gowebing's Pakistan dedicated server page does not publish its own Test IP, so these three local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Pakistan (Islamabad–Rawalpindi border; Sky47 Karakoram-01, Silicon Village, Capital Smart City) |
| **Test IP (IPv4)**&#8203; | PTCL `59.103.225.37` (AS17557) · Zong / CMPak `111.119.182.1` (AS59257) · Telenor Pakistan `37.111.135.10` (AS24499) |
| **Details & Pricing** | [Gowebing Pakistan Dedicated Server](https://www.gowebing.com/pakistan-dedicated-server) |
| **Upstream / Peering** | Carrier-neutral facility supported by Wateen Telecom's national high-capacity fiber backbone, enabling multi-carrier access; 25 IX peering points and 36 PoPs across the Gowebing network, 5.5 Tbps available capacity. Measured domestic carriers: PTCL (AS17557), Zong / CMPak (AS59257), Telenor Pakistan (AS24499), with observed transit Lumen (AS3356), Arelion (AS1299), Cogent (AS174), Hurricane Electric (AS6939), Zayo (AS6461) and Singtel (AS7473) |
| **Port / Bandwidth** | 100 Mbps committed bandwidth per published Pakistan plan ($379–$849/month); Dell / Supermicro enterprise hardware with Intel Xeon / AMD Ryzen & EPYC CPUs, up to 128 GB RAM and 1 TB SATA storage |
| **DDoS Protection** | Firewall & Intrusion Detection System included; customer-portal IP management, null routing and private networking (no published DDoS mitigation capacity) |
| **Routing / SLA** | 100% network and power uptime SLA; 8.5 MW purpose-built Tier III (Design) facility with N+1 power redundancy, cold-plate liquid cooling for 35–65 kW+ racks, ISO 27001-aligned biometric access and 24/7 surveillance; dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 23, 2026; 16 global probes, 3 packets/hop, 3 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 23, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows PTCL `59.103.225.37` (AS17557): all 16 probes reached the target with 0.0% end-target loss; median latency ~186.7 ms, min ~91.3 ms (Singapore), max ~362.3 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS16276) | ~91.3 ms | 19 | 0.0% | Direct / unlabeled hops |
| **Europe** | Frankfurt, DE (AS31898) | ~114.6 ms | 10 | 0.0% | via Lumen (AS3356) |
| **Europe** | Nuremberg, DE (AS197540) | ~130.8 ms | 11 | 0.0% | via Anexia (AS47147) / Arelion (AS1299) |
| **Europe** | Falkenstein, DE (AS24940) | ~134.1 ms | 14 | 0.0% | Direct / unlabeled hops |
| **Europe** | Helsinki, FI (AS24940) | ~151.5 ms | 11 | 0.0% | Direct / unlabeled hops |
| **Africa** | Cairo, EG (AS136907) | ~152.8 ms | 16 | 0.0% | via Cogent (AS174) |
| **Asia** | Tokyo, JP (AS3258) | ~155.9 ms | 16 | 0.0% | via Hurricane Electric (AS6939) |
| **Oceania** | Sydney, AU (AS142064) | ~182.0 ms | 16 | 0.0% | via Global Secure Layer (AS7578) |
| **Oceania** | Sydney, AU (AS31898) | ~191.4 ms | 17 | 0.0% | via Vocus (AS4826) |
| **Asia** | Kuala Lumpur, MY (AS4788) | ~197.0 ms | 13 | 0.0% | via Hurricane Electric (AS6939) |
| **North America** | Buffalo, US (AS36352) | ~209.6 ms | 14 | 0.0% | via Arelion (AS1299) |
| **North America** | Houston, US (AS399646) | ~220.5 ms | 16 | 0.0% | via Cogent (AS174) |
| **Oceania** | Auckland, NZ (AS61138) | ~221.2 ms | 18 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **North America** | Los Angeles, US (AS36352) | ~245.4 ms | 17 | 0.0% | via Arelion (AS1299) |
| **Africa** | Lagos, NG (AS214354) | ~349.5 ms | 25 | 0.0% | via Workonline (AS37271) / Zayo (AS6461) / Singtel (AS7473) |
| **Africa** | Johannesburg, ZA (AS37153) | ~362.3 ms | 18 | 0.0% | via AfricaINX (AS37179) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore sees **~91.3 ms** via OVH (AS16276) → PTCL (AS17557); Tokyo ~155.9 ms via Hurricane Electric (AS6939), Kuala Lumpur ~197.0 ms via Hurricane Electric (AS6939); Sydney and Auckland sit at **~182–221 ms**.
* **Europe**: Probes observe **~115–152 ms** RTT, mainly via **Lumen (AS3356)**&#8203;, **Arelion (AS1299)**&#8203; and **Hetzner direct (AS24940)**&#8203; → **PTCL (AS17557)**&#8203; — notably lower than many other South Asian locations.
* **North America & Africa**: North America sees **~210–245 ms** via Arelion (AS1299) and Cogent (AS174); Africa ranges **~153–362 ms**, with Cairo ~152.8 ms via Cogent (AS174) and Lagos / Johannesburg ~350–362 ms via Workonline (AS37271), Zayo (AS6461), Singtel (AS7473) and BICS (AS6774).
* **Loss Interpretation**: All 16 probes to PTCL `59.103.225.37` recorded 0.0% target loss, as did the Zong and Telenor runs (15 and 16 complete traces to the target respectively; one Johannesburg Zong trace stopped at an intermediate hop). Any `(waiting for reply)` intermediate hop typically reflects ICMP rate limiting; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Pakistan's Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 23, 2026) comparing the three domestic carriers as a routing sanity check:

| Source Region | Probe Location | PTCL `59.103.225.37` (AS17557) | Zong `111.119.182.1` (AS59257) | Telenor `37.111.135.10` (AS24499) |
| :--- | :--- | :--- | :--- | :--- |
| Europe | Frankfurt, DE (AS31898) | ~114.6 ms | ~123.6 ms | ~129.4 ms |
| Europe | Nuremberg, DE (AS197540) | ~130.8 ms | ~112.6 ms | ~147.8 ms |
| Europe | Falkenstein, DE (AS24940) | ~134.1 ms | ~134.8 ms | ~140.9 ms |
| Europe | Helsinki, FI (AS24940) | ~151.5 ms | ~148.3 ms | ~165.8 ms |
| Africa | Cairo, EG (AS136907) | ~152.8 ms | ~140.8 ms | ~168.3 ms |
| Asia | Tokyo, JP (AS3258) | ~155.9 ms | ~161.8 ms | ~188.0 ms |
| Oceania | Sydney, AU (AS142064) | ~182.0 ms | ~263.3 ms | ~197.6 ms |
| Oceania | Sydney, AU (AS31898) | ~191.4 ms | ~272.4 ms | ~205.4 ms |
| North America | Buffalo, US (AS36352) | ~209.6 ms | ~191.5 ms | ~213.1 ms |
| Oceania | Auckland, NZ (AS61138) | ~221.2 ms | ~298.4 ms | ~203.0 ms |
| North America | Los Angeles, US (AS36352) | ~245.4 ms | ~256.0 ms | ~256.8 ms |
| Africa | Lagos, NG (AS214354) | ~349.5 ms | ~237.2 ms | ~245.3 ms |

Median across complete traces per carrier (16 / 15 / 16 respectively, 12 probes shared by all three runs): **PTCL ~186.7 ms**, Zong ~161.8 ms, Telenor ~192.8 ms. These are three distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# PTCL (AS17557)
ping -c 10 59.103.225.37
mtr -rwzc 50 59.103.225.37

# Zong / CMPak (AS59257)
ping -c 10 111.119.182.1
mtr -rwzc 50 111.119.182.1

# Telenor Pakistan (AS24499)
ping -c 10 37.111.135.10
mtr -rwzc 50 37.111.135.10

# Globalping from World
globalping mtr 59.103.225.37 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 59.103.225.37
tracert -d 59.103.225.37
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"59.103.225.37","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 23, 2026)

```text
# Singapore, SG (AS16276) -> 59.103.225.37 | Avg: 91.3 ms | Hops: 19 | Loss: 0.0%
12. AS???   17557.sgw.equinix.com (27.111.228.83)            0.0%    0   3  94.7    0.3   0.3
15. AS17557 rwp44.pie.net.pk (221.120.242.109)               0.0%    0   3 108.2    0.5   0.6
19. AS17557 59.103.225.37 (59.103.225.37)                    0.0%    0   3  91.3    0.1   0.1

# Frankfurt, DE (AS31898) -> 59.103.225.37 | Avg: 114.6 ms | Hops: 10 | Loss: 0.0%
 5. AS3356  213.19.210.238 (213.19.210.238)                     0.0%    0   3 114.2    0.0   0.0
 6. AS17557 rwp44.pie.net.pk (221.120.242.105)                  0.0%    0   3 114.7    0.1   0.1
10. AS17557 59.103.225.37 (59.103.225.37)                       0.0%    0   3 114.6    0.3   0.2

# Tokyo, JP (AS3258) -> 59.103.225.37 | Avg: 155.9 ms | Hops: 16 | Loss: 0.0%
11. AS6939  pakistan-telecommunication-co-ltd.e0-26.switch1.sin1.he.net (65.49.109.214)    0.0%    0   3 162.7    0.1   0.1
12. AS17557 rwp44.pie.net.pk (221.120.242.105)                                             0.0%    0   3 156.2    0.4   0.4
16. AS17557 59.103.225.37 (59.103.225.37)                                                  0.0%    0   3 155.9    0.2   0.1

# Los Angeles, US (AS36352) -> 59.103.225.37 | Avg: 245.4 ms | Hops: 17 | Loss: 0.0%
12. AS1299  pakistantelecom-ic-359760.ip.twelve99-cust.net (62.115.165.17)   33.3%    1   2 254.6    0.1   0.1
13. AS17557 rwp44.pie.net.pk (221.120.242.105)                                0.0%    0   3 256.7    1.4   0.8
17. AS17557 59.103.225.37 (59.103.225.37)                                     0.0%    0   3 245.4    0.1   0.1
```

## FAQ

### Who is a Pakistan dedicated server best suited for?
Ideal for businesses targeting users in Pakistan and South Asia, workloads requiring Pakistani data residency, and latency-sensitive services (fintech, local e-commerce, media delivery, gaming relays) that benefit from multi-carrier domestic access (~91–221 ms across Asian and Oceania probes to PTCL's domestic network, and ~115–152 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 59.103.225.37`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Pakistan Dedicated Server page](https://www.gowebing.com/pakistan-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
