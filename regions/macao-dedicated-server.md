# Macao, China Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Macao, China.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Macao, China's two largest local telecom operators — **CTM / Companhia de Telecomunicações de Macau SARL** (`202.175.3.8`, AS4609, Macao, `vassun2.macau.ctm.net`) and **MTel / MTel Telecommunication Company Ltd.** (`103.237.125.1`, AS133613, Macao) — and **our Macao, China data center (Macao Pearl Datacenter, Avenida de Praia Grande, No. 101, Sé, Macao, China) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses are live and ICMP-responsive, geolocated in Macao, China, and their origin ASNs were verified via RIPEstat prefix-overview and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Macao dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Macao, China (Macao Pearl Datacenter at Avenida de Praia Grande, No. 101, Sé, Macao, China, serving Macao, China and the Greater Bay Area) |
| **Test IP (IPv4)**&#8203; | CTM / Companhia de Telecomunicações de Macau `202.175.3.8` (AS4609) · MTel `103.237.125.1` (AS133613) |
| **Details & Pricing** | [Gowebing Macao Dedicated Server](https://www.gowebing.com/macao-dedicated-server) |
| **Upstream / Peering** | Our Macao, China data center is located with the region's two largest local carriers, **CTM / Macau Telecommunications (AS4609)**&#8203; and **MTel (AS133613)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: PCCW Global (AS3491), Gateway Communications (AS31713), TATA Communications (AS6453), Cogent (AS174), Lumen (AS3356), Arelion (AS1299), IIJ (AS2497), NTT (AS2914), Orange (AS5511), GTT (AS3257), Global Secure Layer (AS7578), Megaport (AS49915), China Mobile International (AS58453), Vocus (AS4826), RETN (AS9002), Hurricane Electric (AS6939) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all six published Macao plans ($229–$419/month); Intel Core E5200 / i3-2100 / i5-3470 / i7-3770 / Xeon E3-1225 / dual Xeon L5630 CPUs, 2–24 GB RAM and 1 TB SATA storage |
| **DDoS Protection** | Firewall and intrusion detection system included; customer portal with null routing, IP management and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA (99.9% uptime SLA stated for Macao Pearl Datacenter); dual independent municipal power supply, N+1 modular UPS systems, standby diesel generators, N+1 precision air conditioning, cold aisle containment, VESDA ultra-early smoke detection and clean gas fire suppression, multi-factor biometric access control and 24/7 HD CCTV; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows CTM `202.175.3.8` (AS4609): 16 of 16 probes completed a full trace to the target; median latency ~212.0 ms, min ~30.0 ms (Taipei), max ~307.9 ms (Nuremberg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Taipei, Taiwan, China (AS3462) | ~30.0 ms | 16 | 0.0% | via TATA Communications (AS6453) |
| **Asia** | Singapore, SG (AS59253) | ~42.0 ms | 13 | 0.0% | Direct / unlabeled hops |
| **Asia** | Tokyo, JP (AS3258) | ~55.6 ms | 18 | 0.0% | via IIJ (AS2497) / TATA Communications (AS6453) |
| **Oceania** | Sydney, AU (AS142064) | ~124.6 ms | 18 | 0.0% | via Global Secure Layer (AS7578) |
| **Oceania** | Sydney, AU (AS31898) | ~131.5 ms | 18 | 0.0% | via Vocus (AS4826) / RETN (AS9002) |
| **Oceania** | Auckland, NZ (AS61138) | ~155.2 ms | 19 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **Europe** | Falkenstein, DE (AS24940) | ~201.0 ms | 18 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **North America** | Toronto, CA (AS36352) | ~207.5 ms | 20 | 0.0% | via Arelion (AS1299) / China Mobile (AS9808) / China Mobile International (AS58453) |
| **North America** | Buffalo, US (AS36352) | ~216.5 ms | 18 | 0.0% | via Cogent (AS174) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Africa** | Cairo, EG (AS136907) | ~225.9 ms | 18 | 0.0% | via Orange (AS5511) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Europe** | Frankfurt, DE (AS31898) | ~242.1 ms | 18 | 0.0% | via GTT (AS3257) / TATA Communications (AS6453) |
| **North America** | Los Angeles, US (AS36352) | ~244.7 ms | 18 | 0.0% | via Cogent (AS174) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Europe** | Helsinki, FI (AS24940) | ~271.3 ms | 14 | 0.0% | via Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Africa** | Johannesburg, ZA (AS60068) | ~271.9 ms | 12 | 0.0% | via PCCW Global (AS3491) / Gateway Communications (AS31713) |
| **Africa** | Lagos, NG (AS214354) | ~293.7 ms | 18 | 0.0% | via Workonline (AS37271) / NTT (AS2914) / NTT Com Asia (AS9293) |
| **Europe** | Nuremberg, DE (AS197540) | ~307.9 ms | 18 | 0.0% | via Anexia (AS47147) / RETN (AS9002) / TATA Communications (AS6453) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Taipei, Taiwan, China sees **~30.0 ms** via TATA Communications (AS6453) → CTM (AS4609); Asian and Oceania probes span **~30–155 ms**, mainly via **TATA Communications (AS6453) / Global Secure Layer (AS7578) / IIJ (AS2497)**&#8203;.
* **Europe**: European probes observe **~201–308 ms** (Frankfurt ~242.1 ms) via **Lumen (AS3356) / PCCW Global (AS3491) / Gateway Communications (AS31713)**&#8203; → **CTM (AS4609)**&#8203;.
* **North America & Africa**: North America sees **~208–245 ms** (Los Angeles ~244.7 ms) via **Cogent (AS174) / PCCW Global (AS3491) / Gateway Communications (AS31713)**&#8203;; Africa ranges **~226–294 ms** (Cairo ~225.9 ms, Lagos ~293.7 ms) via **PCCW Global (AS3491) / Gateway Communications (AS31713) / Orange (AS5511)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to CTM `202.175.3.8` recorded 0 low-sample loss events (0.0% end-target loss across the board). For MTel `103.237.125.1`, 16 of 16 probes completed a trace (median ~211.6 ms) with 1 trace showing 33.3% loss with 3-packet sampling (Sydney, AS142064), which is characteristic of router ICMP rate limiting rather than a link outage; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Macao, China's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two local carriers that host our Macao, China data center as a routing sanity check:

| Source Region | Probe Location | CTM `202.175.3.8` (AS4609) | MTel `103.237.125.1` (AS133613) |
| :--- | :--- | :--- | :--- |
| Asia | Taipei, Taiwan, China (AS3462) | ~30.0 ms | — |
| Asia | Singapore, SG (AS59253) | ~42.0 ms | — |
| Asia | Tokyo, JP (AS3258) | ~55.6 ms | ~71.1 ms |
| Oceania | Sydney, AU (AS142064) | ~124.6 ms | ~209.1 ms |
| Oceania | Sydney, AU (AS31898) | ~131.5 ms | ~220.6 ms |
| Oceania | Auckland, NZ (AS61138) | ~155.2 ms | ~174.2 ms |
| Europe | Falkenstein, DE (AS24940) | ~201.0 ms | ~204.3 ms |
| North America | Toronto, CA (AS36352) | ~207.5 ms | — |
| North America | Buffalo, US (AS36352) | ~216.5 ms | ~214.0 ms |
| Africa | Cairo, EG (AS136907) | ~225.9 ms | — |
| Europe | Frankfurt, DE (AS31898) | ~242.1 ms | ~192.3 ms |
| North America | Los Angeles, US (AS36352) | ~244.7 ms | ~156.7 ms |
| Europe | Helsinki, FI (AS24940) | ~271.3 ms | ~215.3 ms |
| Africa | Johannesburg, ZA (AS60068) | ~271.9 ms | — |
| Africa | Lagos, NG (AS214354) | ~293.7 ms | ~319.1 ms |
| Europe | Nuremberg, DE (AS197540) | ~307.9 ms | ~180.3 ms |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **CTM ~212.0 ms**, MTel ~211.6 ms. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# CTM / Companhia de Telecomunicações de Macau (AS4609)
ping -c 10 202.175.3.8
mtr -rwzc 50 202.175.3.8

# MTel / MTel Telecommunication Company Ltd. (AS133613)
ping -c 10 103.237.125.1
mtr -rwzc 50 103.237.125.1

# Globalping from World
globalping mtr 202.175.3.8 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 202.175.3.8
tracert -d 202.175.3.8
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"202.175.3.8","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Taipei, Taiwan, China (AS3462) -> 202.175.3.8 | Avg: 30.0 ms | Hops: 16 | Loss: 0.0%
13. AS4609 z54l202.static.ctm.net (202.175.54.202)                0.0%    0   3 34.3    2.8   1.7
14. AS4609 z1l237.static.ctm.net (202.175.1.237)                  0.0%    0   3 30.3    0.1   0.1
16. AS4609 vassun2.macau.ctm.net (202.175.3.8)                    0.0%    0   3 30.0    0.3   0.4
# Frankfurt, DE (AS31898) -> 202.175.3.8 | Avg: 242.1 ms | Hops: 18 | Loss: 0.0%
12. AS6453  195.219.213.139 (195.219.213.139)                                  66.7%    2   1 237.9    0.0   0.0
15. AS6453  64.86.26.36 (64.86.26.36)                                          66.7%    2   1 239.2    0.0   0.0
18. AS4609  vassun2.macau.ctm.net (202.175.3.8)                                 0.0%    0   3 242.1    0.1   0.0
# Los Angeles, US (AS36352) -> 202.175.3.8 | Avg: 244.7 ms | Hops: 18 | Loss: 0.0%
15. AS4609       z54l202.static.ctm.net (202.175.54.202)                           0.0%    0   3 245.0    4.4   2.6
16. AS4609       z1l237.static.ctm.net (202.175.1.237)                             0.0%    0   3 215.4    4.6   4.1
18. AS4609       vassun2.macau.ctm.net (202.175.3.8)                               0.0%    0   3 244.7    0.1   0.0
# Sydney, AU (AS31898) -> 202.175.3.8 | Avg: 131.5 ms | Hops: 18 | Loss: 0.0%
15. AS4609  z54l202.static.ctm.net (202.175.54.202)                 0.0%    0   3 138.6    4.9   2.9
16. AS4609  z1l237.static.ctm.net (202.175.1.237)                   0.0%    0   3 132.7    0.2   0.1
18. AS4609  vassun2.macau.ctm.net (202.175.3.8)                     0.0%    0   3 131.5    0.2   0.2
```

## FAQ

### Who is a Macao, China dedicated server best suited for?
Ideal for businesses targeting users in Macao, China and the Greater Bay Area, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery) that benefit from local connectivity across CTM and MTel (~30–155 ms across Asian and Oceania probes to CTM's network, and ~201–308 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 CTM traces reached their target with 0.0% loss, and all 16 MTel traces reached their target (one Sydney probe showed 33.3% low-sample loss); always run a longer test (`mtr -rwzc 50 202.175.3.8` or `mtr -rwzc 50 103.237.125.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Macao Dedicated Server page](https://www.gowebing.com/macao-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
