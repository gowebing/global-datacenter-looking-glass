# Singapore Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Singapore.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 23, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; All benchmark targets are IP addresses of Singapore's three largest domestic telecom operators — **Singtel / SingNet** (`118.201.56.26`, AS3758, SingNet DNS), **StarHub** (`124.155.197.234`, AS4657, StarHub DNS) and **M1** (`180.129.64.1`, AS4773, M1 network). Each address is live and ICMP-responsive, geolocated in Singapore, and its origin ASN was verified via [RIPEstat prefix-overview](https://stat.ripe.net/data/prefix-overview/data.json?resource=118.201.56.26) and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Singapore dedicated server page does not publish its own Test IP, so these three local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Singapore (Tuas; Nxera DC Tuas, 9 Tuas Avenue 3, Singapore 639408) |
| **Test IP (IPv4)**&#8203; | Singtel / SingNet `118.201.56.26` (AS3758) · StarHub `124.155.197.234` (AS4657) · M1 `180.129.64.1` (AS4773) |
| **Details & Pricing** | [Gowebing Singapore Dedicated Server](https://www.gowebing.com/singapore-dedicated-server) |
| **Upstream / Peering** | Carrier-neutral facility integrated with a submarine cable landing station (i2i, SJC, ADC, Indigo West, SMW4/5/6); direct peering at major Asian IXs; 25 IX peering points and 36 PoPs across the Gowebing network. Measured domestic carriers: Singtel (AS3758 / AS7473), StarHub (AS4657), M1 (AS4773), with observed transit Arelion (AS1299), Cogent (AS174), RETN (AS9002), Telstra Global (AS4637) and NTT (AS2914) |
| **Port / Bandwidth** | 10 Mbps committed bandwidth per published plan; enterprise Dell / Supermicro hardware with Intel Xeon and AMD Ryzen/EPYC CPUs |
| **DDoS Protection** | Optional DDoS mitigation available on every Singapore server; edge filtering with customer-portal firewall and null-route controls |
| **Routing / SLA** | 100% network and power uptime SLA; dual power feeds, N+1 UPS and cooling, design PUE ~1.23 (BCA Green Mark Platinum); dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 23, 2026; 16 global probes, 3 packets/hop, 3 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 23, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Singtel / SingNet `118.201.56.26` (AS3758): all 16 probes reached the target with 0.0% end-target loss; median latency ~175.9 ms, min ~3.7 ms (Singapore local), max ~343.6 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS59253) | ~3.7 ms | 12 | 0.0% | via Singtel (AS7473) |
| **Asia** | Mumbai, IN (AS31898) | ~57.9 ms | 12 | 0.0% | via Bharti Airtel (AS9498) / Singtel (AS7473) |
| **Asia** | Tokyo, JP (AS3258) | ~70.0 ms | 17 | 0.0% | via SoftBank (AS17676) / Singtel (AS7473) |
| **Oceania** | Sydney, AU (AS31898) | ~101.5 ms | 18 | 0.0% | via Vocus (AS4826) / Arelion (AS1299) |
| **Oceania** | Auckland, NZ (AS61138) | ~113.9 ms | 18 | 0.0% | via Arelion (AS1299) |
| **Europe** | Nuremberg, DE (AS197540) | ~157.6 ms | 14 | 0.0% | via Anexia (AS47147) / Arelion (AS1299) |
| **Europe** | Frankfurt, DE (AS31898) | ~164.7 ms | 15 | 0.0% | via Arelion (AS1299) |
| **Oceania** | Sydney, AU (AS142064) | ~169.7 ms | 23 | 0.0% | via Global Secure Layer (AS7578) / Lumen (AS3356) / Arelion (AS1299) |
| **Europe** | Falkenstein, DE (AS24940) | ~182.1 ms | 17 | 0.0% | via RETN (AS9002) / Singtel (AS7473) |
| **Europe** | Helsinki, FI (AS24940) | ~203.9 ms | 16 | 0.0% | via RETN (AS9002) / Singtel (AS7473) |
| **North America** | Los Angeles, US (AS36352) | ~246.5 ms | 18 | 0.0% | via Arelion (AS1299) |
| **North America** | Toronto, CA (AS36352) | ~246.8 ms | 24 | 0.0% | via Cogent (AS174) / Arelion (AS1299) |
| **North America** | Buffalo, US (AS36352) | ~250.1 ms | 18 | 0.0% | via Arelion (AS1299) |
| **Africa** | Cairo, EG (AS136907) | ~290.6 ms | 20 | 0.0% | via Orange (AS5511) / Arelion (AS1299) |
| **Africa** | Lagos, NG (AS214354) | ~331.3 ms | 14 | 0.0% | via Workonline (AS37271) / RETN (AS9002) / Singtel (AS7473) |
| **Africa** | Johannesburg, ZA (AS136907) | ~343.6 ms | 23 | 0.0% | Direct / unlabeled hops |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Singapore local probe sees **~3.7 ms**; Mumbai ~57.9 ms via Bharti Airtel (AS9498) / Singtel (AS7473) and Tokyo ~70.0 ms via SoftBank (AS17676); Sydney and Auckland sit at **~102–170 ms**.
* **Europe**: Probes observe **~158–204 ms** RTT, mainly via **Arelion (AS1299)**&#8203; → **Singtel / SingNet (AS3758)**&#8203;, with some paths via RETN (AS9002) → Singtel (AS7473).
* **North America & Africa**: North America sees **~246–250 ms** via Arelion (AS1299) and Cogent (AS174); Africa is **~291–344 ms** via Orange (AS5511), RETN (AS9002), Workonline (AS37271) and SEACOM (AS37100).
* **Loss Interpretation**: All 16 probes to Singtel `118.201.56.26` recorded 0.0% target loss, as did the StarHub and M1 runs (15 and 16 valid probe traces respectively). Any `(waiting for reply)` intermediate hop typically reflects ICMP rate limiting; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Singapore's Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 23, 2026) comparing the three domestic carriers as a routing sanity check:

| Source Region | Probe Location | Singtel `118.201.56.26` (AS3758) | StarHub `124.155.197.234` (AS4657) | M1 `180.129.64.1` (AS4773) |
| :--- | :--- | :--- | :--- | :--- |
| Asia | Mumbai, IN (AS31898) | ~57.9 ms | ~73.1 ms | ~55.8 ms |
| Asia | Tokyo, JP (AS3258) | ~70.0 ms | ~78.1 ms | ~68.7 ms |
| Oceania | Sydney, AU (AS31898) | ~101.5 ms | ~96.1 ms | ~92.8 ms |
| Oceania | Auckland, NZ (AS61138) | ~113.9 ms | ~119.3 ms | ~115.6 ms |
| Europe | Nuremberg, DE (AS197540) | ~157.6 ms | ~176.9 ms | ~155.4 ms |
| Europe | Frankfurt, DE (AS31898) | ~164.7 ms | ~179.9 ms | ~153.6 ms |
| Oceania | Sydney, AU (AS142064) | ~169.7 ms | ~95.2 ms | ~92.0 ms |
| Europe | Helsinki, FI (AS24940) | ~203.9 ms | ~178.2 ms | ~188.4 ms |
| North America | Los Angeles, US (AS36352) | ~246.5 ms | ~175.1 ms | ~204.3 ms |
| North America | Buffalo, US (AS36352) | ~250.1 ms | ~210.0 ms | ~238.5 ms |
| Africa | Cairo, EG (AS136907) | ~290.6 ms | ~205.6 ms | ~280.9 ms |
| Africa | Lagos, NG (AS214354) | ~331.3 ms | ~279.5 ms | ~281.7 ms |

Median across the 12 shared probes: **Singtel ~175.9 ms**, StarHub ~176.9 ms, M1 ~162.7 ms. These are three distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Singtel / SingNet (AS3758)
ping -c 10 118.201.56.26
mtr -rwzc 50 118.201.56.26

# StarHub (AS4657)
ping -c 10 124.155.197.234
mtr -rwzc 50 124.155.197.234

# M1 (AS4773)
ping -c 10 180.129.64.1
mtr -rwzc 50 180.129.64.1

# Globalping from World
globalping mtr 118.201.56.26 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 118.201.56.26
tracert -d 118.201.56.26
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"118.201.56.26","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 23, 2026)

```text
# Singapore, SG (AS59253) -> 118.201.56.26 | Avg: 3.7 ms | Hops: 12 | Loss: 0.0%
10. AS3758      hs0118.singnet.com.sg (165.21.194.21)                    0.0%    0   3 1.7    0.1   0.1
11. AS3758      118.201.56.25 (118.201.56.25)                            0.0%    0   3 4.4    4.1   2.4
12. AS3758      118.201.56.26 (118.201.56.26)                            0.0%    0   3 3.7    1.5   0.9

# Tokyo, JP (AS3258) -> 118.201.56.26 | Avg: 70.0 ms | Hops: 17 | Loss: 0.0%
15. AS3758  hs0118.singnet.com.sg (165.21.194.21)                    0.0%    0   3 69.3    0.2   0.2
16. AS3758  118.201.56.25 (118.201.56.25)                            0.0%    0   3 70.7    2.8   1.7
17. AS3758  118.201.56.26 (118.201.56.26)                            0.0%    0   3 70.0    0.4   0.3

# Frankfurt, DE (AS31898) -> 118.201.56.26 | Avg: 164.7 ms | Hops: 15 | Loss: 0.0%
13. AS3758  hs0118.singnet.com.sg (165.21.194.21)                         0.0%    0   3 154.2    0.1   0.1
14. AS3758  118.201.56.25 (118.201.56.25)                                 0.0%    0   3 162.0    0.0   0.0
15. AS3758  118.201.56.26 (118.201.56.26)                                 0.0%    0   3 164.7    0.2   0.1

# Sydney, AU (AS31898) -> 118.201.56.26 | Avg: 101.5 ms | Hops: 18 | Loss: 0.0%
16. AS3758  hs0118.singnet.com.sg (165.21.194.21)                         0.0%    0   3  98.4    1.9   1.3
17. AS3758  118.201.56.25 (118.201.56.25)                                 0.0%    0   3 100.0    9.0   5.2
18. AS3758  118.201.56.26 (118.201.56.26)                                 0.0%    0   3 101.5    4.8   3.1
```

## FAQ

### Who is a Singapore dedicated server best suited for?
Ideal for businesses targeting users in Southeast Asia and the broader Asia-Pacific region, workloads requiring Singapore data residency, and latency-sensitive services (fintech, gaming, e-commerce, streaming relays) that benefit from direct submarine-cable and regional IX connectivity (~4–170 ms across Asian and Oceania probes to Singtel's domestic network).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 118.201.56.26`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Singapore Dedicated Server page](https://www.gowebing.com/singapore-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
