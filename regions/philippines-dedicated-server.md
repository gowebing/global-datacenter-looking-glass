# Philippines Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in the Philippines.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of the Philippines' two largest local telecom operators — **PLDT / Philippine Long Distance Telephone Company** (`112.202.160.1`, AS9299, Manila, `112.202.160.1.pldt.net`) and **Globe Telecom** (`110.55.241.1`, AS4775, Quezon City / Metro Manila, `110.55.241.1.bti.net.ph`) — and **our Philippines data center (Manila Bay Datacenter, Manila, Philippines) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, PTR, ipinfo geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Philippines dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Philippines (Manila Bay Datacenter in Manila, Philippines, serving Metro Manila and the wider Philippines) |
| **Test IP (IPv4)**&#8203; | PLDT `112.202.160.1` (AS9299) · Globe Telecom `110.55.241.1` (AS4775) |
| **Details & Pricing** | [Gowebing Philippines Dedicated Server](https://www.gowebing.com/philippines-dedicated-server) |
| **Upstream / Peering** | Our Philippines data center is located with the country's two largest local carriers, **PLDT (AS9299)**&#8203; and **Globe Telecom (AS4775)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Arelion (AS1299), NTT (AS2914), Cogent (AS174), Telstra Global (AS4637), Telstra (AS1221), SoftBank (AS17676), TATA Communications (AS6453), Orange (AS5511), Hurricane Electric (AS6939), Vocus (AS4826), Telekom Malaysia (AS4788), Chunghwa Telecom (AS3462), Global Secure Layer (AS7578), Megaport (AS49915), Leaseweb Singapore (AS59253), CDN77 (AS60068), Workonline (AS37271), SEACOM (AS37100), Liquid Intelligent Technologies (AS37153) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all four published Philippines plans ($649–$1,639/month); Intel Xeon E3-1230 (8 GB / 16 GB RAM) and dual E5-2620X2 (32 GB / 64 GB RAM) CPUs with 1 TB SATA storage |
| **DDoS Protection** | Firewall and intrusion detection system included; customer portal with server reboots, OS reloads, rescue mode, IP management and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA; free OS installation (CentOS, Ubuntu, Debian, FreeBSD, Fedora, Windows Server) and dedicated IPMI / iKVM access; enterprise Dell and Supermicro hardware with scalable RAM, storage, bandwidth and IP addresses |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows PLDT `112.202.160.1` (AS9299): 16 of 16 probes completed a full trace to the target; median latency ~204.2 ms, min ~28.9 ms (Singapore), max ~315.3 ms (Lagos).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS59253) | ~28.9 ms | 10 | 0.0% | via Telstra Global (AS4637) |
| **Asia** | Taipei, Taiwan, China (AS3462) | ~39.3 ms | 12 | 0.0% | via NTT (AS2914) |
| **Asia** | Tokyo, JP (AS3258) | ~53.2 ms | 17 | 0.0% | via SoftBank (AS17676) / TATA Communications (AS6453) |
| **Oceania** | Sydney, AU (AS142064) | ~138.0 ms | 14 | 0.0% | via Global Secure Layer (AS7578) |
| **North America** | Los Angeles, US (AS36352) | ~140.2 ms | 11 | 0.0% | via Arelion (AS1299) |
| **Oceania** | Sydney, AU (AS31898) | ~144.6 ms | 14 | 0.0% | via Telstra (AS1221) / Vocus (AS4826) / NTT (AS2914) |
| **Oceania** | Auckland, NZ (AS61138) | ~158.8 ms | 14 | 0.0% | via Megaport (AS49915) / Telstra Global (AS4637) |
| **North America** | Buffalo, US (AS36352) | ~203.8 ms | 16 | 0.0% | via Arelion (AS1299) |
| **North America** | Houston, US (AS399646) | ~204.5 ms | 15 | 0.0% | via Cogent (AS174) / Arelion (AS1299) |
| **Europe** | Nuremberg, DE (AS197540) | ~218.1 ms | 11 | 0.0% | via Anexia (AS47147) / Arelion (AS1299) |
| **Europe** | Falkenstein, DE (AS24940) | ~233.7 ms | 17 | 0.0% | via NTT (AS2914) |
| **Africa** | Cairo, EG (AS136907) | ~238.7 ms | 17 | 0.0% | via Orange (AS5511) / Arelion (AS1299) |
| **Europe** | Frankfurt, DE (AS31898) | ~241.4 ms | 13 | 0.0% | via NTT (AS2914) |
| **Europe** | Helsinki, FI (AS24940) | ~251.2 ms | 15 | 0.0% | via NTT (AS2914) |
| **Africa** | Johannesburg, ZA (AS61138) | ~280.9 ms | 20 | 66.7% | via Liquid Intelligent Technologies (AS37153) / Liquid Intelligent Technologies / ZA (AS37179) / SEACOM (AS37100) |
| **Africa** | Lagos, NG (AS214354) | ~315.3 ms | 14 | 0.0% | via Workonline (AS37271) / NTT (AS2914) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore, SG sees **~28.9 ms** via Telstra Global (AS4637) → PLDT (AS9299); Asian and Oceania probes span **~29–159 ms**, mainly via **Telstra Global (AS4637) / NTT (AS2914) / SoftBank (AS17676)**&#8203;.
* **Europe**: European probes observe **~218–251 ms** (Frankfurt ~241.4 ms, Nuremberg ~218.1 ms) via **NTT (AS2914) / Anexia (AS47147) / Arelion (AS1299)**&#8203; → **PLDT (AS9299)**&#8203;.
* **North America & Africa**: North America sees **~140–204 ms** (Los Angeles ~140.2 ms) via **Arelion (AS1299) / Cogent (AS174)**&#8203;; Africa ranges **~239–315 ms** (Cairo ~238.7 ms, Johannesburg ~280.9 ms) via **Arelion (AS1299) / Orange (AS5511) / Liquid Intelligent Technologies (AS37153)**&#8203;.
* **Loss Interpretation**: All 16 PLDT traces and all 16 Globe traces reached their targets. PLDT recorded 1 low-sample loss event (Johannesburg, ZA (AS61138): 66.7% out of 3 packets), while Globe recorded 0 loss events (0.0% end-target loss across all 16 Globe traces). A 66.7% drop out of 3 ICMP packets on a single long-haul path is characteristic of router ICMP rate limiting rather than a link outage; re-test with `mtr -rwzc 50 112.202.160.1` before drawing conclusions.

## Cross-Check Against Philippines' Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two local carriers that host our Philippines data center as a routing sanity check:

| Source Region | Probe Location | PLDT `112.202.160.1` (AS9299) | Globe `110.55.241.1` (AS4775) |
| :--- | :--- | :--- | :--- |
| Asia | Singapore, SG (AS59253) | ~28.9 ms | — |
| Asia | Taipei, Taiwan, China (AS3462) | ~39.3 ms | — |
| Asia | Tokyo, JP (AS3258) | ~53.2 ms | ~62.6 ms |
| Oceania | Sydney, AU (AS142064) | ~138.0 ms | ~136.9 ms |
| North America | Los Angeles, US (AS36352) | ~140.2 ms | ~177.4 ms |
| Oceania | Sydney, AU (AS31898) | ~144.6 ms | ~141.6 ms |
| Oceania | Auckland, NZ (AS61138) | ~158.8 ms | ~164.0 ms |
| North America | Buffalo, US (AS36352) | ~203.8 ms | ~236.4 ms |
| North America | Houston, US (AS399646) | ~204.5 ms | — |
| Europe | Nuremberg, DE (AS197540) | ~218.1 ms | — |
| Europe | Falkenstein, DE (AS24940) | ~233.7 ms | ~222.9 ms |
| Africa | Cairo, EG (AS136907) | ~238.7 ms | ~363.1 ms |
| Europe | Frankfurt, DE (AS31898) | ~241.4 ms | ~212.8 ms |
| Europe | Helsinki, FI (AS24940) | ~251.2 ms | ~241.2 ms |
| Africa | Johannesburg, ZA (AS61138) | ~280.9 ms | — |
| Africa | Lagos, NG (AS214354) | ~315.3 ms | ~377.8 ms |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **PLDT ~204.2 ms**, **Globe ~215.9 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# PLDT / Philippine Long Distance Telephone Company (AS9299)
ping -c 10 112.202.160.1
mtr -rwzc 50 112.202.160.1

# Globe Telecom (AS4775)
ping -c 10 110.55.241.1
mtr -rwzc 50 110.55.241.1

# Globalping from World
globalping mtr 112.202.160.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 112.202.160.1
tracert -d 112.202.160.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"112.202.160.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Singapore, SG (AS59253) -> 112.202.160.1 | Avg: 28.9 ms | Hops: 10 | Loss: 0.0%
 8. AS9299  210.213.130.90.static.pldt.net (210.213.130.90)        0.0%    0   3 29.2    0.1   0.1
 9. AS9299  210.213.130.138.static.pldt.net (210.213.130.138)      0.0%    0   3 29.3    0.1   0.0
10. AS9299  112.202.160.1.pldt.net (112.202.160.1)                 0.0%    0   3 28.9    0.5   0.3
# Frankfurt, DE (AS31898) -> 112.202.160.1 | Avg: 241.4 ms | Hops: 13 | Loss: 0.0%
11. AS9299  210.213.131.49.static.pldt.net (210.213.131.49)                0.0%    0   3 237.9    2.9   3.3
12. AS9299  210.213.130.144.static.pldt.net (210.213.130.144)              0.0%    0   3 242.9    2.5   1.9
13. AS9299  112.202.160.1.pldt.net (112.202.160.1)                         0.0%    0   3 241.4    2.8   1.9
# Los Angeles, US (AS36352) -> 112.202.160.1 | Avg: 140.2 ms | Hops: 11 | Loss: 0.0%
 9. AS9299 210.213.130.156.static.pldt.net (210.213.130.156)          33.3%    1   2 140.1    0.3   0.2
10. AS9299 210.213.130.144.static.pldt.net (210.213.130.144)           0.0%    0   3 132.5    0.1   0.0
11. AS9299 112.202.160.1.pldt.net (112.202.160.1)                      0.0%    0   3 140.2    0.1   0.1
# Tokyo, JP (AS3258) -> 112.202.160.1 | Avg: 53.2 ms | Hops: 17 | Loss: 0.0%
15. AS9299  210.213.130.122.static.pldt.net (210.213.130.122)             0.0%    0   3 57.1    0.1   0.1
16. AS9299  210.213.130.144.static.pldt.net (210.213.130.144)             0.0%    0   3 53.7    0.1   0.1
17. AS9299  112.202.160.1.pldt.net (112.202.160.1)                        0.0%    0   3 53.2    0.0   0.0
```

## FAQ

### Who is a Philippines dedicated server best suited for?
Ideal for businesses targeting users in the Philippines and Southeast Asia, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across PLDT and Globe (~29–159 ms across Asian and Oceania probes to PLDT's network, and ~218–251 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 PLDT traces and all 16 Globe traces reached their targets; PLDT showed one low-sample loss event (Johannesburg, ZA (AS61138): 66.7% out of 3 packets) and Globe recorded 0.0% loss. Always run a longer test (`mtr -rwzc 50 112.202.160.1` or `mtr -rwzc 50 110.55.241.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Philippines Dedicated Server page](https://www.gowebing.com/philippines-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
