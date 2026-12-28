# Taiwan, China Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Taiwan, China.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Taiwan, China's two largest local telecom operators — **Chunghwa Telecom / HiNet** (`168.95.1.1`, AS3462, Taipei, `dns.hinet.net`) and **Taiwan Mobile** (`124.29.144.2`, AS24158, Taipei, `dns2.taiwanmobile.com`) — and **our Taiwan, China data center (No.248, Yang-Guang Street, Neihu District, Taipei 114) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Each address is live and ICMP-responsive from the Globalping probe network, geolocated in Taipei, and its origin ASN was verified via RIPEstat prefix-overview and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Taiwan dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Taiwan, China (data center at No.248, Yang-Guang Street, Neihu District, Taipei 114, Taiwan, China, with native local IP resources serving Taiwan, China and the wider Asia-Pacific region) |
| **Test IP (IPv4)**&#8203; | Chunghwa Telecom / HiNet `168.95.1.1` (AS3462) · Taiwan Mobile `124.29.144.2` (AS24158) |
| **Details & Pricing** | [Gowebing Taiwan Dedicated Server](https://www.gowebing.com/taiwan-dedicated-server) |
| **Upstream / Peering** | Our Taiwan, China data center is located with the region's two largest local carriers, **Chunghwa Telecom / HiNet (AS3462)**&#8203; and **Taiwan Mobile (AS24158)**&#8203;, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Cogent (AS174), IIJ (AS2497), NTT (AS2914), Telstra Global (AS4637), TATA Communications (AS6453), Orange (AS5511), HiNet USA (AS9680), Core-Backbone (AS201011), Anexia (AS47147), RETN (AS9002), Global Secure Layer (AS7578 / AS137409), Megaport (AS49915), Arelion (AS1299), Lumen (AS3356), GTT (AS3257), Telstra (AS1221), Liquid Telecommunications (AS30844), Workonline (AS37271), Afrihost (AS37611) |
| **Port / Bandwidth** | 10 Mbps dedicated port on Taiwan Server-A/B/C ($229–$249/month) and 100 Mbps dedicated port on Server-D/E/I ($389–$519/month); 1 dedicated IPv4 on all six plans; Intel i3 / i5 / E3-1230 / dual E5-2620 / E5-2680 CPUs, 4–64 GB RAM and 1 TB SATA storage |
| **DDoS Protection** | Free firewall and intrusion detection, customer portal with null routing, IP management and traffic/bandwidth measurements; free OS installation, remote power reboots and dedicated IPMI / iKVM access on every server |
| **Routing / SLA** | 100% network and power uptime SLA; ISO certified top-tier facility with carrier-grade redundant power supply, precision cooling, 24/7 on-site security and video surveillance; free OS installation (CentOS, Windows, Ubuntu, Debian, FreeBSD, Fedora) and private networking support |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Chunghwa Telecom / HiNet `168.95.1.1` (AS3462): 16 of 16 probes completed a full trace to the target; median latency ~206.2 ms, min ~2.0 ms (Taipei), max ~420.8 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Taipei, Taiwan, China (AS3462) | ~2.0 ms | 7 | 0.0% | Direct / unlabeled hops |
| **Asia** | Tokyo, JP (AS3258) | ~32.2 ms | 12 | 0.0% | via IIJ (AS2497) |
| **Asia** | Singapore, SG (AS14061) | ~62.2 ms | 11 | 0.0% | via NTT (AS2914) |
| **North America** | Buffalo, US (AS36352) | ~133.7 ms | 12 | 0.0% | via Cogent (AS174) / HiNet USA (AS9680) |
| **North America** | Los Angeles, US (AS36352) | ~139.4 ms | 13 | 0.0% | via Cogent (AS174) / HiNet USA (AS9680) |
| **Oceania** | Auckland, NZ (AS61138) | ~159.7 ms | 15 | 0.0% | via Megaport (AS49915) / Telstra Global (AS4637) |
| **North America** | Saint-Laurent, CA (AS16276) | ~197.7 ms | 14 | 0.0% | via HiNet USA (AS9680) |
| **Oceania** | Sydney, AU (AS31898) | ~200.6 ms | 12 | 0.0% | via Cogent (AS174) / HiNet USA (AS9680) |
| **Europe** | Frankfurt, DE (AS31898) | ~211.8 ms | 6 | 0.0% | Direct / unlabeled hops |
| **Oceania** | Sydney, AU (AS142064) | ~213.9 ms | 15 | 0.0% | via Global Secure Layer (AS7578) / GSL Networks (AS137409) / HiNet USA (AS9680) |
| **Europe** | Falkenstein, DE (AS24940) | ~216.5 ms | 13 | 0.0% | via Core-Backbone (AS201011) |
| **Europe** | Helsinki, FI (AS24940) | ~237.7 ms | 10 | 0.0% | via Core-Backbone (AS201011) |
| **Europe** | Nuremberg, DE (AS197540) | ~294.5 ms | 17 | 0.0% | via Anexia (AS47147) / RETN (AS9002) / TATA Communications (AS6453) |
| **Africa** | Cairo, EG (AS136907) | ~330.9 ms | 14 | 0.0% | via Orange (AS5511) |
| **Africa** | Lagos, NG (AS214354) | ~375.4 ms | 21 | 0.0% | via Workonline (AS37271) / Cogent (AS174) / HiNet USA (AS9680) |
| **Africa** | Johannesburg, ZA (AS329325) | ~420.8 ms | 15 | 0.0% | via Afrihost (AS37611) / Liquid Telecommunications (AS30844) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Taipei sees **~2.0 ms** Direct / unlabeled hops → Chunghwa Telecom / HiNet (AS3462); Asian and Oceania probes span **~2–214 ms**, mainly via **HiNet USA (AS9680) / IIJ (AS2497) / NTT (AS2914)**&#8203;.
* **Europe**: European probes observe **~212–294 ms** (Frankfurt ~211.8 ms) via **Core-Backbone (AS201011) / Anexia (AS47147) / RETN (AS9002)**&#8203; → **Chunghwa Telecom / HiNet (AS3462)**&#8203;.
* **North America & Africa**: North America sees **~134–198 ms** (Los Angeles ~139.4 ms) via **HiNet USA (AS9680) / Cogent (AS174)**&#8203;; Africa ranges **~331–421 ms** via **Orange (AS5511) / Workonline (AS37271) / Cogent (AS174)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to Chunghwa Telecom `168.95.1.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For Taiwan Mobile `124.29.144.2`, 15 of 16 probes completed a trace (median ~212.9 ms); all 15 of those traces showed 33.3% or 66.7% loss with 3-packet sampling, which is characteristic of carrier-border ICMP rate limiting / filtering rather than a link outage, and 1 probe (Johannesburg) did not reach the target in this run. Intermittent `(waiting for reply)` hops on other runs usually reflect router ICMP rate limiting; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Taiwan, China's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two local carriers that host our Taiwan, China data center as a routing sanity check:

| Source Region | Probe Location | Chunghwa Telecom `168.95.1.1` (AS3462) | Taiwan Mobile `124.29.144.2` (AS24158) |
| :--- | :--- | :--- | :--- |
| Asia | Taipei, Taiwan, China (AS3462) | ~2.0 ms | — |
| Asia | Tokyo, JP (AS3258) | ~32.2 ms | ~36.9 ms |
| Asia | Singapore, SG (AS14061) | ~62.2 ms | — |
| North America | Buffalo, US (AS36352) | ~133.7 ms | ~242.4 ms |
| North America | Los Angeles, US (AS36352) | ~139.4 ms | ~243.8 ms |
| Oceania | Auckland, NZ (AS61138) | ~159.7 ms | ~175.1 ms |
| North America | Saint-Laurent, CA (AS16276) | ~197.7 ms | — |
| Oceania | Sydney, AU (AS31898) | ~200.6 ms | ~137.1 ms |
| Europe | Frankfurt, DE (AS31898) | ~211.8 ms | ~185.2 ms |
| Oceania | Sydney, AU (AS142064) | ~213.9 ms | ~149.1 ms |
| Europe | Falkenstein, DE (AS24940) | ~216.5 ms | ~252.1 ms |
| Europe | Helsinki, FI (AS24940) | ~237.7 ms | ~236.4 ms |
| Europe | Nuremberg, DE (AS197540) | ~294.5 ms | — |
| Africa | Cairo, EG (AS136907) | ~330.9 ms | ~261.2 ms |
| Africa | Lagos, NG (AS214354) | ~375.4 ms | ~294.6 ms |
| Africa | Johannesburg, ZA (AS329325) | ~420.8 ms | — |

Median across complete traces per carrier (16 / 15 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round or whose trace did not reach the target): **Chunghwa Telecom / HiNet ~206.2 ms**, Taiwan Mobile ~212.9 ms. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Chunghwa Telecom / HiNet (AS3462)
ping -c 10 168.95.1.1
mtr -rwzc 50 168.95.1.1

# Taiwan Mobile (AS24158)
ping -c 10 124.29.144.2
mtr -rwzc 50 124.29.144.2

# Globalping from World
globalping mtr 168.95.1.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 168.95.1.1
tracert -d 168.95.1.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"168.95.1.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Taipei, Taiwan, China (AS3462) -> 168.95.1.1 | Avg: 2.0 ms | Hops: 7 | Loss: 0.0%
5. AS???  220-128-3-17.tpdb-3311.hinet.net (220.128.3.17)      0.0%    0   3 2.7    0.2   0.2
6. AS3462 203-74-40-165.hinet-ip.hinet.net (203.74.40.165)     0.0%    0   3 3.0    0.2   0.2
7. AS3462 dns.hinet.net (168.95.1.1)                           0.0%    0   3 2.0    0.1   0.1
# Frankfurt, DE (AS31898) -> 168.95.1.1 | Avg: 211.8 ms | Hops: 6 | Loss: 0.0%
4. AS???   220-128-6-218.pcpd-4021.hinet.net (220.128.6.218)        0.0%    0   3 212.6    0.0   0.0
5. AS3462  61-221-53-30.hinet-ip.hinet.net (61.221.53.30)           0.0%    0   3 226.5    5.0   3.3
6. AS3462  dns.hinet.net (168.95.1.1)                               0.0%    0   3 211.8    0.1   0.0
# Los Angeles, US (AS36352) -> 168.95.1.1 | Avg: 139.4 ms | Hops: 13 | Loss: 0.0%
11. AS9680 202-39-91-106.tylc-4012.hinet.net (202.39.91.106)        0.0%    0   3 135.4    0.1   0.1
12. AS3462 61-221-53-30.hinet-ip.hinet.net (61.221.53.30)           0.0%    0   3 202.9   30.6  19.8
13. AS3462 dns.hinet.net (168.95.1.1)                               0.0%    0   3 139.4    0.0   0.0
# Sydney, AU (AS31898) -> 168.95.1.1 | Avg: 200.6 ms | Hops: 12 | Loss: 0.0%
10. AS9680  202-39-91-78.r4001-s2.tp.hinet.net (202.39.91.78)        0.0%    0   3 277.8    0.1   0.1
11. AS3462  61-221-53-30.hinet-ip.hinet.net (61.221.53.30)           0.0%    0   3 257.7   69.6  41.9
12. AS3462  dns.hinet.net (168.95.1.1)                               0.0%    0   3 200.6    0.0   0.0
```

## FAQ

### Who is a Taiwan, China dedicated server best suited for?
Ideal for businesses targeting users in Taiwan, China (Taipei, New Taipei, Taichung and nationwide) and the wider Asia-Pacific region, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery) that benefit from local connectivity across Chunghwa Telecom / HiNet and Taiwan Mobile (~2–214 ms across Asian and Oceania probes to HiNet's network, and ~212–294 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage — this is especially visible on the Taiwan Mobile target in this run. In this run all 16 Chunghwa Telecom traces reached their target with 0.0% loss; always run a longer test (`mtr -rwzc 50 168.95.1.1` or `mtr -rwzc 50 124.29.144.2`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Taiwan Dedicated Server page](https://www.gowebing.com/taiwan-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
