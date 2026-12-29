# Turkey Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Turkey.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; All benchmark targets are IP addresses of Turkey's three largest domestic telecom operators by announced IPv4 space — **Turk Telekom / TTNet** (`88.224.0.1`, AS9121, Ankara, `88.224.0.1.static.ttnet.com.tr`), **Turkcell** (`5.11.128.1`, AS16135, Istanbul) and **Vodafone Turkey** (`217.31.224.1`, AS15897, Istanbul, `host139350721.vodafone.com.tr`). Each address is live and ICMP-responsive, geolocated in Turkey, and its origin ASN was verified via [RIPEstat prefix-overview](https://stat.ripe.net/data/prefix-overview/data.json?resource=88.224.0.1) and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Turkey dedicated server page does not publish its own Test IP, so these three local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Turkey (data center in Turkey with native local IP resources, bridging Europe and the Middle East) |
| **Test IP (IPv4)**&#8203; | Turk Telekom `88.224.0.1` (AS9121) · Turkcell `5.11.128.1` (AS16135) · Vodafone Turkey `217.31.224.1` (AS15897) |
| **Details & Pricing** | [Gowebing Turkey Dedicated Server](https://www.gowebing.com/turkey-dedicated-server) |
| **Upstream / Peering** | Multiple carriers and local Internet exchanges with reliable connectivity bridging Europe and the Middle East; 25 IX peering points and 36 PoPs across the Gowebing network, 5.5 Tbps available capacity. Measured domestic carriers: Turk Telekom / TTNet (AS9121 / AS47331), Turkcell (AS16135 / AS34984), Vodafone Turkey (AS15897 / AS15924), with observed transit Arelion (AS1299), Lumen (AS3356), Cogent (AS174), Orange (AS5511), RETN (AS9002), NTT (AS2914) and Hurricane Electric (AS6939) |
| **Port / Bandwidth** | 100 Mbps or 1 Gbps dedicated port on all twelve published Turkey plans ($199–$519/month), with 5 / 13 / 29 IPs; AMD A4 / A6 / A8 / A10 / Phenom II and Intel Pentium / Core i3 / i5 / i7 CPUs, 8–32 GB RAM and 1 TB SATA storage |
| **DDoS Protection** | Optional edge DDoS mitigation on every Turkey server; attack traffic filtered at the network edge; customer-portal firewall rules and null routes; free firewall and intrusion detection system |
| **Routing / SLA** | 100% network and power uptime SLA; ISO certified top-tier facility with redundant utility feeds, N+1 UPS systems, backup generators and precision cooling, restricted access, CCTV and 24-hour on-site monitoring; dedicated IPMI / iKVM access, free OS installation and remote power reboots |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 3 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Turk Telekom `88.224.0.1` (AS9121): 16 of 16 probes completed a full trace to the target; median latency ~173.6 ms, min ~51.1 ms (Frankfurt), max ~319.6 ms (Auckland).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Europe** | Frankfurt, DE (AS31898) | ~51.1 ms | 9 | 0.0% | via Deutsche Telekom (AS3320) |
| **Europe** | Falkenstein, DE (AS24940) | ~53.8 ms | 11 | 0.0% | via Core-Backbone (AS201011) |
| **Europe** | Nuremberg, DE (AS24940) | ~54.6 ms | 13 | 0.0% | via Core-Backbone (AS201011) |
| **Europe** | Helsinki, FI (AS24940) | ~66.6 ms | 13 | 0.0% | via Core-Backbone (AS201011) |
| **Africa** | Cairo, EG (AS136907) | ~89.9 ms | 14 | 0.0% | via TE Data (AS8452) / Lumen (AS3356) |
| **North America** | Buffalo, US (AS36352) | ~161.7 ms | 20 | 0.0% | via Arelion (AS1299) |
| **Asia** | Mumbai, IN (AS31898) | ~168.5 ms | 8 | 0.0% | via Bharti Airtel (AS9498) |
| **Africa** | Lagos, NG (AS214354) | ~172.9 ms | 11 | 0.0% | via Workonline (AS37271) / Deutsche Telekom (AS3320) |
| **North America** | Houston, US (AS399646) | ~174.3 ms | 19 | 0.0% | via Cogent (AS174) / Arelion (AS1299) |
| **Asia** | Singapore, SG (AS16276) | ~187.2 ms | 16 | 0.0% | via NTT (AS2914) |
| **North America** | Los Angeles, US (AS36352) | ~193.0 ms | 18 | 0.0% | via Arelion (AS1299) |
| **Africa** | Johannesburg, ZA (AS61138) | ~230.2 ms | 20 | 0.0% | via Xneelo (AS37153) / AfricaINX (AS37179) / SEACOM (AS37100) |
| **Oceania** | Sydney, AU (AS142064) | ~298.5 ms | 17 | 0.0% | via Global Secure Layer (AS7578) / GTT (AS3257) |
| **Oceania** | Sydney, AU (AS31898) | ~300.1 ms | 17 | 0.0% | via Vocus (AS4826) / NTT (AS2914) |
| **Asia** | Tokyo, JP (AS3258) | ~319.0 ms | 14 | 0.0% | via IIJ (AS2497) |
| **Oceania** | Auckland, NZ (AS61138) | ~319.6 ms | 12 | 0.0% | via Cogent (AS174) / Lumen (AS3356) |
| **Mexico** | `189.240.64.1` | ~38.6 ms (LA) | ~38.6 ms (Los Angeles) / ~104.8 ms (Edmonton) | Mexico City (AS8151); Telmex / izzi peering | [Mexico Guide](regions/mexico-dedicated-server.md) · [Product Page](https://www.gowebing.com/mexico-dedicated-server) |
| **Costa Rica** | `201.200.0.1` | ~91.8 ms (LA) | ~79.5 ms (Ashburn) / ~91.8 ms (Los Angeles) | San José (AS11830); ICE / Cable Tica peering | [Costa Rica Guide](regions/costa-rica-dedicated-server.md) · [Product Page](https://www.gowebing.com/rica-dedicated-server) |

### Key Routing Observations
* **Europe & Middle East**: Nearest probe in Frankfurt sees **~51.1 ms** via Deutsche Telekom (AS3320) → Turk Telekom (AS9121); European probes span **~51–67 ms**, mainly via **Core-Backbone (AS201011) / Deutsche Telekom (AS3320)**&#8203;.
* **Asia-Pacific & Oceania**: Asian and Oceania probes observe **~168–320 ms** via **NTT (AS2914) / Bharti Airtel (AS9498) / Global Secure Layer (AS7578)**&#8203; → **Turk Telekom (AS9121)**&#8203;.
* **North America & Africa**: North America sees **~162–193 ms** via **Arelion (AS1299) / Cogent (AS174)**&#8203;; Africa ranges **~90–230 ms** via **TE Data (AS8452) / Lumen (AS3356) / Workonline (AS37271)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to Turk Telekom `88.224.0.1` recorded 0 low-sample loss event(s); Turkcell and Vodafone returned 7 and 10 complete traces to the target with 0 and 0 low-sample loss event(s) respectively. The remaining Turkcell probes stop at the carrier border `213.249.104.90` and Vodafone probes at `217.31.225.186` — typical ICMP filtering / rate limiting on carrier edge routers rather than an outage; any `(waiting for reply)` hop has the same cause. Re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Turkey's Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the three domestic carriers as a routing sanity check:

| Source Region | Probe Location | Turk Telekom `88.224.0.1` (AS9121) | Turkcell `5.11.128.1` (AS16135) | Vodafone `217.31.224.1` (AS15897) |
| :--- | :--- | :--- | :--- | :--- |
| Europe | Frankfurt, DE (AS31898) | ~51.1 ms | ~81.1 ms | ~43.5 ms |
| Europe | Falkenstein, DE (AS24940) | ~53.8 ms | — | — |
| Europe | Nuremberg, DE (AS24940) | ~54.6 ms | — | — |
| Europe | Helsinki, FI (AS24940) | ~66.6 ms | — | — |
| Africa | Cairo, EG (AS136907) | ~89.9 ms | — | — |
| North America | Buffalo, US (AS36352) | ~161.7 ms | — | ~139.1 ms |
| Asia | Mumbai, IN (AS31898) | ~168.5 ms | — | ~169.9 ms |
| Africa | Lagos, NG (AS214354) | ~172.9 ms | — | ~153.4 ms |
| North America | Houston, US (AS399646) | ~174.3 ms | — | — |
| Asia | Singapore, SG (AS16276) | ~187.2 ms | ~218.3 ms | — |
| North America | Los Angeles, US (AS36352) | ~193.0 ms | — | ~181.5 ms |
| Africa | Johannesburg, ZA (AS61138) | ~230.2 ms | — | — |
| Oceania | Sydney, AU (AS142064) | ~298.5 ms | ~333.9 ms | — |
| Oceania | Sydney, AU (AS31898) | ~300.1 ms | ~360.6 ms | ~274.2 ms |
| Asia | Tokyo, JP (AS3258) | ~319.0 ms | — | ~273.5 ms |
| Oceania | Auckland, NZ (AS61138) | ~319.6 ms | ~349.9 ms | ~303.6 ms |

Median across complete traces per carrier (16 / 7 / 10 of 16 probes respectively; `—` marks probes where the trace stopped at the carrier border under ICMP filtering): **Turk Telekom ~173.6 ms**, Turkcell ~228.4 ms, Vodafone Turkey ~175.7 ms. These are three distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Turk Telekom / TTNet (AS9121)
ping -c 10 88.224.0.1
mtr -rwzc 50 88.224.0.1

# Turkcell (AS16135)
ping -c 10 5.11.128.1
mtr -rwzc 50 5.11.128.1

# Vodafone Turkey (AS15897)
ping -c 10 217.31.224.1
mtr -rwzc 50 217.31.224.1

# Globalping from World
globalping mtr 88.224.0.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 88.224.0.1
tracert -d 88.224.0.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"88.224.0.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Frankfurt, DE (AS31898) -> 88.224.0.1 | Avg: 51.1 ms | Hops: 9 | Loss: 0.0%
7. AS9121  06-ulus-sr14s-t2-2---01-karsiyaka-sr7s-t2-2.statik.turktelekom.com.tr (212.156.121.15)    0.0%    0   3 51.3    0.1   0.0
8. AS9121  06-ulus-sr12e-t3-1---06-ulus-sr14s-t2-2.statik.turktelekom.com.tr (81.212.222.208)        0.0%    0   3 51.4    0.1   0.0
9. AS9121  88.224.0.1.static.ttnet.com.tr (88.224.0.1)                                               0.0%    0   3 51.1    0.0   0.0
# Los Angeles, US (AS36352) -> 88.224.0.1 | Avg: 193.0 ms | Hops: 18 | Loss: 0.0%
16. AS9121  06-ulus-sr14s-t2-1---06-incesu-sr7s-t2-1.statik.turktelekom.com.tr (81.212.210.104)    0.0%    0   3 195.2    0.3   0.2
17. AS9121  06-ulus-sr12e-t3-1---06-ulus-sr14s-t2-1.statik.turktelekom.com.tr (212.156.108.190)    0.0%    0   3 192.5    0.1   0.1
18. AS9121  88.224.0.1.static.ttnet.com.tr (88.224.0.1)                                            0.0%    0   3 193.0    0.1   0.1
# Falkenstein, DE (AS24940) -> 88.224.0.1 | Avg: 53.8 ms | Hops: 11 | Loss: 0.0%
 9. AS9121   06-ulus-sr14s-t2-2---00-esenyurt-idc-sr12e-t2-2.statik.turktelekom.com.tr (195.175.168.234)    0.0%    0   3 53.8    0.0   0.0
10. AS9121   06-ulus-sr12e-t3-1---06-ulus-sr14s-t2-2.statik.turktelekom.com.tr (81.212.222.208)             0.0%    0   3 54.3    0.1   0.1
11. AS9121   88.224.0.1.static.ttnet.com.tr (88.224.0.1)                                                    0.0%    0   3 53.8    0.0   0.0
# Nuremberg, DE (AS24940) -> 88.224.0.1 | Avg: 54.6 ms | Hops: 13 | Loss: 0.0%
11. AS9121   06-ulus-sr14s-t2-2---00-esenyurt-idc-sr12e-t2-2.statik.turktelekom.com.tr (195.175.168.234)    0.0%    0   3 55.7    0.1   0.1
12. AS9121   06-ulus-sr12e-t3-1---06-ulus-sr14s-t2-2.statik.turktelekom.com.tr (81.212.222.208)             0.0%    0   3 55.5    0.0   0.0
13. AS9121   88.224.0.1.static.ttnet.com.tr (88.224.0.1)                                                    0.0%    0   3 54.6    0.1   0.1
```

## FAQ

### Who is a Turkey dedicated server best suited for?
Ideal for businesses targeting users in Turkey and the surrounding Europe / Middle East region, workloads requiring Turkish data residency, and latency-sensitive services (fintech, local e-commerce, gaming, media delivery) that benefit from local carrier connectivity and routes bridging Europe and the Middle East (~168–320 ms across Asian and Oceania probes to Turk Telekom's domestic network, and ~51–67 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 88.224.0.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Turkey Dedicated Server page](https://www.gowebing.com/turkey-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
