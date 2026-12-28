# Iran Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Iran.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Iran's two largest local telecom operators — **Telecommunication Company of Iran / TCI** (`2.182.253.245`, AS58224, Tehran) and **Mobile Communication Company of Iran / MCCI (Hamrahe Aval)**&#8203; (`37.98.64.24`, AS197207, Tehran) — and **our Iran data center (Bertina Datacenter, Sattarkhan St, Hojjat St., No 8, 14547 Tehran, Iran) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses are live and ICMP-responsive, geolocated in Tehran, and their origin ASNs were verified via RIPEstat prefix-overview and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Iran dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Iran (Bertina Datacenter at Sattarkhan St, Hojjat St., No 8, 14547 Tehran, Iran, with native local IP resources serving Iran and the wider Middle East region) |
| **Test IP (IPv4)**&#8203; | Telecommunication Company of Iran / TCI `2.182.253.245` (AS58224) · Mobile Communication Company of Iran / MCCI (Hamrahe Aval) `37.98.64.24` (AS197207) |
| **Details & Pricing** | [Gowebing Iran Dedicated Server](https://www.gowebing.com/iran-dedicated-server) |
| **Upstream / Peering** | Our Iran data center is located with the country's two largest local carriers, **Telecommunication Company of Iran / TCI (AS58224)**&#8203; and **Mobile Communication Company of Iran / MCCI (Hamrahe Aval, AS197207)**&#8203;, with multiple local carrier peering links and local Internet exchanges, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Cogent (AS174), Arelion (AS1299), NTT (AS2914), GTT (AS3257), Lumen (AS3356), Telstra Global (AS4637), Orange (AS5511), TATA Communications (AS6453), Sparkle (AS6762), Hurricane Electric (AS6939), Core-Backbone (AS201011), RETN (AS9002), Global Secure Layer (AS7578), Megaport (AS49915), Hetzner (AS24940), OVH (AS16276) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all six published Iran plans ($279–$379/month); Intel i3 / i5 / E3-1230 CPUs, 4–32 GB RAM and 1 TB SATA storage |
| **DDoS Protection** | Optional DDoS mitigation available on every Iran server with attack traffic filtered at the network edge; customer portal firewall rules and null routes, plus free firewall and intrusion detection |
| **Routing / SLA** | 100% network and power uptime SLA; 99.9% uptime SLA at Bertina Datacenter with dual independent utility power feeds, N+1 modular UPS arrays, standby diesel generators, N+1 precision air conditioning, cold aisle containment, VESDA early smoke detection and clean gas fire suppression, multi-factor biometric access control and 24/7 HD CCTV |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Telecommunication Company of Iran / TCI `2.182.253.245` (AS58224): 12 of 16 probes completed a full trace to the target; median latency ~224.4 ms, min ~77.5 ms (Frankfurt), max ~371.6 ms (Auckland).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Europe** | Frankfurt, DE (AS31898) | ~77.5 ms | 13 | 0.0% | via GTT (AS3257) / Sparkle (AS6762) |
| **Europe** | Helsinki, FI (AS24940) | ~96.3 ms | 23 | 0.0% | via Arelion (AS1299) / Orange (AS5511) |
| **Europe** | Falkenstein, DE (AS24940) | ~101.6 ms | 22 | 0.0% | via Arelion (AS1299) / Orange (AS5511) |
| **North America** | Buffalo, US (AS36352) | ~181.9 ms | 16 | 0.0% | via Arelion (AS1299) / Sparkle (AS6762) |
| **North America** | Kansas City, US (AS32097) | ~191.3 ms | 23 | 0.0% | via Cogent (AS174) / Orange (AS5511) / Delta Telecom (AS29049) |
| **North America** | Los Angeles, US (AS36352) | ~219.3 ms | 19 | 0.0% | via Arelion (AS1299) / Orange (AS5511) / Delta Telecom (AS29049) |
| **Asia** | Singapore, SG (AS8888) | ~229.5 ms | 17 | 0.0% | via PCCW Global (AS3491) / Gateway Communications (AS31713) / Delta Telecom (AS29049) |
| **Oceania** | Sydney, AU (AS31898) | ~326.4 ms | 16 | 0.0% | via Cogent (AS174) / Orange (AS5511) / Delta Telecom (AS29049) |
| **Asia** | Taipei, Taiwan, China (AS3462) | ~331.4 ms | 22 | 0.0% | via HiNet USA (AS9680) / Orange (AS5511) / Delta Telecom (AS29049) |
| **Asia** | Tokyo, JP (AS3258) | ~333.7 ms | 22 | 33.3% | via IIJ (AS2497) / Orange (AS5511) / Delta Telecom (AS29049) |
| **Oceania** | Sydney, AU (AS142064) | ~349.9 ms | 20 | 0.0% | via Global Secure Layer (AS7578) / Sparkle (AS6762) |
| **Oceania** | Auckland, NZ (AS61138) | ~371.6 ms | 21 | 33.3% | via Mercury NZ (AS55850) / Lumen (AS3356) / PCCW Global (AS3491) |

### Key Routing Observations
* **Nearest & Europe**: Nearest probe in Frankfurt sees **~77.5 ms** via GTT (AS3257) / Sparkle (AS6762) → TCI (AS58224); European probes span **~78–102 ms** (Frankfurt ~77.5 ms) mainly via **Arelion (AS1299) / Orange (AS5511) / GTT (AS3257)**&#8203;.
* **Asia-Pacific & Oceania**: Asian and Oceania probes observe **~230–372 ms** (Singapore ~229.5 ms, Tokyo ~333.7 ms) via **Delta Telecom (AS29049) / Sparkle (AS6762) / Orange (AS5511)**&#8203; → **TCI (AS58224)**&#8203;.
* **North America & Africa**: North America sees **~182–219 ms** (Los Angeles ~219.3 ms) via **Arelion (AS1299) / Sparkle (AS6762) / Orange (AS5511)**&#8203;; African probes in this round stopped at the Iranian carrier border (no complete trace to TCI), while MCCI saw Cairo ~140.0 ms and Johannesburg ~252.6 ms.
* **Loss Interpretation**: 12 of 16 probes completed a full trace to TCI `2.182.253.245` (median ~224.4 ms), with 2 of those traces showing 33.3% low-sample loss (Tokyo, Auckland) and 4 probes stopping at Iranian border routers (Nuremberg, Lagos, Johannesburg, Cape Town). For MCCI `37.98.64.24`, 13 of 16 probes completed a trace (median ~239.4 ms) with 0 low-sample loss events and 3 probes stopping at the Iranian border (Tokyo, Singapore, Lagos). Carrier-border ICMP filtering is common on Iranian networks; single-packet drops (such as 33.3% out of 3 ICMP packets) reflect rate limiting rather than an outage — re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Iran's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two domestic carriers that host our Iran data center as a routing sanity check:

| Source Region | Probe Location | TCI `2.182.253.245` (AS58224) | MCCI / Hamrahe Aval `37.98.64.24` (AS197207) |
| :--- | :--- | :--- | :--- |
| Europe | Frankfurt, DE (AS31898) | ~77.5 ms | ~132.0 ms |
| Europe | Helsinki, FI (AS24940) | ~96.3 ms | ~110.7 ms |
| Europe | Falkenstein, DE (AS24940) | ~101.6 ms | ~108.6 ms |
| North America | Buffalo, US (AS36352) | ~181.9 ms | ~196.9 ms |
| North America | Kansas City, US (AS32097) | ~191.3 ms | — |
| North America | Los Angeles, US (AS36352) | ~219.3 ms | ~239.4 ms |
| Asia | Singapore, SG (AS8888) | ~229.5 ms | — |
| Oceania | Sydney, AU (AS31898) | ~326.4 ms | ~383.2 ms |
| Asia | Taipei, Taiwan, China (AS3462) | ~331.4 ms | ~369.8 ms |
| Asia | Tokyo, JP (AS3258) | ~333.7 ms | — |
| Oceania | Sydney, AU (AS142064) | ~349.9 ms | ~350.7 ms |
| Oceania | Auckland, NZ (AS61138) | ~371.6 ms | ~379.1 ms |

Median across complete traces per carrier (12 / 13 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round or whose trace did not reach the target): **TCI ~224.4 ms**, MCCI / Hamrahe Aval ~239.4 ms. These are two distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Telecommunication Company of Iran / TCI (AS58224)
ping -c 10 2.182.253.245
mtr -rwzc 50 2.182.253.245

# Mobile Communication Company of Iran / MCCI (Hamrahe Aval, AS197207)
ping -c 10 37.98.64.24
mtr -rwzc 50 37.98.64.24

# Globalping from World
globalping mtr 2.182.253.245 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 2.182.253.245
tracert -d 2.182.253.245
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"2.182.253.245","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Frankfurt, DE (AS31898) -> 2.182.253.245 | Avg: 77.5 ms | Hops: 13 | Loss: 0.0%
 6. AS6762  195.22.211.209 (195.22.211.209)              0.0%    0   3  1.1    0.0   0.0
 7. AS6762  213.144.184.57 (213.144.184.57)              0.0%    0   3 77.0    0.3   0.2
13. AS58224 2.182.253.245 (2.182.253.245)                0.0%    0   3 77.5    0.0   0.0
# Los Angeles, US (AS36352) -> 2.182.253.245 | Avg: 219.3 ms | Hops: 19 | Loss: 0.0%
11. AS29049 peering-85.132.90.238.az-ix.net (85.132.90.238)          66.7%    2   1 221.8    0.0   0.0
12. AS6762  89.221.34.71 (89.221.34.71)                               0.0%    0   3 219.6    0.0   0.0
19. AS58224 2.182.253.245 (2.182.253.245)                             0.0%    0   3 219.3    0.1   0.2
# Sydney, AU (AS31898) -> 2.182.253.245 | Avg: 326.4 ms | Hops: 16 | Loss: 0.0%
 8. AS29049 peering-85.132.90.238.az-ix.net (85.132.90.238)           0.0%    0   3 328.2    0.2   0.2
 9. AS6762  89.221.34.71 (89.221.34.71)                              66.7%    2   1 321.5    0.0   0.0
16. AS58224 2.182.253.245 (2.182.253.245)                             0.0%    0   3 326.4    0.2   0.1
# Helsinki, FI (AS24940) -> 2.182.253.245 | Avg: 96.3 ms | Hops: 23 | Loss: 0.0%
12. AS5511  193.251.156.121 (193.251.156.121)                                0.0%    0   3  8.0    0.8   0.5
14. AS5511  193.251.154.100 (193.251.154.100)                                0.0%    0   3 86.7    0.2   0.1
23. AS58224 2.182.253.245 (2.182.253.245)                                    0.0%    0   3 96.3    0.1   0.1
```

## FAQ

### Who is an Iran dedicated server best suited for?
Ideal for businesses targeting users in Iran (Tehran, Mashhad, Isfahan and nationwide) and the wider Middle East, workloads requiring Iranian data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery) that benefit from local connectivity across Telecommunication Company of Iran (TCI) and MCCI / Hamrahe Aval (~230–372 ms across Asian and Oceania probes to TCI's network, and ~78–102 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage — Iranian carrier borders apply particularly strict ICMP filtering. Always run a longer test (`mtr -rwzc 50 2.182.253.245` or `mtr -rwzc 50 37.98.64.24`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Iran Dedicated Server page](https://www.gowebing.com/iran-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
 
