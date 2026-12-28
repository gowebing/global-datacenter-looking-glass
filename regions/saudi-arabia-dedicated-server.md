# Saudi Arabia Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Saudi Arabia.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Saudi Arabia's two largest local telecom operators — **stc / Saudi Telecom Company JSC** (`176.44.0.1`, AS25019, Riyadh) and **Mobily / Etihad Etisalat Company** (`46.240.0.1`, AS35819, Khobar, Eastern Province) — and **our Saudi Arabia data center (Riyadh Horizon Data Center, King Abdullah Road, Riyadh, Saudi Arabia) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, ip-api geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Saudi Arabia dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Saudi Arabia (Riyadh Horizon Data Center at King Abdullah Road, Riyadh, Saudi Arabia, serving Riyadh and the wider Gulf region) |
| **Test IP (IPv4)**&#8203; | stc / Saudi Telecom Company `176.44.0.1` (AS25019) · Mobily `46.240.0.1` (AS35819) |
| **Details & Pricing** | [Gowebing Saudi Arabia Dedicated Server](https://www.gowebing.com/saudiarabia-dedicated-server) |
| **Upstream / Peering** | Our Saudi Arabia data center is located with the country's two largest local carriers, **stc / Saudi Telecom Company (AS25019)**&#8203; and **Mobily / Etihad Etisalat (AS35819)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Arelion (AS1299), NTT (AS2914), Cogent (AS174), Lumen (AS3356), Orange (AS5511), TATA Communications (AS6453), IIJ (AS2497), Hurricane Electric (AS6939), Vocus (AS4826), Global Secure Layer (AS7578), SEACOM (AS37100), Liquid Intelligent Technologies (AS37153), Workonline (AS37271), Megaport (AS49915), Bharti Airtel (AS9498), Globe Telecom (AS4755), Leaseweb Singapore (AS59253) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all four published Saudi Arabia plans ($659–$1,399/month); Intel Xeon E3-1230 (8 GB / 16 GB RAM) and dual E5-2620X2 (32 GB / 64 GB RAM) CPUs with 1 TB SATA storage |
| **DDoS Protection** | Optional edge DDoS mitigation on every Saudi Arabia server; firewall and intrusion detection system included, with customer portal for firewall rules, null routing, IP management and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA (99.99% uptime commitment stated for Riyadh Horizon Data Center); dual-feed utility power, industrial-grade UPS battery arrays, heavy-duty standby generators, hot aisle containment with redundant chillers, clean-agent fire suppression and early smoke detection, multi-layer ID verification, biometric scanning, 24/7 on-site security and continuous CCTV; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows stc `176.44.0.1` (AS25019): 16 of 16 probes completed a full trace to the target; median latency ~189.6 ms, min ~87.0 ms (Falkenstein), max ~351.1 ms (Auckland).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Europe** | Falkenstein, DE (AS24940) | ~87.0 ms | 13 | 0.0% | Direct / unlabeled hops |
| **Europe** | Frankfurt, DE (AS31898) | ~89.2 ms | 10 | 0.0% | via Arelion (AS1299) |
| **Europe** | Nuremberg, DE (AS197540) | ~108.1 ms | 11 | 0.0% | via Anexia (AS47147) / Arelion (AS1299) |
| **Europe** | Helsinki, FI (AS24940) | ~117.6 ms | 13 | 0.0% | Direct / unlabeled hops |
| **Africa** | Cairo, EG (AS136907) | ~122.7 ms | 14 | 0.0% | via Orange (AS5511) |
| **North America** | Buffalo, US (AS36352) | ~179.5 ms | 13 | 0.0% | via Arelion (AS1299) |
| **Asia** | Singapore, SG (AS59253) | ~181.8 ms | 11 | 0.0% | via NTT (AS2914) |
| **Asia** | Mumbai, IN (AS31898) | ~189.4 ms | 15 | 0.0% | via Globe Telecom (AS4755) / TATA Communications (AS6453) / Cogent (AS174) |
| **North America** | Kansas City, US (AS32097) | ~189.8 ms | 16 | 0.0% | via NOCIX (AS33387) / Arelion (AS1299) |
| **Africa** | Lagos, NG (AS214354) | ~204.0 ms | 14 | 0.0% | via Workonline (AS37271) / Cogent (AS174) |
| **Africa** | Johannesburg, ZA (AS61138) | ~223.5 ms | 14 | 0.0% | via Liquid Intelligent Technologies (AS37153) / Liquid Intelligent Technologies / ZA (AS37179) / Telecel / du (AS6774) |
| **North America** | Los Angeles, US (AS36352) | ~232.5 ms | 21 | 0.0% | via Cogent (AS174) |
| **Oceania** | Sydney, AU (AS31898) | ~267.3 ms | 9 | 0.0% | via Cogent (AS174) |
| **Asia** | Tokyo, JP (AS3258) | ~273.6 ms | 18 | 0.0% | via SoftBank (AS17676) / NTT (AS2914) |
| **Oceania** | Sydney, AU (AS142064) | ~314.7 ms | 17 | 0.0% | via Global Secure Layer (AS7578) |
| **Oceania** | Auckland, NZ (AS61138) | ~351.1 ms | 11 | 0.0% | via Mercury NZ (AS55850) |

### Key Routing Observations
* **Europe**: Nearest probe in Falkenstein, DE sees **~87.0 ms** Direct / unlabeled hops → stc (AS25019); European probes span **~87–118 ms** (Frankfurt ~89.2 ms, Nuremberg ~108.1 ms) via **Arelion (AS1299) / Anexia (AS47147)**&#8203;.
* **Asia-Pacific & Oceania**: Nearest Asia-Pacific probe in Singapore, SG sees **~181.8 ms** via NTT (AS2914); Asian and Oceania probes span **~182–351 ms** (Tokyo ~273.6 ms, Sydney ~267.3 ms) mainly via **NTT (AS2914) / Cogent (AS174) / Globe Telecom (AS4755)**&#8203;.
* **North America & Africa**: North America sees **~180–232 ms** (Los Angeles ~232.5 ms, Buffalo ~179.5 ms) via **Arelion (AS1299) / NOCIX (AS33387) / Cogent (AS174)**&#8203;; Africa ranges **~123–224 ms** (Cairo ~122.7 ms, Johannesburg ~223.5 ms) via **Orange (AS5511) / Workonline (AS37271) / Cogent (AS174)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to stc `176.44.0.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For Mobily `46.240.0.1`, 16 of 16 probes completed a trace (median ~180.5 ms) with 0 loss events. Both Saudi carriers allow clean external ICMP measurement on these addresses; if you see `(waiting for reply)` hops or isolated drops from your own network, re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Saudi Arabia's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two local carriers that host our Saudi Arabia data center as a routing sanity check:

| Source Region | Probe Location | stc `176.44.0.1` (AS25019) | Mobily `46.240.0.1` (AS35819) |
| :--- | :--- | :--- | :--- |
| Europe | Falkenstein, DE (AS24940) | ~87.0 ms | ~81.7 ms |
| Europe | Frankfurt, DE (AS31898) | ~89.2 ms | ~77.5 ms |
| Europe | Nuremberg, DE (AS197540) | ~108.1 ms | ~81.7 ms |
| Europe | Helsinki, FI (AS24940) | ~117.6 ms | ~109.2 ms |
| Africa | Cairo, EG (AS136907) | ~122.7 ms | ~120.5 ms |
| North America | Buffalo, US (AS36352) | ~179.5 ms | ~166.0 ms |
| Asia | Singapore, SG (AS59253) | ~181.8 ms | — |
| Asia | Mumbai, IN (AS31898) | ~189.4 ms | ~162.6 ms |
| North America | Kansas City, US (AS32097) | ~189.8 ms | — |
| Africa | Lagos, NG (AS214354) | ~204.0 ms | ~195.0 ms |
| Africa | Johannesburg, ZA (AS61138) | ~223.5 ms | ~234.3 ms |
| North America | Los Angeles, US (AS36352) | ~232.5 ms | ~217.2 ms |
| Oceania | Sydney, AU (AS31898) | ~267.3 ms | ~286.1 ms |
| Asia | Tokyo, JP (AS3258) | ~273.6 ms | ~237.1 ms |
| Oceania | Sydney, AU (AS142064) | ~314.7 ms | ~260.4 ms |
| Oceania | Auckland, NZ (AS61138) | ~351.1 ms | ~287.8 ms |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **stc ~189.6 ms**, **Mobily ~180.5 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# stc / Saudi Telecom Company (AS25019)
ping -c 10 176.44.0.1
mtr -rwzc 50 176.44.0.1

# Mobily / Etihad Etisalat (AS35819)
ping -c 10 46.240.0.1
mtr -rwzc 50 46.240.0.1

# Globalping from World
globalping mtr 176.44.0.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 176.44.0.1
tracert -d 176.44.0.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"176.44.0.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Falkenstein, DE (AS24940) -> 176.44.0.1 | Avg: 87.0 ms | Hops: 13 | Loss: 0.0%
 7. AS24940 core12.nbg1.hetzner.com (213.239.254.230)                     0.0%    0   3  3.4    0.5   0.3
 8. AS24940 core6.par.hetzner.com (213.239.237.242)                       0.0%    0   3 16.8    2.2   1.3
13. AS25019 176.44.0.1 (176.44.0.1)                                       0.0%    0   3 87.0    0.6   0.5
# Frankfurt, DE (AS31898) -> 176.44.0.1 | Avg: 89.2 ms | Hops: 10 | Loss: 0.0%
 5. AS1299  mno-b3-link.ip.twelve99.net (62.115.116.171)                      0.0%    0   3  9.9    0.2   0.1
 6. AS1299  digitalcenters-ic-398256.ip.twelve99-cust.net (62.115.211.161)    0.0%    0   3 68.2    0.1   0.1
10. AS25019 176.44.0.1 (176.44.0.1)                                           0.0%    0   3 89.2    0.7   0.8
# Los Angeles, US (AS36352) -> 176.44.0.1 | Avg: 232.5 ms | Hops: 21 | Loss: 0.0%
16. AS174   be4515.rcr51.mrs01.atlas.cogentco.com (130.117.1.198)               0.0%    0   3 149.4    0.3   0.2
17. AS174   te0-0-0-33.145.ccr21.mrs01.atlas.cogentco.com (149.6.155.53)        0.0%    0   3 213.9    2.2   1.3
21. AS25019 176.44.0.1 (176.44.0.1)                                             0.0%    0   3 232.5    2.2   2.0
# Cairo, EG (AS136907) -> 176.44.0.1 | Avg: 122.7 ms | Hops: 14 | Loss: 0.0%
 9. AS5511  193.251.240.196 (193.251.240.196)   33.3%    1   2  57.1    0.1   0.1
10. AS5511  81.52.188.190 (81.52.188.190)        0.0%    0   3 102.1    0.2   0.3
14. AS25019 176.44.0.1 (176.44.0.1)              0.0%    0   3 122.7    0.3   0.2
```

## FAQ

### Who is a Saudi Arabia dedicated server best suited for?
Ideal for businesses targeting users in Saudi Arabia and the wider Gulf / Middle East, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across stc and Mobily (~87–118 ms from Europe and ~123–224 ms from Africa to stc's network, ~182–351 ms across Asian and Oceania probes).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 stc traces and all 16 Mobily traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 176.44.0.1` or `mtr -rwzc 50 46.240.0.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Saudi Arabia Dedicated Server page](https://www.gowebing.com/saudiarabia-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
 
