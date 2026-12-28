# Japan Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Japan.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; All benchmark targets are IP addresses of Japan's three largest domestic telecom operators — **NTT OCN / NTT Docomo Business** (`202.34.90.254`, AS4713, Tokyo, `202.34.90.0/24`), **KDDI** (`36.8.0.1`, AS2516, Yokosuka, `KD036008000001.ppp-bb.dion.ne.jp`) and **SoftBank** (`60.128.0.1`, AS17676, Tokyo, `softbank060128000001.bbtec.net`). Each address is live and ICMP-responsive, geolocated in Japan, and its origin ASN was verified via [RIPEstat prefix-overview](https://stat.ripe.net/data/prefix-overview/data.json?resource=202.34.90.254) and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Japan dedicated server page does not publish its own Test IP, so these three local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Japan (Tokyo; NTT Tokyo Data Center) |
| **Test IP (IPv4)**&#8203; | NTT OCN `202.34.90.254` (AS4713) · KDDI `36.8.0.1` (AS2516) · SoftBank `60.128.0.1` (AS17676) |
| **Details & Pricing** | [Gowebing Japan Dedicated Server](https://www.gowebing.com/japan-dedicated-server) |
| **Upstream / Peering** | Multi-carrier high-capacity BGP backbone providing low-latency connectivity across the Asia-Pacific region; 25 IX peering points and 36 PoPs across the Gowebing network, 5.5 Tbps available capacity. Measured domestic carriers: NTT OCN (AS4713 / AS2914), KDDI (AS2516), SoftBank (AS17676), with observed transit Cogent (AS174), Lumen (AS3356), Arelion (AS1299), NTT (AS2914), PCCW Global (AS3491), IIJ (AS2497) and Hurricane Electric (AS6939) |
| **Port / Bandwidth** | 100 Mbps committed bandwidth with dedicated port on all four published Japan plans ($229–$399/month); Dell / Supermicro enterprise hardware with Intel Xeon / AMD EPYC CPUs, DDR4/DDR5 memory and SSD, U.2 or NVMe storage |
| **DDoS Protection** | Firewall & Intrusion Detection System included; customer-portal IP management, null routing and private networking; optional edge mitigation on request |
| **Routing / SLA** | 99.99% uptime SLA (NTT Tokyo Data Center) and 100% network & power uptime SLA on dedicated servers; Tier-III carrier-grade facility with dual independent city power feeds, N+1 modular UPS arrays, redundant diesel generators, cold aisle containment with redundant chillers, VESDA and FM200 fire suppression, multi-factor biometric access, 24-hour on-site security and full-HD CCTV; dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 3 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows NTT OCN `202.34.90.254` (AS4713): 16 of 16 probes completed a full trace to the target; median latency ~168.4 ms, min ~6.2 ms (Tokyo), max ~377.5 ms (Cape Town).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Tokyo, JP (AS3258) | ~6.2 ms | 13 | 0.0% | via IIJ (AS2497) |
| **Oceania** | Sydney, AU (AS31898) | ~105.2 ms | 11 | 0.0% | via Vocus (AS4826) / NTT (AS2914) |
| **North America** | Los Angeles, US (AS36352) | ~109.0 ms | 13 | 0.0% | via Arelion (AS1299) / NTT (AS2914) |
| **Asia** | Mumbai, IN (AS31898) | ~127.5 ms | 11 | 0.0% | via Bharti Airtel (AS9498) / NTT (AS2914) |
| **Oceania** | Sydney, AU (AS142064) | ~132.5 ms | 17 | 0.0% | via Global Secure Layer (AS7578) / Lumen (AS3356) / NTT (AS2914) |
| **Oceania** | Auckland, NZ (AS61138) | ~143.4 ms | 14 | 0.0% | via AS55850 / Lumen (AS3356) / NTT (AS2914) |
| **North America** | Phoenix, US (AS31898) | ~161.2 ms | 11 | 0.0% | via NTT (AS2914) |
| **North America** | Buffalo, US (AS36352) | ~164.9 ms | 16 | 0.0% | via Arelion (AS1299) / NTT (AS2914) |
| **Asia** | Singapore, SG (AS59253) | ~171.8 ms | 13 | 0.0% | via Cogent (AS174) / NTT (AS2914) |
| **Europe** | Frankfurt, DE (AS31898) | ~240.9 ms | 12 | 0.0% | via NTT (AS2914) |
| **Europe** | Nuremberg, DE (AS24940) | ~246.7 ms | 17 | 0.0% | via NTT (AS2914) |
| **Europe** | Falkenstein, DE (AS24940) | ~258.2 ms | 17 | 0.0% | via NTT (AS2914) |
| **Europe** | Helsinki, FI (AS24940) | ~265.1 ms | 18 | 0.0% | via NTT (AS2914) |
| **Africa** | Lagos, NG (AS214354) | ~326.4 ms | 14 | 0.0% | via Workonline (AS37271) / NTT (AS2914) |
| **Africa** | Johannesburg, ZA (AS60068) | ~361.2 ms | 16 | 0.0% | via Cogent (AS174) / NTT (AS2914) |
| **Africa** | Cape Town, ZA (AS37053) | ~377.5 ms | 17 | 0.0% | via Telkom SA (AS5713) / NTT (AS2914) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Tokyo sees **~6.2 ms** via IIJ (AS2497) → NTT OCN (AS4713); Asian and Oceania probes span **~6–172 ms**.
* **Europe**: Probes observe **~241–265 ms** RTT, mainly via **NTT (AS2914)**&#8203; → **NTT OCN (AS4713)**&#8203;.
* **North America & Africa**: North America sees **~109–165 ms** via **NTT (AS2914) / Arelion (AS1299)**&#8203;; Africa ranges **~326–378 ms** via **NTT (AS2914) / Workonline (AS37271) / Cogent (AS174)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to NTT OCN `202.34.90.254` recorded 0.0% end-target loss; KDDI and SoftBank returned 16 and 16 complete traces with 0 and 0 low-sample loss event(s) respectively. Any single-packet drop (1 of 3 ICMP packets = 33.3%) or `(waiting for reply)` intermediate hop typically reflects ICMP rate limiting or router filtering rather than an outage; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Japan's Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the three domestic carriers as a routing sanity check:

| Source Region | Probe Location | NTT OCN `202.34.90.254` (AS4713) | KDDI `36.8.0.1` (AS2516) | SoftBank `60.128.0.1` (AS17676) |
| :--- | :--- | :--- | :--- | :--- |
| Asia | Tokyo, JP (AS3258) | ~6.2 ms | ~10.3 ms | ~29.4 ms |
| Oceania | Sydney, AU (AS31898) | ~105.2 ms | ~217.9 ms | ~174.8 ms |
| North America | Los Angeles, US (AS36352) | ~109.0 ms | ~113.5 ms | ~126.8 ms |
| Oceania | Sydney, AU (AS142064) | ~132.5 ms | ~107.0 ms | ~125.0 ms |
| Oceania | Auckland, NZ (AS61138) | ~143.4 ms | ~149.0 ms | ~158.7 ms |
| North America | Buffalo, US (AS36352) | ~164.9 ms | ~160.1 ms | ~194.9 ms |
| Europe | Frankfurt, DE (AS31898) | ~240.9 ms | ~258.6 ms | ~261.5 ms |
| Europe | Falkenstein, DE (AS24940) | ~258.2 ms | ~275.2 ms | ~281.2 ms |
| Europe | Helsinki, FI (AS24940) | ~265.1 ms | ~285.7 ms | ~298.3 ms |
| Africa | Lagos, NG (AS214354) | ~326.4 ms | ~320.6 ms | ~393.4 ms |

Median across complete traces per carrier (16 / 16 / 16 respectively, 10 probes shared by all three runs): **NTT OCN ~168.4 ms**, KDDI ~189.0 ms, SoftBank ~189.9 ms. These are three distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# NTT OCN / NTT Docomo Business (AS4713)
ping -c 10 202.34.90.254
mtr -rwzc 50 202.34.90.254

# KDDI (AS2516)
ping -c 10 36.8.0.1
mtr -rwzc 50 36.8.0.1

# SoftBank (AS17676)
ping -c 10 60.128.0.1
mtr -rwzc 50 60.128.0.1

# Globalping from World
globalping mtr 202.34.90.254 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 202.34.90.254
tracert -d 202.34.90.254
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"202.34.90.254","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Tokyo, JP (AS3258) -> 202.34.90.254 | Avg: 6.2 ms | Hops: 13 | Loss: 0.0%
11. AS4713 122.1.245.113 (122.1.245.113)         0.0%    0   3  2.3    0.1   0.1
12. AS4713 122.1.245.102 (122.1.245.102)         0.0%    0   3  3.4    1.6   0.9
13. AS4713 202.34.90.254 (202.34.90.254)         0.0%    0   3  6.2    4.2   2.5
# Sydney, AU (AS31898) -> 202.34.90.254 | Avg: 105.2 ms | Hops: 11 | Loss: 0.0%
 9. AS2914  61.213.146.70 (61.213.146.70)                           0.0%    0   3 101.2    0.1   0.1
10. AS4713  122.1.245.102 (122.1.245.102)                           0.0%    0   3 101.4    0.1   0.0
11. AS4713  202.34.90.254 (202.34.90.254)                           0.0%    0   3 105.2    3.8   2.4
# Frankfurt, DE (AS31898) -> 202.34.90.254 | Avg: 240.9 ms | Hops: 12 | Loss: 0.0%
10. AS2914  61.213.146.86 (61.213.146.86)                                  0.0%    0   3 237.0    0.1   0.1
11. AS4713  122.28.104.10 (122.28.104.10)                                  0.0%    0   3 238.7    0.8   0.5
12. AS4713  202.34.90.254 (202.34.90.254)                                  0.0%    0   3 240.9    0.1   0.1
# Los Angeles, US (AS36352) -> 202.34.90.254 | Avg: 109.0 ms | Hops: 13 | Loss: 0.0%
11. AS2914  61.213.146.62 (61.213.146.62)                           0.0%    0   3 105.3    0.0   0.0
12. AS4713  122.28.104.10 (122.28.104.10)                           0.0%    0   3 108.7    0.1   0.1
13. AS4713  202.34.90.254 (202.34.90.254)                           0.0%    0   3 109.0    1.0   0.9
```

## FAQ

### Who is a Japan dedicated server best suited for?
Ideal for businesses targeting users in Japan and Northeast Asia, workloads requiring Japanese data residency, and latency-sensitive services (fintech, gaming, e-commerce, media delivery) that benefit from NTT Tokyo Data Center connectivity and direct access to Japan's major domestic carriers (~6–172 ms across Asian and Oceania probes to NTT OCN's domestic network, and ~241–265 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 202.34.90.254`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Japan Dedicated Server page](https://www.gowebing.com/japan-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
 
