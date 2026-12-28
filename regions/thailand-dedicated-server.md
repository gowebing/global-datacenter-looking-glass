# Thailand Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Thailand.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Thailand's two largest local telecom operators — **AIS / Advanced Info Service PCL (AIS Fibre)**&#8203; (`49.228.5.1`, AS133481, Bangkok, `lo0.cgn01.tls1.myaisfibre.com`) and **True Corporation / True Internet Co., Ltd.** (`119.46.0.1`, AS7470, Bangkok, `lo10.node254-97.ttw.net.trueinternet.co.th`) — and **our Thailand data center (Bangkok River Data Center, Rama IX Road, Huai Khwang, Bangkok, Thailand) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, PTR, ip-api geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Thailand dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Thailand (Bangkok River Data Center at Rama IX Road, Huai Khwang, Bangkok, Thailand, serving Bangkok and the wider Southeast Asia region) |
| **Test IP (IPv4)**&#8203; | AIS `49.228.5.1` (AS133481) · True Internet `119.46.0.1` (AS7470) |
| **Details & Pricing** | [Gowebing Thailand Dedicated Server](https://www.gowebing.com/thailand-dedicated-server) |
| **Upstream / Peering** | Our Thailand data center is located with the country's two largest local carriers, **AIS / Advanced Info Service (AS133481)**&#8203; and **True Corporation / True Internet (AS7470)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: AIS's international arm SBN-IIG / AWN-IIG (AS45430), True International Gateway (AS38082), Leaseweb Singapore (AS59253), xTom Japan (AS3258), RETN (AS9002), SG.GS (AS24482), Cogent (AS174), Arelion (AS1299), NTT (AS2914), IIJ (AS2497), Orange (AS5511), Telecom Egypt (AS8452), Bharti Airtel (AS9498), Flag Telecom (AS15412), Telstra (AS1221), Telstra Global (AS4637), Vocus (AS4826), Telekom Malaysia (AS4788), TM / GE-PEERING (AS7473), Global Secure Layer (AS7578), Megaport (AS49915), SEACOM (AS37100), Liquid Intelligent Technologies (AS37153), Workonline (AS37271), China Mobile International (AS58453), UFINET (AS52468) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all six published Thailand plans ($249–$479/month); Intel Xeon E3-1230 (8 GB / 16 GB RAM), E5-2620X2 (32 GB / 64 GB RAM) and E5-2680X2 (64 GB / 128 GB RAM) CPUs with 1 TB SATA storage |
| **DDoS Protection** | Optional edge DDoS mitigation on every Thailand server; firewall and intrusion detection system included, with customer portal for firewall rules, null routing, IP management and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA (99.99% uptime stated on the site banner); redundant city utility power, N+2 UPS configuration with standby diesel generators, precision air conditioning with cold aisle containment, early smoke detection and clean-agent fire suppression, biometric access control, 24/7 on-site security and continuous CCTV; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows AIS `49.228.5.1` (AS133481): 16 of 16 probes completed a full trace to the target; median latency ~204.4 ms, min ~37.1 ms (Singapore), max ~364.5 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS59253) | ~37.1 ms | 10 | 0.0% | via SBN-IIG / AWN-IIG (AS45430) |
| **Asia** | Tokyo, JP (AS3258) | ~104.6 ms | 12 | 0.0% | via RETN (AS9002) / SBN-IIG / AWN-IIG (AS45430) |
| **Oceania** | Sydney, AU (AS31898) | ~127.1 ms | 15 | 0.0% | via Telstra (AS1221) / Telstra Global (AS4637) / SBN-IIG / AWN-IIG (AS45430) |
| **Oceania** | Sydney, AU (AS142064) | ~127.7 ms | 14 | 0.0% | via Global Secure Layer (AS7578) / SBN-IIG / AWN-IIG (AS45430) |
| **Oceania** | Auckland, NZ (AS61138) | ~151.9 ms | 15 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) / SBN-IIG / AWN-IIG (AS45430) |
| **Europe** | Frankfurt, DE (AS31898) | ~190.4 ms | 10 | 0.0% | via SG.GS (AS24482) / SBN-IIG / AWN-IIG (AS45430) |
| **Europe** | Falkenstein, DE (AS24940) | ~200.3 ms | 15 | 0.0% | via SBN-IIG / AWN-IIG (AS45430) |
| **Europe** | Nuremberg, DE (AS24940) | ~203.0 ms | 13 | 0.0% | via SBN-IIG / AWN-IIG (AS45430) |
| **North America** | Los Angeles, US (AS36352) | ~205.8 ms | 14 | 0.0% | via Cogent (AS174) / SBN-IIG / AWN-IIG (AS45430) |
| **Europe** | Helsinki, FI (AS24940) | ~218.3 ms | 13 | 0.0% | via SBN-IIG / AWN-IIG (AS45430) |
| **Africa** | Cairo, EG (AS136907) | ~220.9 ms | 17 | 0.0% | via Telecom Egypt (AS8452) / Orange (AS5511) / SBN-IIG / AWN-IIG (AS45430) |
| **Asia** | Mumbai, IN (AS31898) | ~232.4 ms | 12 | 0.0% | via Bharti Airtel (AS9498) / Flag Telecom (AS15412) / SBN-IIG / AWN-IIG (AS45430) |
| **North America** | Buffalo, US (AS36352) | ~268.5 ms | 18 | 0.0% | via Cogent (AS174) / SBN-IIG / AWN-IIG (AS45430) |
| **North America** | Montreal, CA (AS16276) | ~275.8 ms | 16 | 0.0% | via SBN-IIG / AWN-IIG (AS45430) |
| **Africa** | Lagos, NG (AS214354) | ~303.1 ms | 11 | 0.0% | via Workonline (AS37271) / RETN (AS9002) / SBN-IIG / AWN-IIG (AS45430) |
| **Africa** | Johannesburg, ZA (AS395092) | ~364.5 ms | 9 | 0.0% | via SBN-IIG / AWN-IIG (AS45430) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore, SG sees **~37.1 ms** via SBN-IIG / AWN-IIG (AS45430) → AIS (AS133481); Asian and Oceania probes span **~37–232 ms** (Tokyo ~104.6 ms, Sydney ~127.1 ms) mainly via **Global Secure Layer (AS7578) / RETN (AS9002) / Telstra (AS1221) / Telstra Global (AS4637)**&#8203;.
* **Europe**: European probes observe **~190–218 ms** (Frankfurt ~190.4 ms, Nuremberg ~203.0 ms) via **SG.GS (AS24482)**&#8203; → AIS's international arm SBN-IIG / AWN-IIG (AS45430).
* **North America & Africa**: North America sees **~206–276 ms** (Los Angeles ~205.8 ms, Buffalo ~268.5 ms) via **Cogent (AS174)**&#8203;; Africa ranges **~221–364 ms** (Cairo ~220.9 ms, Lagos ~303.1 ms) via **Telecom Egypt (AS8452) / Orange (AS5511) / Workonline (AS37271) / RETN (AS9002)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to AIS `49.228.5.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For True `119.46.0.1`, 16 of 16 probes completed a trace (median ~191.6 ms) with 0 loss events. Isolated `(waiting for reply)` hops or single-packet drops on intermediate routers are normal ICMP rate limiting in both networks; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Thailand's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two local carriers that host our Thailand data center as a routing sanity check:

| Source Region | Probe Location | AIS `49.228.5.1` (AS133481) | True Internet `119.46.0.1` (AS7470) |
| :--- | :--- | :--- | :--- |
| Asia | Singapore, SG (AS59253) | ~37.1 ms | — |
| Asia | Tokyo, JP (AS3258) | ~104.6 ms | ~102.4 ms |
| Oceania | Sydney, AU (AS31898) | ~127.1 ms | ~115.9 ms |
| Oceania | Sydney, AU (AS142064) | ~127.7 ms | ~120.3 ms |
| Oceania | Auckland, NZ (AS61138) | ~151.9 ms | ~146.3 ms |
| Europe | Frankfurt, DE (AS31898) | ~190.4 ms | ~193.6 ms |
| Europe | Falkenstein, DE (AS24940) | ~200.3 ms | ~189.5 ms |
| Europe | Nuremberg, DE (AS24940) | ~203.0 ms | — |
| North America | Los Angeles, US (AS36352) | ~205.8 ms | ~202.1 ms |
| Europe | Helsinki, FI (AS24940) | ~218.3 ms | ~212.6 ms |
| Africa | Cairo, EG (AS136907) | ~220.9 ms | ~221.6 ms |
| Asia | Mumbai, IN (AS31898) | ~232.4 ms | ~101.0 ms |
| North America | Buffalo, US (AS36352) | ~268.5 ms | ~258.5 ms |
| North America | Montreal, CA (AS16276) | ~275.8 ms | — |
| Africa | Lagos, NG (AS214354) | ~303.1 ms | ~287.4 ms |
| Africa | Johannesburg, ZA (AS395092) | ~364.5 ms | — |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **AIS ~204.4 ms**, **True Internet ~191.6 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# AIS / Advanced Info Service (AS133481)
ping -c 10 49.228.5.1
mtr -rwzc 50 49.228.5.1

# True Internet / True Corporation (AS7470)
ping -c 10 119.46.0.1
mtr -rwzc 50 119.46.0.1

# Globalping from World
globalping mtr 49.228.5.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 49.228.5.1
tracert -d 49.228.5.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"49.228.5.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Singapore, SG (AS59253) -> 49.228.5.1 | Avg: 37.1 ms | Hops: 10 | Loss: 0.0%
 8. AS45430  119.31.0.6 (119.31.0.6)                                 0.0%    0   3 26.4    0.1   0.1
 9. AS133481 ae14.bgw02j.tls1.myaisfibre.com (49.228.5.67)           0.0%    0   3 26.4    0.1   0.1
10. AS133481 lo0.cgn01.tls1.myaisfibre.com (49.228.5.1)              0.0%    0   3 37.1    7.0   4.6
# Frankfurt, DE (AS31898) -> 49.228.5.1 | Avg: 190.4 ms | Hops: 10 | Loss: 0.0%
 8. AS45430  49.231.71.164 (49.231.71.164)                    0.0%    0   3 185.7   12.0   7.0
 9. AS133481 ae14.bgw02j.tls1.myaisfibre.com (49.228.5.67)    0.0%    0   3 179.4    0.8   0.5
10. AS133481 lo0.cgn01.tls1.myaisfibre.com (49.228.5.1)       0.0%    0   3 190.4    4.9   5.4
# Los Angeles, US (AS36352) -> 49.228.5.1 | Avg: 205.8 ms | Hops: 14 | Loss: 0.0%
12. AS45430  49.231.45.216 (49.231.45.216)                            0.0%    0   3 193.6    4.9   3.0
13. AS133481 ae15.bgw01j.tls1.myaisfibre.com (49.228.5.69)            0.0%    0   3 195.3    0.1   0.1
14. AS133481 lo0.cgn01.tls1.myaisfibre.com (49.228.5.1)               0.0%    0   3 205.8    5.9   6.8
# Cairo, EG (AS136907) -> 49.228.5.1 | Avg: 220.9 ms | Hops: 17 | Loss: 0.0%
15. AS45430  119.31.0.6 (119.31.0.6)                          0.0%    0   3 210.5    0.1   0.1
16. AS133481 ae14.bgw02j.tls1.myaisfibre.com (49.228.5.67)    0.0%    0   3 210.4    0.2   0.1
17. AS133481 lo0.cgn01.tls1.myaisfibre.com (49.228.5.1)       0.0%    0   3 220.9    7.1   4.6
```

## FAQ

### Who is a Thailand dedicated server best suited for?
Ideal for businesses targeting users in Thailand and Southeast Asia, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across AIS and True (~37–232 ms across Asian and Oceania probes to AIS's network, and ~190–218 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 AIS traces and all 16 True Internet traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 49.228.5.1` or `mtr -rwzc 50 119.46.0.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Thailand Dedicated Server page](https://www.gowebing.com/thailand-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
