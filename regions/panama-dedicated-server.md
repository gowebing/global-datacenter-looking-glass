# Panama Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Panama.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 29, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Panama's two largest local telecom operators — **Cable & Wireless Panama (+Móvil)**&#8203; (`201.224.24.1`, AS11556, Panama City, `ranas1-201.224.24-pool-1.cwpanama.net`) and **Tigo Panama / Cable Onda** (`200.46.0.1`, AS18809, Panama City, `core-r1.psinetpa.net`) — and **our Panama data center (Equinix PA1, Calle Gustavo Lara, Edificio 161, Ciudad del Saber, Ancón, Panamá, Panama) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, PTR, ipinfo / ip-api geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Panama dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Panama (Equinix PA1 at Calle Gustavo Lara, Edificio 161, Ciudad del Saber, Ancón, Panamá, Panama, serving Panama City and the wider Central American market) |
| **Test IP (IPv4)**&#8203; | Cable & Wireless Panama `201.224.24.1` (AS11556) · Tigo / Cable Onda `200.46.0.1` (AS18809) |
| **Details & Pricing** | [Gowebing Panama Dedicated Server](https://www.gowebing.com/panama-dedicated-server) |
| **Upstream / Peering** | Our Panama data center is located with the country's two largest local carriers, **Cable & Wireless Panama (AS11556)**&#8203; and **Tigo / Cable Onda (AS18809)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Liberty Networks / Columbus Networks (AS23520), Millicom / Tigo International (AS262206), Liberty Global (AS6830), Arelion (AS1299), Cogent (AS174), Lumen (AS3356), NTT (AS2914), GTT (AS3257), Orange (AS5511), IIJ (AS2497), Global Secure Layer (AS7578), GSL Networks (AS137409), Vocus (AS4826), Megaport (AS49915), Workonline (AS37271), SEACOM (AS37100), Liquid Intelligent Technologies (AS30844), Anexia (AS47147), Angola Cables (AS37468) |
| **Port / Bandwidth** | Gowebing's Panama page lists enterprise bare-metal configurations (5th-gen AMD EPYC and Xeon Gold processors, single or dual CPUs, DDR5 RAM up to 3 TB, optional NVMe SSD and NVIDIA GeForce GTX GPU upgrades) without publishing fixed plan prices or port speeds; contact Gowebing for current Panama configurations and bandwidth options |
| **DDoS Protection** | Firewall and intrusion detection system included; customer portal with server reboots, OS reloads, rescue modes, IP management, null routing, private networking and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA; Equinix PA1 is a carrier-neutral interconnection hub in Ciudad del Saber with fully redundant, concurrently maintainable power and cooling, diverse fiber entry paths, direct access to Tier 1 global networks, cloud providers and regional internet exchanges, advanced physical security and 24/7 on-site support; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 29, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 29, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Cable & Wireless Panama `201.224.24.1` (AS11556): 16 of 16 probes completed a full trace to the target; median latency ~215.5 ms, min ~70.1 ms (Ashburn), max ~314.7 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **North America** | Ashburn, US (AS31898) | ~70.1 ms | 11 | 0.0% | via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) |
| **North America** | Buffalo, US (AS36352) | ~84.6 ms | 13 | 0.0% | via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) |
| **North America** | Los Angeles, US (AS36352) | ~105.5 ms | 17 | 0.0% | via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) |
| **Europe** | Nuremberg, DE (AS197540) | ~155.3 ms | 14 | 0.0% | via Anexia (AS47147) / Liberty Global (AS6830) / Liberty Networks / Columbus Networks (AS23520) |
| **Europe** | Falkenstein, DE (AS24940) | ~163.8 ms | 16 | 0.0% | via Lumen (AS3356) / Liberty Global (AS6830) / Liberty Networks / Columbus Networks (AS23520) |
| **Europe** | Nuremberg, DE (AS24940) | ~164.1 ms | 16 | 0.0% | via Lumen (AS3356) / Liberty Global (AS6830) / Liberty Networks / Columbus Networks (AS23520) |
| **Europe** | Helsinki, FI (AS24940) | ~166.7 ms | 15 | 0.0% | via NTT (AS2914) / Liberty Global (AS6830) / Liberty Networks / Columbus Networks (AS23520) |
| **Africa** | Cairo, EG (AS136907) | ~201.7 ms | 20 | 0.0% | via Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) |
| **Asia** | Tokyo, JP (AS3258) | ~229.3 ms | 18 | 0.0% | via IIJ (AS2497) / GTT (AS3257) / Liberty Networks / Columbus Networks (AS23520) |
| **Oceania** | Sydney, AU (AS142064) | ~230.0 ms | 18 | 0.0% | via Global Secure Layer (AS7578) / GTT (AS3257) / Liberty Networks / Columbus Networks (AS23520) |
| **Africa** | Lagos, NG (AS214354) | ~242.9 ms | 17 | 0.0% | via Workonline (AS37271) / Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) |
| **Oceania** | Auckland, NZ (AS61138) | ~258.7 ms | 22 | 0.0% | via Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) |
| **Asia** | Mumbai, IN (AS31898) | ~263.7 ms | 14 | 0.0% | via Bharti Airtel (AS9498) / Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) |
| **Oceania** | Sydney, AU (AS31898) | ~265.2 ms | 21 | 0.0% | via Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) |
| **Asia** | Singapore, SG (AS16509) | ~271.0 ms | 18 | 0.0% | via Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) |
| **Africa** | Johannesburg, ZA (AS329325) | ~314.7 ms | 18 | 0.0% | via AFRIHOST (AS37611) / Liquid Telecommunications South Africa (AS36937) / Liquid Intelligent Technologies (AS30844) |

### Key Routing Observations
* **North America**: Nearest probe in Ashburn, US sees **~70.1 ms** via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) → Cable & Wireless Panama (AS11556); North American probes span **~70–106 ms** (Ashburn ~70.1 ms, Buffalo ~84.6 ms, Los Angeles ~105.5 ms) via **Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520)**&#8203;.
* **Europe**: European probes observe **~155–167 ms** (Nuremberg ~155.3 ms, Falkenstein ~163.8 ms, Helsinki ~166.7 ms) via **Liberty Global (AS6830) / Liberty Networks / Columbus Networks (AS23520) / Lumen (AS3356) / Anexia (AS47147)**&#8203; → Cable & Wireless Panama (AS11556).
* **Asia-Pacific & Oceania**: Asian and Oceania probes span **~229–271 ms** (Tokyo ~229.3 ms, Sydney ~230.0 ms, Singapore ~271.0 ms) via **Liberty Networks / Columbus Networks (AS23520) / Cogent (AS174) / GTT (AS3257) / IIJ (AS2497)**&#8203;.
* **Africa**: African probes observe **~202–315 ms** (Cairo ~201.7 ms, Lagos ~242.9 ms, Johannesburg ~314.7 ms) via **Liberty Networks / Columbus Networks (AS23520) / Cogent (AS174) / Workonline (AS37271) / AFRIHOST (AS37611)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to Cable & Wireless Panama `201.224.24.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For Tigo `200.46.0.1`, 16 of 16 probes completed a trace (median ~214.8 ms) with 0 loss events. Both Panamanian carriers allow clean external ICMP measurement on these addresses; if you see `(waiting for reply)` hops or isolated drops from your own network, re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Panama's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 29, 2026) comparing the two local carriers that host our Panama data center as a routing sanity check:

| Source Region | Probe Location | Cable & Wireless Panama `201.224.24.1` (AS11556) | Tigo / Cable Onda `200.46.0.1` (AS18809) |
| :--- | :--- | :--- | :--- |
| North America | Ashburn, US (AS31898) | ~70.1 ms | — |
| North America | Buffalo, US (AS36352) | ~84.6 ms | ~91.0 ms |
| North America | Los Angeles, US (AS36352) | ~105.5 ms | ~121.0 ms |
| Europe | Nuremberg, DE (AS197540) | ~155.3 ms | ~167.8 ms |
| Europe | Falkenstein, DE (AS24940) | ~163.8 ms | ~175.9 ms |
| Europe | Nuremberg, DE (AS24940) | ~164.1 ms | ~175.8 ms |
| Europe | Helsinki, FI (AS24940) | ~166.7 ms | ~171.4 ms |
| Africa | Cairo, EG (AS136907) | ~201.7 ms | ~199.7 ms |
| Asia | Tokyo, JP (AS3258) | ~229.3 ms | ~229.8 ms |
| Oceania | Sydney, AU (AS142064) | ~230.0 ms | ~240.9 ms |
| Africa | Lagos, NG (AS214354) | ~242.9 ms | ~257.7 ms |
| Oceania | Auckland, NZ (AS61138) | ~258.7 ms | ~247.2 ms |
| Asia | Mumbai, IN (AS31898) | ~263.7 ms | ~297.1 ms |
| Oceania | Sydney, AU (AS31898) | ~265.2 ms | ~269.4 ms |
| Asia | Singapore, SG (AS16509) | ~271.0 ms | — |
| Africa | Johannesburg, ZA (AS329325) | ~314.7 ms | — |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **Cable & Wireless Panama ~215.5 ms**, **Tigo / Cable Onda ~214.8 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Cable & Wireless Panama (AS11556)
ping -c 10 201.224.24.1
mtr -rwzc 50 201.224.24.1

# Tigo Panama / Cable Onda (AS18809)
ping -c 10 200.46.0.1
mtr -rwzc 50 200.46.0.1

# Globalping from World
globalping mtr 201.224.24.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 201.224.24.1
tracert -d 201.224.24.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"201.224.24.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 29, 2026)

```text
# Ashburn, US (AS31898) -> 201.224.24.1 | Avg: 70.1 ms | Hops: 11 | Loss: 0.0%
 9. AS11556 201.224.61.25 (201.224.61.25)                              0.0%    0   3 69.1    0.0   0.0
10. AS11556 201.226.7.10 (201.226.7.10)                                0.0%    0   3 70.4    0.2   0.2
11. AS11556 ranas1-201.224.24-pool-1.cwpanama.net (201.224.24.1)       0.0%    0   3 70.1    0.0   0.0
# Buffalo, US (AS36352) -> 201.224.24.1 | Avg: 84.6 ms | Hops: 13 | Loss: 0.0%
11. AS11556 201.224.61.25 (201.224.61.25)                              0.0%    0   3 84.3    0.1   0.1
12. AS11556 201.226.7.10 (201.226.7.10)                                0.0%    0   3 85.2    0.1   0.1
13. AS11556 ranas1-201.224.24-pool-1.cwpanama.net (201.224.24.1)       0.0%    0   3 84.6    0.0   0.0
# Los Angeles, US (AS36352) -> 201.224.24.1 | Avg: 105.5 ms | Hops: 17 | Loss: 0.0%
15. AS11556 201.224.61.25 (201.224.61.25)                              0.0%    0   3 112.2    0.1   0.1
16. AS11556 201.226.7.10 (201.226.7.10)                                0.0%    0   3 113.5    0.3   0.2
17. AS11556 ranas1-201.224.24-pool-1.cwpanama.net (201.224.24.1)       0.0%    0   3 105.5    0.1   0.1
# Nuremberg, DE (AS197540) -> 201.224.24.1 | Avg: 155.3 ms | Hops: 14 | Loss: 0.0%
12. AS11556  201.224.61.25 (201.224.61.25)                                           0.0%    0   3 155.0    0.1   0.1
13. AS11556  201.226.7.10 (201.226.7.10)                                             0.0%    0   3 155.9    0.1   0.1
14. AS11556  ranas1-201.224.24-pool-1.cwpanama.net (201.224.24.1)                    0.0%    0   3 155.3    0.0   0.0
```

## FAQ

### Who is a Panama dedicated server best suited for?
Ideal for businesses targeting users in Panama and Central / South America, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across Cable & Wireless Panama and Tigo (~70–106 ms across North American probes and ~155–167 ms from Europe to Cable & Wireless Panama's network).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 Cable & Wireless Panama traces and all 16 Tigo traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 201.224.24.1` or `mtr -rwzc 50 200.46.0.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Panama Dedicated Server page](https://www.gowebing.com/panama-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
 
