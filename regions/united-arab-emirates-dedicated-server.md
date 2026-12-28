# United Arab Emirates Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in the United Arab Emirates.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of the United Arab Emirates' two largest local telecom operators — **e& / Etisalat (Emirates Telecommunications Group Company PJSC)**&#8203; (`31.219.177.1`, AS8966, Dubai) and **du (Emirates Integrated Telecommunications Company PJSC)**&#8203; (`91.73.192.1`, AS15802, Dubai) — and **our United Arab Emirates data center (Dubai Oasis Datacenter, Sheikh Zayed Road, No. 58, Dubai, United Arab Emirates) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, ipinfo geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's United Arab Emirates dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | United Arab Emirates (Dubai Oasis Datacenter at Sheikh Zayed Road, No. 58, Dubai, United Arab Emirates, serving Dubai and the wider Gulf region) |
| **Test IP (IPv4)**&#8203; | e& / Etisalat `31.219.177.1` (AS8966) · du `91.73.192.1` (AS15802) |
| **Details & Pricing** | [Gowebing United Arab Emirates Dedicated Server](https://www.gowebing.com/emirates-dedicated-server) |
| **Upstream / Peering** | Our United Arab Emirates data center is located with the country's two largest local carriers, **e& / Etisalat (AS8966)**&#8203; and **du (AS15802)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Cogent (AS174), Lumen (AS3356), NTT (AS2914), Orange (AS5511), Hurricane Electric (AS6939), Vocus (AS4826), Global Secure Layer (AS7578), SEACOM (AS37100), Liquid Intelligent Technologies (AS37153), Telecom Egypt (AS8452), Sparkle (AS6762), Telekom Malaysia (AS4788), Bharti Airtel (AS9498), Reliance Jio (AS8888), Workonline (AS37271), Megaport (AS49915), Anexia (AS47147) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all three published United Arab Emirates plans ($389–$529/month); Intel Xeon E3-1230 (8 GB / 16 GB RAM) and E5-2620 (32 GB RAM) CPUs with 1 TB SATA storage |
| **DDoS Protection** | Optional edge DDoS mitigation on every United Arab Emirates server; firewall and intrusion detection system included, with customer portal for firewall rules, null routing, IP management and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA (99.9% uptime SLA stated for Dubai Oasis Datacenter); dual independent municipal power supply, N+1 modular UPS systems, standby diesel generators, N+1 precision air conditioning, cold aisle containment, VESDA ultra-early smoke detection and clean gas fire suppression, multi-factor biometric access control and 24/7 HD CCTV; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows e& / Etisalat `31.219.177.1` (AS8966): 16 of 16 probes completed a full trace to the target; median latency ~164.8 ms, min ~79.1 ms (Singapore), max ~267.2 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS16276) | ~79.1 ms | 12 | 0.0% | Direct / unlabeled hops |
| **Asia** | Kuala Lumpur, MY (AS4788) | ~87.7 ms | 15 | 0.0% | via TM / GE-PEERING (AS7473) / Etisalat / EMIX (AS4845) |
| **Europe** | Nuremberg, DE (AS24940) | ~117.9 ms | 11 | 0.0% | Direct / unlabeled hops |
| **Europe** | Falkenstein, DE (AS24940) | ~118.9 ms | 7 | 0.0% | Direct / unlabeled hops |
| **Europe** | Helsinki, FI (AS24940) | ~133.8 ms | 11 | 0.0% | Direct / unlabeled hops |
| **Asia** | Tokyo, JP (AS3258) | ~158.3 ms | 10 | 0.0% | Direct / unlabeled hops |
| **Africa** | Cairo, EG (AS136907) | ~159.5 ms | 13 | 0.0% | via Telecom Egypt (AS8452) / Telecom Italia / Sparkle (AS6762) |
| **Oceania** | Sydney, AU (AS142064) | ~159.6 ms | 13 | 0.0% | via Global Secure Layer (AS7578) |
| **Europe** | Frankfurt, DE (AS31898) | ~170.0 ms | 12 | 0.0% | via NTT (AS2914) |
| **North America** | Los Angeles, US (AS36352) | ~192.0 ms | 19 | 0.0% | via Cogent (AS174) / Emirates Internet / e& (AS5384) |
| **North America** | Buffalo, US (AS36352) | ~192.9 ms | 19 | 0.0% | via Cogent (AS174) |
| **Oceania** | Auckland, NZ (AS61138) | ~193.1 ms | 13 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **Oceania** | Sydney, AU (AS31898) | ~220.6 ms | 12 | 0.0% | via Vocus (AS4826) / Emirates Internet / e& (AS5384) |
| **Africa** | Lagos, NG (AS214354) | ~231.6 ms | 8 | 0.0% | via Workonline (AS37271) / Emirates Internet / e& (AS5384) |
| **North America** | San Jose, US (AS31898) | ~259.6 ms | 12 | 0.0% | via NTT (AS2914) |
| **Africa** | Johannesburg, ZA (AS37153) | ~267.2 ms | 14 | 0.0% | via Liquid Intelligent Technologies / ZA (AS37179) / SEACOM (AS37100) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore, SG sees **~79.1 ms** Direct / unlabeled hops → e& / Etisalat (AS8966); Asian and Oceania probes span **~79–221 ms**, mainly via **Global Secure Layer (AS7578) / TM / GE-PEERING (AS7473) / Etisalat / EMIX (AS4845)**&#8203;.
* **Europe**: European probes observe **~118–170 ms** (Frankfurt ~170.0 ms, Nuremberg ~117.9 ms) via **NTT (AS2914)**&#8203; → **e& / Etisalat (AS8966)**&#8203;.
* **North America & Africa**: North America sees **~192–260 ms** (Los Angeles ~192.0 ms) via **Cogent (AS174) / NTT (AS2914)**&#8203;; Africa ranges **~160–267 ms** (Cairo ~159.5 ms, Johannesburg ~267.2 ms) via **Telecom Egypt (AS8452) / Telecom Italia / Sparkle (AS6762) / Workonline (AS37271)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to e& / Etisalat `31.219.177.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For du `91.73.192.1`, 16 of 16 probes completed a trace (median ~186.9 ms) with 0 loss events. Both UAE carriers allow clean external ICMP measurement on these addresses; if you see `(waiting for reply)` hops or isolated drops from your own network, re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against United Arab Emirates' Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two local carriers that host our United Arab Emirates data center as a routing sanity check:

| Source Region | Probe Location | e& / Etisalat `31.219.177.1` (AS8966) | du `91.73.192.1` (AS15802) |
| :--- | :--- | :--- | :--- |
| Asia | Singapore, SG (AS16276) | ~79.1 ms | — |
| Asia | Kuala Lumpur, MY (AS4788) | ~87.7 ms | — |
| Europe | Nuremberg, DE (AS24940) | ~117.9 ms | — |
| Europe | Falkenstein, DE (AS24940) | ~118.9 ms | ~134.3 ms |
| Europe | Helsinki, FI (AS24940) | ~133.8 ms | ~154.9 ms |
| Asia | Tokyo, JP (AS3258) | ~158.3 ms | ~243.2 ms |
| Africa | Cairo, EG (AS136907) | ~159.5 ms | ~163.9 ms |
| Oceania | Sydney, AU (AS142064) | ~159.6 ms | ~267.9 ms |
| Europe | Frankfurt, DE (AS31898) | ~170.0 ms | ~133.7 ms |
| North America | Los Angeles, US (AS36352) | ~192.0 ms | ~243.0 ms |
| North America | Buffalo, US (AS36352) | ~192.9 ms | ~197.3 ms |
| Oceania | Auckland, NZ (AS61138) | ~193.1 ms | ~326.5 ms |
| Oceania | Sydney, AU (AS31898) | ~220.6 ms | ~170.8 ms |
| Africa | Lagos, NG (AS214354) | ~231.6 ms | ~355.5 ms |
| North America | San Jose, US (AS31898) | ~259.6 ms | — |
| Africa | Johannesburg, ZA (AS37153) | ~267.2 ms | — |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **e& / Etisalat ~164.8 ms**, **du ~186.9 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# e& / Etisalat (AS8966)
ping -c 10 31.219.177.1
mtr -rwzc 50 31.219.177.1

# du / Emirates Integrated Telecommunications (AS15802)
ping -c 10 91.73.192.1
mtr -rwzc 50 91.73.192.1

# Globalping from World
globalping mtr 31.219.177.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 31.219.177.1
tracert -d 31.219.177.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"31.219.177.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Singapore, SG (AS16276) -> 31.219.177.1 | Avg: 79.1 ms | Hops: 12 | Loss: 0.0%
10. AS8966  195.229.0.241 (195.229.0.241)             0.0%    0   3 75.8    1.2   0.7
11. AS8966  195.229.31.105 (195.229.31.105)           0.0%    0   3 77.2    0.8   0.5
12. AS8966  31.219.177.1 (31.219.177.1)               0.0%    0   3 79.1    0.9   0.6
# Frankfurt, DE (AS31898) -> 31.219.177.1 | Avg: 170.0 ms | Hops: 12 | Loss: 0.0%
10. AS8966  195.229.0.101 (195.229.0.101)                                  0.0%    0   3 168.8    0.2   0.1
11. AS8966  195.229.31.73 (195.229.31.73)                                  0.0%    0   3 168.5    0.1   0.0
12. AS8966  31.219.177.1 (31.219.177.1)                                    0.0%    0   3 170.0    0.0   0.0
# Los Angeles, US (AS36352) -> 31.219.177.1 | Avg: 192.0 ms | Hops: 19 | Loss: 0.0%
17. AS5384 194.170.186.108 (194.170.186.108)                                  0.0%    0   3 190.3    0.2   0.3
18. AS8966 195.229.31.73 (195.229.31.73)                                      0.0%    0   3 191.9    0.1   0.1
19. AS8966 31.219.177.1 (31.219.177.1)                                        0.0%    0   3 192.0    0.0   0.0
# Johannesburg, ZA (AS37153) -> 31.219.177.1 | Avg: 267.2 ms | Hops: 14 | Loss: 0.0%
12. AS8966  195.229.0.128 (195.229.0.128)                                 0.0%    0   3 270.0    0.6 135.7
13. AS8966  195.229.31.105 (195.229.31.105)                               0.0%    0   3 267.3    0.1 133.8
14. AS8966  31.219.177.1 (31.219.177.1)                                   0.0%    0   3 267.2    0.1 133.6
```

## FAQ

### Who is a United Arab Emirates dedicated server best suited for?
Ideal for businesses targeting users in the United Arab Emirates and the wider Gulf / Middle East, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across e& / Etisalat and du (~79–221 ms across Asian and Oceania probes to e& / Etisalat's network, and ~118–170 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 e& / Etisalat traces and all 16 du traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 31.219.177.1` or `mtr -rwzc 50 91.73.192.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing United Arab Emirates Dedicated Server page](https://www.gowebing.com/emirates-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
