# Vietnam Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Vietnam.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; All benchmark targets are IP addresses of Vietnam's three largest domestic telecom operators — **Viettel** (`171.244.232.16`, AS7552, Hanoi, `dynamic-ip-adsl.viettel.vn`), **VNPT** (`123.31.36.235`, AS135905, Hanoi, `static.vnpt.vn`) and **MobiFone** (`42.1.64.1`, AS131429, Hanoi). Each address is live and ICMP-responsive, geolocated in Vietnam, and its origin ASN was verified via [RIPEstat prefix-overview](https://stat.ripe.net/data/prefix-overview/data.json?resource=171.244.232.16) and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Vietnam dedicated server page does not publish its own Test IP, so these three local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Vietnam (Ho Chi Minh City; VNPT IDC Tan Thuan, Lot VA, 02C-03A, Road 24, Tan Thuan Export Processing Zone, District 7) |
| **Test IP (IPv4)**&#8203; | Viettel `171.244.232.16` (AS7552) · VNPT `123.31.36.235` (AS135905) · MobiFone `42.1.64.1` (AS131429) |
| **Details & Pricing** | [Gowebing Vietnam Dedicated Server](https://www.gowebing.com/vietnam-dedicated-server) |
| **Upstream / Peering** | High-capacity BGP multi-carrier backbone with direct access to Vietnam's national backbone and local Internet exchanges; 25 IX peering points and 36 PoPs across the Gowebing network, 5.5 Tbps available capacity. Measured domestic carriers: Viettel (AS7552), VNPT (AS45899 / AS135905), MobiFone (AS131429), with observed transit Cogent (AS174), NTT (AS2914), Lumen (AS3356), PCCW Global (AS3491), Arelion (AS1299), Zenlayer (AS4229), Tata (AS6453) and GTT (AS3257) |
| **Port / Bandwidth** | 100 Mbps committed bandwidth with dedicated port per published Vietnam plan ($219–$439/month); Dell / Supermicro enterprise hardware with Intel Xeon / AMD EPYC CPUs, DDR4/DDR5 memory and SSD, U.2 or NVMe storage |
| **DDoS Protection** | Optional edge DDoS mitigation on every Vietnam server; customer-portal firewall rules and null routes; free firewall and intrusion detection system |
| **Routing / SLA** | 99.99% uptime SLA (VNPT IDC Tan Thuan) and 100% network & power uptime SLA on dedicated servers; Tier III carrier-grade facility with capacity for up to 750 racks, dual independent city power feeds, N+1 modular UPS, redundant generators, cold aisle containment, VESDA and FM200 fire suppression, biometric access and 24/7 CCTV; dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 3 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Viettel `171.244.232.16` (AS7552): all 16 probes reached the target with 0.0% end-target loss; median latency ~207.1 ms, min ~49.5 ms (Singapore), max ~362.6 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS16276) | ~49.5 ms | 17 | 0.0% | via Zenlayer (AS4229) |
| **Asia** | Tokyo, JP (AS3258) | ~64.2 ms | 10 | 0.0% | Direct / unlabeled hops |
| **Oceania** | Sydney, AU (AS142064) | ~132.3 ms | 18 | 0.0% | via Global Secure Layer (AS7578) / Zenlayer (AS4229) |
| **Oceania** | Sydney, AU (AS31898) | ~133.0 ms | 9 | 0.0% | via Cogent (AS174) |
| **Oceania** | Auckland, NZ (AS61138) | ~160.3 ms | 17 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **Asia** | Mumbai, IN (AS31898) | ~200.9 ms | 12 | 0.0% | via Bharti Airtel (AS9498) |
| **North America** | Los Angeles, US (AS36352) | ~201.0 ms | 13 | 0.0% | via Cogent (AS174) |
| **Europe** | Frankfurt, DE (AS31898) | ~202.5 ms | 13 | 0.0% | via NTT (AS2914) |
| **Europe** | Nuremberg, DE (AS24940) | ~211.7 ms | 18 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Europe** | Falkenstein, DE (AS24940) | ~213.5 ms | 19 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Africa** | Cairo, EG (AS136907) | ~235.4 ms | 16 | 0.0% | via Cogent (AS174) |
| **North America** | Kansas City, US (AS32097) | ~252.0 ms | 18 | 0.0% | via Nocix (AS33387) / Cogent (AS174) |
| **Europe** | Helsinki, FI (AS24940) | ~287.5 ms | 16 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Africa** | Lagos, NG (AS214354) | ~294.6 ms | 17 | 0.0% | via Workonline (AS37271) / NTT (AS2914) |
| **North America** | Buffalo, US (AS36352) | ~304.3 ms | 20 | 0.0% | via Cogent (AS174) |
| **Africa** | Johannesburg, ZA (AS60068) | ~362.6 ms | 10 | 0.0% | Direct / unlabeled hops |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore sees **~49.5 ms** via OVH (AS16276) / Zenlayer (AS4229) → Viettel (AS7552); Tokyo ~64.2 ms via xTom Japan (AS3258), Mumbai ~200.9 ms via Bharti Airtel (AS9498); Sydney and Auckland sit at **~132–160 ms**.
* **Europe**: Probes observe **~202–288 ms** RTT, mainly via **Lumen (AS3356)**&#8203; → **PCCW Global (AS3491)**&#8203; → **Gateway Communications (AS31713)**&#8203; → **Viettel (AS7552)**&#8203;, or NTT (AS2914) / Cogent (AS174) direct.
* **North America & Africa**: North America sees **~201–304 ms** via Cogent (AS174) and NTT (AS2914); Africa ranges **~235–363 ms**, with Cairo ~235.4 ms via Cogent (AS174) and Lagos / Johannesburg ~295–363 ms via Workonline (AS37271), NTT (AS2914) and CDN77 / Datacamp (AS60068).
* **Loss Interpretation**: All 16 probes to Viettel `171.244.232.16` recorded 0.0% target loss, as did the VNPT and MobiFone runs (16 and 16 complete traces respectively). Any `(waiting for reply)` intermediate hop typically reflects ICMP rate limiting; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Vietnam's Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the three domestic carriers as a routing sanity check:

| Source Region | Probe Location | Viettel `171.244.232.16` (AS7552) | VNPT `123.31.36.235` (AS135905) | MobiFone `42.1.64.1` (AS131429) |
| :--- | :--- | :--- | :--- | :--- |
| Asia | Tokyo, JP (AS3258) | ~64.2 ms | ~76.0 ms | ~67.2 ms |
| Oceania | Sydney, AU (AS142064) | ~132.3 ms | ~147.8 ms | ~151.9 ms |
| Oceania | Sydney, AU (AS31898) | ~133.0 ms | ~143.4 ms | ~150.1 ms |
| Oceania | Auckland, NZ (AS61138) | ~160.3 ms | ~176.7 ms | ~251.2 ms |
| Asia | Mumbai, IN (AS31898) | ~200.9 ms | ~105.4 ms | ~197.5 ms |
| North America | Los Angeles, US (AS36352) | ~201.0 ms | ~172.2 ms | ~227.9 ms |
| Europe | Frankfurt, DE (AS31898) | ~202.5 ms | ~209.5 ms | ~300.0 ms |
| Europe | Falkenstein, DE (AS24940) | ~213.5 ms | ~218.3 ms | ~207.1 ms |
| Africa | Cairo, EG (AS136907) | ~235.4 ms | ~302.9 ms | ~312.1 ms |
| Europe | Helsinki, FI (AS24940) | ~287.5 ms | ~266.8 ms | ~215.4 ms |
| Africa | Lagos, NG (AS214354) | ~294.6 ms | ~325.2 ms | ~362.5 ms |
| North America | Buffalo, US (AS36352) | ~304.3 ms | ~261.3 ms | ~227.8 ms |

Median across all 16 probes per carrier: **Viettel ~207.1 ms**, VNPT ~213.9 ms, MobiFone ~221.6 ms (12 probes shared by all three runs). These are three distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Viettel (AS7552)
ping -c 10 171.244.232.16
mtr -rwzc 50 171.244.232.16

# VNPT (AS135905)
ping -c 10 123.31.36.235
mtr -rwzc 50 123.31.36.235

# MobiFone (AS131429)
ping -c 10 42.1.64.1
mtr -rwzc 50 42.1.64.1

# Globalping from World
globalping mtr 171.244.232.16 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 171.244.232.16
tracert -d 171.244.232.16
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"171.244.232.16","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Singapore, SG (AS16276) -> 171.244.232.16 | Avg: 49.5 ms | Hops: 17 | Loss: 0.0%
15. AS7552  localhost (27.68.255.61)                         0.0%    0   3 60.2    0.5   0.3
16. AS7552  localhost (27.68.229.146)                        0.0%    0   3 57.0    0.3   0.2
17. AS7552  dynamic-adsl.viettel.vn (171.244.232.16)         0.0%    0   3 49.5    0.4   0.3

# Tokyo, JP (AS3258) -> 171.244.232.16 | Avg: 64.2 ms | Hops: 10 | Loss: 0.0%
 8. AS7552 localhost (27.68.232.19)                       0.0%    0   3 68.6    0.9   0.5
 9. AS7552 localhost (27.68.229.218)                      0.0%    0   3 69.9    0.4   0.3
10. AS7552 dynamic-ip-adsl.viettel.vn (171.244.232.16)    0.0%    0   3 64.2    0.0   0.0

# Frankfurt, DE (AS31898) -> 171.244.232.16 | Avg: 202.5 ms | Hops: 13 | Loss: 0.0%
11. AS7552  localhost (27.68.255.61)                                       0.0%    0   3 201.7    0.1   0.1
12. AS7552  localhost (27.68.229.146)                                      0.0%    0   3 202.8    0.1   0.1
13. AS7552  dynamic-ip-adsl.viettel.vn (171.244.232.16)                    0.0%    0   3 202.5    0.3   0.3

# Los Angeles, US (AS36352) -> 171.244.232.16 | Avg: 201.0 ms | Hops: 13 | Loss: 0.0%
11. AS7552  localhost (27.68.255.65)                                 0.0%    0   3 209.6    0.8   0.5
12. AS7552  localhost (27.68.229.222)                                0.0%    0   3 206.2    0.4   0.3
13. AS7552  dynamic-adsl.viettel.vn (171.244.232.16)                 0.0%    0   3 201.0    0.0   0.0
```

## FAQ

### Who is a Vietnam dedicated server best suited for?
Ideal for businesses targeting users in Vietnam and Southeast Asia, workloads requiring Vietnamese data residency, and latency-sensitive services (fintech, local e-commerce, gaming, media delivery) that benefit from direct national backbone access and regional peering (~50–201 ms across Asian and Oceania probes to Viettel's domestic network, and ~202–288 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 171.244.232.16`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Vietnam Dedicated Server page](https://www.gowebing.com/vietnam-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
