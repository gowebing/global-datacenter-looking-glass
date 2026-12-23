# Hong Kong Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Hong Kong, China.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 23, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; All benchmark targets are IP addresses of Hong Kong, China's three largest domestic telecom operators by announced IPv4 space — **HKT / PCCW** (`218.250.128.1`, AS4760, Netvigator gateway), **HKBN** (`203.80.96.8`, AS9269, `ns1.hkbn.net`) and **HGC Global Communications** (`218.189.128.1`, AS9304). Each address is live and ICMP-responsive, geolocated in Hong Kong, and its origin ASN was verified via [RIPEstat prefix-overview](https://stat.ripe.net/data/prefix-overview/data.json?resource=218.250.128.1) and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Hong Kong dedicated server page does not publish its own Test IP, so these three local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Hong Kong, China (Kowloon Bay; Hong Kong Metro Data Center, 9 Wang Kwong Road, Kowloon Bay, Kowloon) |
| **Test IP (IPv4)**&#8203; | HKT `218.250.128.1` (AS4760) · HKBN `203.80.96.8` (AS9269) · HGC `218.189.128.1` (AS9304) |
| **Details & Pricing** | [Gowebing Hong Kong Dedicated Server](https://www.gowebing.com/hongkong-dedicated-server) |
| **Upstream / Peering** | Multiple carriers and local Internet exchanges (HKIX) with low-latency connectivity to mainland China and Asia-Pacific; 25 IX peering points and 36 PoPs across the Gowebing network, 5.5 Tbps available capacity. Measured domestic carriers: HKT (AS4760) / PCCW Global (AS3491), HKBN (AS9269), HGC (AS9304), with observed transit Lumen (AS3356), Cogent (AS174), Arelion (AS1299), NTT (AS2914), Tata (AS6453), Telstra Global (AS4637) and GTT (AS3257) |
| **Port / Bandwidth** | 5 Mbps committed bandwidth per published Hong Kong plan (upgradeable); Dell / Supermicro enterprise hardware with Intel Xeon / AMD EPYC CPUs, DDR4/DDR5 memory and SSD / U.2 / NVMe storage |
| **DDoS Protection** | Optional edge DDoS mitigation on every Hong Kong server; customer-portal firewall rules and null-route controls; free firewall & intrusion detection system |
| **Routing / SLA** | 100% network and power uptime SLA (99.99% data center uptime SLA); dual independent city power feeds, N+1 UPS, standby diesel generators, cold aisle containment, VESDA and FM200 fire suppression; dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 23, 2026; 16 global probes, 3 packets/hop, 3 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 23, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows HKT `218.250.128.1` (AS4760): all 16 probes reached the target with 0.0% end-target loss; median latency ~175.2 ms, min ~38.9 ms (Singapore), max ~355.7 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS8888) | ~38.9 ms | 16 | 0.0% | via Global Secure Layer (AS7578) |
| **Asia** | Tokyo, JP (AS3258) | ~52.0 ms | 14 | 0.0% | via SoftBank (AS17676) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Asia** | Mumbai, IN (AS31898) | ~92.5 ms | 9 | 0.0% | via Bharti Airtel (AS9498) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Oceania** | Sydney, AU (AS142064) | ~130.3 ms | 14 | 0.0% | via Global Secure Layer (AS7578) |
| **Oceania** | Sydney, AU (AS31898) | ~150.6 ms | 9 | 0.0% | via Cogent (AS174) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **North America** | Los Angeles, US (AS36352) | ~150.7 ms | 11 | 0.0% | via HostWinds (AS54290) / Arelion (AS1299) / PCCW Global (AS3491) |
| **Oceania** | Auckland, NZ (AS61138) | ~154.3 ms | 15 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **North America** | San Jose, US (AS31898) | ~158.2 ms | 8 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Europe** | Frankfurt, DE (AS31898) | ~192.3 ms | 9 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Europe** | Falkenstein, DE (AS24940) | ~210.7 ms | 14 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Europe** | Nuremberg, DE (AS24940) | ~216.6 ms | 16 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **North America** | Buffalo, US (AS36352) | ~231.4 ms | 12 | 0.0% | via Arelion (AS1299) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Europe** | Helsinki, FI (AS24940) | ~291.6 ms | 14 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Africa** | Lagos, NG (AS214354) | ~306.3 ms | 12 | 0.0% | via Workonline (AS37271) / Cogent (AS174) / PCCW Global (AS3491) |
| **Africa** | Cape Town, ZA (AS37053) | ~353.7 ms | 13 | 0.0% | via Telkom SA (AS5713) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Africa** | Johannesburg, ZA (AS37153) | ~355.7 ms | 13 | 0.0% | via AfricaINX (AS37179) / BICS (AS6774) / PCCW Global (AS3491) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore sees **~38.9 ms** via xTom (AS8888) / Global Secure Layer (AS7578) → HKT (AS4760); Tokyo ~52.0 ms via SoftBank (AS17676) / PCCW Global (AS3491) and Mumbai ~92.5 ms via Bharti Airtel (AS9498) / PCCW Global (AS3491); Sydney and Auckland sit at **~130–154 ms**.
* **Europe**: Probes observe **~192–292 ms** RTT, mainly via **Lumen (AS3356)**&#8203; → **PCCW Global (AS3491)**&#8203; → **Gateway Communications (AS31713)**&#8203; → **HKT (AS4760)**&#8203;.
* **North America & Africa**: North America sees **~151–231 ms** via Arelion (AS1299), Lumen (AS3356), Cogent (AS174) and PCCW Global (AS3491); Africa is **~306–356 ms** via Cogent (AS174), Orange (AS5511), Tata (AS6453) and BICS (AS6774) → PCCW Global (AS3491) → HKT (AS4760).
* **Loss Interpretation**: All 16 probes to HKT `218.250.128.1` recorded 0.0% target loss, as did the HKBN and HGC runs (16 and 16 valid probe traces respectively). Any `(waiting for reply)` intermediate hop typically reflects ICMP rate limiting; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Hong Kong's Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 23, 2026) comparing the three domestic carriers as a routing sanity check:

| Source Region | Probe Location | HKT `218.250.128.1` (AS4760) | HKBN `203.80.96.8` (AS9269) | HGC `218.189.128.1` (AS9304) |
| :--- | :--- | :--- | :--- | :--- |
| Asia | Tokyo, JP (AS3258) | ~52.0 ms | ~56.7 ms | ~56.1 ms |
| Oceania | Sydney, AU (AS142064) | ~130.3 ms | ~124.9 ms | ~140.3 ms |
| Oceania | Sydney, AU (AS31898) | ~150.6 ms | ~123.9 ms | ~142.9 ms |
| North America | Los Angeles, US (AS36352) | ~150.7 ms | ~147.8 ms | ~173.8 ms |
| Oceania | Auckland, NZ (AS61138) | ~154.3 ms | ~149.6 ms | ~150.5 ms |
| Europe | Frankfurt, DE (AS31898) | ~192.3 ms | ~268.4 ms | ~182.8 ms |
| Europe | Falkenstein, DE (AS24940) | ~210.7 ms | ~204.0 ms | ~190.7 ms |
| North America | Buffalo, US (AS36352) | ~231.4 ms | ~194.3 ms | ~218.3 ms |
| Europe | Helsinki, FI (AS24940) | ~291.6 ms | ~218.2 ms | ~213.1 ms |
| Africa | Lagos, NG (AS214354) | ~306.3 ms | ~292.4 ms | ~295.8 ms |

Median across all 16 probes per carrier: **HKT ~175.2 ms**, HKBN ~186.7 ms, HGC ~186.8 ms (10 probes shared by all three runs). These are three distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# HKT / PCCW (AS4760)
ping -c 10 218.250.128.1
mtr -rwzc 50 218.250.128.1

# HKBN (AS9269)
ping -c 10 203.80.96.8
mtr -rwzc 50 203.80.96.8

# HGC Global Communications (AS9304)
ping -c 10 218.189.128.1
mtr -rwzc 50 218.189.128.1

# Globalping from World
globalping mtr 218.250.128.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 218.250.128.1
tracert -d 218.250.128.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"218.250.128.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 23, 2026)

```text
# Singapore, SG (AS8888) -> 218.250.128.1 | Avg: 38.9 ms | Hops: 16 | Loss: 0.0%
13. AS7578 po4.hk-eqxhk1-cr2.globalsecurelayer.com (206.148.24.186)     0.0%    0   3 49.8   15.4  11.2
14. AS???  36.255.56.15 (36.255.56.15)                                 33.3%    1   2 38.6    0.0   0.0
16. AS4760 n218250128001.netvigator.com (218.250.128.1)                 0.0%    0   3 38.9    0.1   0.1

# Tokyo, JP (AS3258) -> 218.250.128.1 | Avg: 52.0 ms | Hops: 14 | Loss: 0.0%
11. AS3491 31713 Bundle-Ether46.br06.hkg05.as3491.net (63.218.214.90)    0.0%    0   3   51.6    0.1   0.1
12. AS3491 31713 hkt.hu0-1-0-1.br04.hkg05.as3491.net (63.218.145.242)    0.0%    0   3   51.9    0.1   0.1
14. AS4760       n218250128001.netvigator.com (218.250.128.1)            0.0%    0   3   52.0    0.0   0.0

# Frankfurt, DE (AS31898) -> 218.250.128.1 | Avg: 192.3 ms | Hops: 9 | Loss: 0.0%
6. AS3491 31713 TenGE0-0-1-0.br04.hkg05.as3491.net (63.218.214.130)     0.0%    0   3 172.5    0.3   0.2
7. AS3491 31713 hkt.hu0-1-0-1.br04.hkg05.as3491.net (63.218.145.242)    0.0%    0   3 183.6    0.0   0.0
9. AS4760       n218250128001.netvigator.com (218.250.128.1)            0.0%    0   3 192.3    0.1   0.1

# Los Angeles, US (AS36352) -> 218.250.128.1 | Avg: 150.7 ms | Hops: 11 | Loss: 0.0%
 5. AS1299       lax-bb1-link.ip.twelve99.net (62.115.112.238)           0.0%    0   3   1.0    0.1   0.2
 9. AS3491 31713 hkt.hu0-1-0-1.br04.hkg05.as3491.net (63.218.145.242)    0.0%    0   3 144.1    0.1   0.1
11. AS4760       n218250128001.netvigator.com (218.250.128.1)            0.0%    0   3 150.7    0.1   0.1
```

## FAQ

### Who is a Hong Kong dedicated server best suited for?
Ideal for businesses targeting users in Hong Kong, China, Guangdong / the Greater Bay Area and the wider Asia-Pacific region, workloads requiring local data residency, and latency-sensitive services (fintech, gaming, e-commerce, streaming relays) that benefit from HKIX peering and low-latency mainland China connectivity (~39–154 ms across Asian and Oceania probes to HKT's domestic network).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 218.250.128.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Hong Kong Dedicated Server page](https://www.gowebing.com/hongkong-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
