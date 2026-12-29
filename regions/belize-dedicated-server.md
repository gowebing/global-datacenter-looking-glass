# Belize Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Belize.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 29, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Belize's two largest local telecom operators — **Belize Telemedia Limited (BTL / Digi)**&#8203; (`190.197.96.1`, AS10269, Belmopan / Belize City, `btl-dedicated-links-1.btl.net`) and **Speednet Communications Limited (Smart Belize)**&#8203; (`186.65.88.1`, AS262239, Belize City / La Democracia) — and **our Belize data center (Atlantic Bank DRC, Corner Forest Dr. & Constitution Dr., Belmopan, Cayo, Belize) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, PTR, ipinfo / ip-api geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Belize dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Belize (Atlantic Bank DRC at Corner Forest Dr. & Constitution Dr., Belmopan, Cayo, Belize, serving Belmopan, Belize City and the wider Central American market) |
| **Test IP (IPv4)**&#8203; | Belize Telemedia / BTL `190.197.96.1` (AS10269) · Speednet / Smart Belize `186.65.88.1` (AS262239) |
| **Details & Pricing** | [Gowebing Belize Dedicated Server](https://www.gowebing.com/belize-dedicated-server) |
| **Upstream / Peering** | Our Belize data center is located with the country's two largest local carriers, **Belize Telemedia Limited (AS10269)**&#8203; and **Speednet Communications / Smart Belize (AS262239)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Liberty Networks / Columbus Networks (AS23520), Liberty Networks Solutions Mexico (AS265539), Liberty Global (AS6830), Cogent (AS174), Arelion (AS1299), Lumen (AS3356), GTT (AS3257), RETN (AS9002), TATA Communications (AS6453), SoftBank (AS17676), NTT (AS2914), IIJ (AS2497), Chunghwa Telecom / HiNet USA (AS3462 / AS9680), Global Secure Layer (AS7578), Workonline (AS37271), SEACOM (AS37100), Liquid Intelligent Technologies (AS37153), Anexia (AS47147), OVHcloud (AS16276) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on both published Belize plans ($919–$1,109/month); Intel Xeon E3-1230 (16 GB / 32 GB RAM) with 1 TB SATA storage, including optional 20 Gbps DDoS defense on Belize Server-B |
| **DDoS Protection** | Optional edge DDoS mitigation on every Belize server; firewall and intrusion detection system included, with customer portal for firewall rules, null routing, IP management and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA; Atlantic Bank DRC is the first ANSI/TIA-942 Rated-3 certified constructed facility in Belize, with concurrently maintainable power and cooling, carrier-neutral interconnection, robust physical security and 24/7 operational monitoring; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 29, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 29, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Belize Telemedia / BTL `190.197.96.1` (AS10269): 16 of 16 probes completed a full trace to the target; median latency ~173.2 ms, min ~47.3 ms (Ashburn), max ~292.5 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **North America** | Ashburn, US (AS31898) | ~47.3 ms | 14 | 0.0% | via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **North America** | Buffalo, US (AS36352) | ~60.4 ms | 13 | 0.0% | via GTT (AS3257) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **North America** | Los Angeles, US (AS36352) | ~83.6 ms | 19 | 0.0% | via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **Europe** | Helsinki, FI (AS24940) | ~142.1 ms | 20 | 0.0% | via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **Europe** | Nuremberg, DE (AS197540) | ~146.8 ms | 14 | 0.0% | via Anexia (AS47147) / Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) |
| **Europe** | Falkenstein, DE (AS24940) | ~147.6 ms | 18 | 0.0% | via Lumen (AS3356) / Liberty Global (AS6830) / Liberty Networks / Columbus Networks (AS23520) |
| **Europe** | Nuremberg, DE (AS24940) | ~151.8 ms | 19 | 0.0% | via Lumen (AS3356) / Liberty Global (AS6830) / Liberty Networks / Columbus Networks (AS23520) |
| **Africa** | Cairo, EG (AS136907) | ~172.5 ms | 22 | 0.0% | via Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **Asia** | Tokyo, JP (AS3258) | ~173.9 ms | 19 | 0.0% | via GTT (AS3257) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **Oceania** | Sydney, AU (AS142064) | ~207.1 ms | 20 | 0.0% | via Global Secure Layer (AS7578) / GTT (AS3257) / Liberty Networks / Columbus Networks (AS23520) |
| **Africa** | Lagos, NG (AS214354) | ~220.1 ms | 13 | 0.0% | via Workonline (AS37271) / GTT (AS3257) / Liberty Networks / Columbus Networks (AS23520) |
| **Asia** | Taipei, Taiwan, China (AS3462) | ~225.9 ms | 27 | 0.0% | via HiNet USA (AS9680) / Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) |
| **Oceania** | Auckland, NZ (AS61138) | ~229.9 ms | 24 | 0.0% | via Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **Oceania** | Sydney, AU (AS31898) | ~236.5 ms | 22 | 0.0% | via Cogent (AS174) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) |
| **Asia** | Singapore, SG (AS16276) | ~281.2 ms | 21 | 0.0% | via TATA Communications (AS6453) / GTT (AS3257) / Liberty Networks / Columbus Networks (AS23520) |
| **Africa** | Johannesburg, ZA (AS37153) | ~292.5 ms | 27 | 0.0% | via AfricaINX (AS37179) / SEACOM (AS37100) / Arelion (AS1299) |

### Key Routing Observations
* **North America**: Nearest probe in Ashburn, US sees **~47.3 ms** via Arelion (AS1299) / Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) → Belize Telemedia (AS10269); North American probes span **~47–84 ms** (Ashburn ~47.3 ms, Buffalo ~60.4 ms, Los Angeles ~83.6 ms) via **Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) / Arelion (AS1299) / GTT (AS3257)**&#8203;.
* **Europe**: European probes observe **~142–152 ms** (Helsinki ~142.1 ms, Nuremberg ~146.8 ms, Falkenstein ~147.6 ms) via **Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) / Arelion (AS1299) / Lumen (AS3356)**&#8203; → Belize Telemedia (AS10269).
* **Asia-Pacific & Oceania**: Asian and Oceania probes span **~174–281 ms** (Tokyo ~173.9 ms, Sydney ~207.1 ms, Singapore ~281.2 ms) via **Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) / GTT (AS3257) / Cogent (AS174)**&#8203;.
* **Africa**: African probes observe **~172–292 ms** (Cairo ~172.5 ms, Lagos ~220.1 ms, Johannesburg ~292.5 ms) via **Liberty Networks / Columbus Networks (AS23520) / Liberty Networks Solutions Mexico (AS265539) / Cogent (AS174) / Workonline (AS37271)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to Belize Telemedia `190.197.96.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For Smart Belize `186.65.88.1`, 16 of 16 probes completed a trace (median ~195.6 ms) with 0 loss events. Both Belize carriers allow clean external ICMP measurement on these addresses; if you see `(waiting for reply)` hops or isolated drops from your own network, re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Belize's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 29, 2026) comparing the two local carriers that host our Belize data center as a routing sanity check:

| Source Region | Probe Location | Belize Telemedia `190.197.96.1` (AS10269) | Smart Belize `186.65.88.1` (AS262239) |
| :--- | :--- | :--- | :--- |
| North America | Ashburn, US (AS31898) | ~47.3 ms | — |
| North America | Buffalo, US (AS36352) | ~60.4 ms | ~60.8 ms |
| North America | Los Angeles, US (AS36352) | ~83.6 ms | ~86.4 ms |
| Europe | Helsinki, FI (AS24940) | ~142.1 ms | ~176.2 ms |
| Europe | Nuremberg, DE (AS197540) | ~146.8 ms | ~142.1 ms |
| Europe | Falkenstein, DE (AS24940) | ~147.6 ms | ~172.9 ms |
| Europe | Nuremberg, DE (AS24940) | ~151.8 ms | ~169.0 ms |
| Africa | Cairo, EG (AS136907) | ~172.5 ms | ~170.3 ms |
| Asia | Tokyo, JP (AS3258) | ~173.9 ms | ~221.8 ms |
| Oceania | Sydney, AU (AS142064) | ~207.1 ms | ~214.9 ms |
| Africa | Lagos, NG (AS214354) | ~220.1 ms | ~219.2 ms |
| Asia | Taipei, Taiwan, China (AS3462) | ~225.9 ms | — |
| Oceania | Auckland, NZ (AS61138) | ~229.9 ms | ~257.1 ms |
| Oceania | Sydney, AU (AS31898) | ~236.5 ms | ~233.4 ms |
| Asia | Singapore, SG (AS16276) | ~281.2 ms | — |
| Africa | Johannesburg, ZA (AS37153) | ~292.5 ms | ~331.3 ms |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **Belize Telemedia ~173.2 ms**, **Smart Belize ~195.6 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Belize Telemedia Limited / BTL (AS10269)
ping -c 10 190.197.96.1
mtr -rwzc 50 190.197.96.1

# Speednet Communications / Smart Belize (AS262239)
ping -c 10 186.65.88.1
mtr -rwzc 50 186.65.88.1

# Globalping from World
globalping mtr 190.197.96.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 190.197.96.1
tracert -d 190.197.96.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"190.197.96.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 29, 2026)

```text
# Ashburn, US (AS31898) -> 190.197.96.1 | Avg: 47.3 ms | Hops: 14 | Loss: 0.0%
 9. AS23520  69.79.100.150 (69.79.100.150)                                0.0%    0   3 42.5    0.1   0.1
10. AS265539 181.191.189.81 (181.191.189.81)                              0.0%    0   3 47.3    0.1   0.0
14. AS10269  btl-dedicated-links-1.btl.net (190.197.96.1)                 0.0%    0   3 47.3    0.3   0.3
# Buffalo, US (AS36352) -> 190.197.96.1 | Avg: 60.4 ms | Hops: 13 | Loss: 0.0%
 8. AS23520  69.79.100.150 (69.79.100.150)                        0.0%    0   3 55.6    0.0   0.0
 9. AS265539 181.191.189.81 (181.191.189.81)                      0.0%    0   3 60.2    0.1   0.1
13. AS10269  btl-dedicated-links-1.btl.net (190.197.96.1)         0.0%    0   3 60.4    0.1   0.1
# Los Angeles, US (AS36352) -> 190.197.96.1 | Avg: 83.6 ms | Hops: 19 | Loss: 0.0%
13. AS23520  69.79.100.150 (69.79.100.150)                                0.0%    0   3 78.3    0.1   0.1
14. AS265539 181.191.189.81 (181.191.189.81)                              0.0%    0   3 82.8    0.2    0.1
19. AS10269  btl-dedicated-links-1.btl.net (190.197.96.1)                 0.0%    0   3 83.6    0.1    0.1
# Nuremberg, DE (AS197540) -> 190.197.96.1 | Avg: 146.8 ms | Hops: 14 | Loss: 0.0%
 8. AS23520  69.79.100.150 (69.79.100.150)                            0.0%    0   3 138.3    0.1   0.1
 9. AS265539 181.191.189.81 (181.191.189.81)                          0.0%    0   3 145.7    0.2    0.1
14. AS10269  btl-dedicated-links-1.btl.net (190.197.96.1)             0.0%    0   3 146.8    0.0   0.0
```

## FAQ

### Who is a Belize dedicated server best suited for?
Ideal for businesses targeting users in Belize and Central America, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across Belize Telemedia and Smart Belize (~47–84 ms across North American probes and ~142–152 ms from Europe to Belize Telemedia's network).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 Belize Telemedia traces and all 16 Smart Belize traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 190.197.96.1` or `mtr -rwzc 50 186.65.88.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Belize Dedicated Server page](https://www.gowebing.com/belize-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
