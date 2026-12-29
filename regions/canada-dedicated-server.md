
# Canada Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Canada.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 29, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Canada's two largest local telecom operators — **Bell Canada** (`70.25.0.1`, AS577, Toronto / Scarborough, Ontario, `toroon63_gateway.sdsl.bell.ca`) and **Rogers Communications Canada Inc.** (`72.138.0.1`, AS812, Toronto, Ontario, `unallocated-static.rogers.com`) — and **our Canada data center (Vantage Montreal Data Center Campus, 7373 Trans-Canada Highway, Pointe-Claire, Quebec, Canada) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, PTR, ip-api geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Canada dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Canada (Vantage Montreal Data Center Campus at 7373 Trans-Canada Highway, Pointe-Claire, Quebec, Canada, serving Greater Montreal and the wider North American market) |
| **Test IP (IPv4)**&#8203; | Bell Canada `70.25.0.1` (AS577) · Rogers `72.138.0.1` (AS812) |
| **Details & Pricing** | [Gowebing Canada Dedicated Server](https://www.gowebing.com/canada-dedicated-server) |
| **Upstream / Peering** | Our Canada data center is located with the country's two largest local carriers, **Bell Canada (AS577)**&#8203; and **Rogers Communications (AS812)**&#8203;, with multi-carrier peering, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Cogent (AS174), Core-Backbone (AS201011), Zayo (AS6461), Arelion (AS1299), NTT (AS2914), GTT (AS3257), TATA Communications (AS6453), PCCW Global (AS3491), SoftBank (AS17676), Bharti Airtel (AS9498), Global Secure Layer (AS7578), Workonline (AS37271), Anexia (AS47147), Gateway Communications (AS31713), OVHcloud (AS16276), xTom Japan (AS3258), Hetzner (AS24940), netcup (AS197540) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all five published Canada plans ($99–$329/month); Intel Xeon E3-1230 (8 GB / 16 GB RAM), Xeon E-2136 (32 GB RAM) and AMD Ryzen 5 / Ryzen 7 (64 GB / 128 GB RAM) CPUs with 1 TB SATA storage |
| **DDoS Protection** | Firewall and intrusion detection system included; customer portal with server reboots, OS reloads, rescue modes, IP management, null routing, private networking and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA; 150 MW master-planned hyperscale campus powered by 100% renewable Hydro-Québec hydroelectricity, N+1 redundancy with direct-to-chip liquid cooling and ultra-low PUE, carrier-neutral connectivity to major North American backbones and cloud ecosystems; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 29, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 29, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Bell Canada `70.25.0.1` (AS577): 16 of 16 probes completed a full trace to the target; median latency ~150.9 ms, min ~14.0 ms (Buffalo), max ~286.4 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **North America** | Buffalo, US (AS36352) | ~14.0 ms | 12 | 0.0% | via Cogent (AS174) |
| **North America** | Ashburn, US (AS31898) | ~18.0 ms | 7 | 0.0% | Direct / unlabeled hops |
| **North America** | Los Angeles, US (AS36352) | ~60.0 ms | 15 | 0.0% | via Arelion (AS1299) |
| **Europe** | Nuremberg, DE (AS197540) | ~101.3 ms | 9 | 0.0% | via Core-Backbone (AS201011) |
| **Europe** | Falkenstein, DE (AS24940) | ~123.1 ms | 12 | 0.0% | via Core-Backbone (AS201011) |
| **Europe** | Nuremberg, DE (AS24940) | ~125.0 ms | 12 | 0.0% | via Core-Backbone (AS201011) |
| **Europe** | Helsinki, FI (AS24940) | ~131.0 ms | 12 | 0.0% | via Core-Backbone (AS201011) |
| **Africa** | Cairo, EG (AS136907) | ~148.5 ms | 17 | 0.0% | via Cogent (AS174) |
| **Asia** | Tokyo, JP (AS3258) | ~153.3 ms | 19 | 0.0% | via SoftBank (AS17676) / TATA Communications (AS6453) |
| **Oceania** | Sydney, AU (AS142064) | ~186.5 ms | 16 | 0.0% | via Global Secure Layer (AS7578) / GTT (AS3257) |
| **Africa** | Lagos, NG (AS214354) | ~198.7 ms | 15 | 0.0% | via Workonline (AS37271) / NTT (AS2914) |
| **Oceania** | Sydney, AU (AS31898) | ~211.2 ms | 12 | 0.0% | via Cogent (AS174) |
| **Oceania** | Auckland, NZ (AS61138) | ~224.1 ms | 14 | 0.0% | via Cogent (AS174) |
| **Asia** | Singapore, SG (AS31898) | ~236.3 ms | 14 | 0.0% | via NTT (AS2914) |
| **Asia** | Mumbai, IN (AS31898) | ~256.7 ms | 12 | 0.0% | via Bharti Airtel (AS9498) / TATA Communications (AS6453) |
| **Africa** | Johannesburg, ZA (AS395092) | ~286.4 ms | 10 | 0.0% | Direct / unlabeled hops |

### Key Routing Observations
* **North America**: Nearest probe in Buffalo, US sees **~14.0 ms** via Cogent (AS174) → Bell (AS577); North American probes span **~14–60 ms** (Ashburn ~18.0 ms, Los Angeles ~60.0 ms) via **Cogent (AS174) / Arelion (AS1299)**&#8203;.
* **Europe**: European probes observe **~101–131 ms** (Nuremberg ~101.3 ms, Falkenstein ~123.1 ms, Helsinki ~131.0 ms) via **Core-Backbone (AS201011)**&#8203; → Bell (AS577).
* **Asia-Pacific & Africa**: Asian and Oceania probes span **~153–257 ms** (Tokyo ~153.3 ms, Sydney ~186.5 ms, Singapore ~236.3 ms) via **TATA Communications (AS6453) / Cogent (AS174) / SoftBank (AS17676) / Global Secure Layer (AS7578)**&#8203;; Africa ranges **~148–286 ms** (Cairo ~148.5 ms, Johannesburg ~286.4 ms) via **Cogent (AS174) / Workonline (AS37271) / NTT (AS2914)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to Bell `70.25.0.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For Rogers `72.138.0.1`, 16 of 16 probes completed a trace (median ~161.4 ms) with 0 loss events. Both Canadian carriers allow clean external ICMP measurement on these addresses; if you see `(waiting for reply)` hops or isolated drops from your own network, re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Canada's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 29, 2026) comparing the two local carriers that host our Canada data center as a routing sanity check:

| Source Region | Probe Location | Bell `70.25.0.1` (AS577) | Rogers `72.138.0.1` (AS812) |
| :--- | :--- | :--- | :--- |
| North America | Buffalo, US (AS36352) | ~14.0 ms | ~5.6 ms |
| North America | Ashburn, US (AS31898) | ~18.0 ms | — |
| North America | Los Angeles, US (AS36352) | ~60.0 ms | ~62.8 ms |
| Europe | Nuremberg, DE (AS197540) | ~101.3 ms | ~110.5 ms |
| Europe | Falkenstein, DE (AS24940) | ~123.1 ms | ~97.3 ms |
| Europe | Nuremberg, DE (AS24940) | ~125.0 ms | ~96.9 ms |
| Europe | Helsinki, FI (AS24940) | ~131.0 ms | ~113.7 ms |
| Africa | Cairo, EG (AS136907) | ~148.5 ms | ~142.6 ms |
| Asia | Tokyo, JP (AS3258) | ~153.3 ms | ~180.3 ms |
| Oceania | Sydney, AU (AS142064) | ~186.5 ms | ~190.6 ms |
| Africa | Lagos, NG (AS214354) | ~198.7 ms | ~185.7 ms |
| Oceania | Sydney, AU (AS31898) | ~211.2 ms | ~195.6 ms |
| Oceania | Auckland, NZ (AS61138) | ~224.1 ms | ~190.1 ms |
| Asia | Singapore, SG (AS31898) | ~236.3 ms | — |
| Asia | Mumbai, IN (AS31898) | ~256.7 ms | ~259.0 ms |
| Africa | Johannesburg, ZA (AS395092) | ~286.4 ms | ~256.6 ms |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **Bell ~150.9 ms**, **Rogers ~161.4 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Bell Canada (AS577)
ping -c 10 70.25.0.1
mtr -rwzc 50 70.25.0.1

# Rogers Communications (AS812)
ping -c 10 72.138.0.1
mtr -rwzc 50 72.138.0.1

# Globalping from World
globalping mtr 70.25.0.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 70.25.0.1
tracert -d 70.25.0.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"70.25.0.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 29, 2026)

```text
# Buffalo, US (AS36352) -> 70.25.0.1 | Avg: 14.0 ms | Hops: 12 | Loss: 0.0%
10. AS??? 142.124.125.83 (142.124.125.83)                           0.0%    0   3 14.9    0.5   0.5
11. AS??? 142.124.127.202 (142.124.127.202)                         0.0%    0   3 15.7    2.0   1.6
12. AS577 toroon63_gateway.sdsl.bell.ca (70.25.0.1)                 0.0%    0   3 14.0    2.0   1.2
# Ashburn, US (AS31898) -> 70.25.0.1 | Avg: 18.0 ms | Hops: 7 | Loss: 0.0%
3. AS???   bx2-ashburn.bell.ca (206.126.236.203)                  0.0%    0   3  1.0    0.1   0.1
4. AS???   142.124.127.78 (142.124.127.78)                        0.0%    0   3 20.7    0.6   0.5
7. AS577   toroon63_gateway.sdsl.bell.ca (70.25.0.1)              0.0%    0   3 18.0    0.0   0.0
# Los Angeles, US (AS36352) -> 70.25.0.1 | Avg: 60.0 ms | Hops: 15 | Loss: 0.0%
13. AS???   142.124.125.83 (142.124.125.83)                        0.0%    0   3 61.8    1.0   0.7
14. AS???   142.124.127.202 (142.124.127.202)                      0.0%    0   3 65.1    2.2   2.5
15. AS577   toroon63_gateway.sdsl.bell.ca (70.25.0.1)              0.0%    0   3 60.0    0.1   0.1
# Nuremberg, DE (AS197540) -> 70.25.0.1 | Avg: 101.3 ms | Hops: 9 | Loss: 0.0%
7. AS???    142.124.123.130 (142.124.123.130)                     0.0%    0   3 104.5    0.2   0.2
8. AS???    142.124.127.202 (142.124.127.202)                     0.0%    0   3 102.0    2.3   2.3
9. AS577    toroon63_gateway.sdsl.bell.ca (70.25.0.1)             0.0%    0   3 101.3    2.7   1.6
```

## FAQ

### Who is a Canada dedicated server best suited for?
Ideal for businesses targeting users in Canada and North America, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across Bell and Rogers (~14–60 ms across North American probes and ~101–131 ms from Europe to Bell's network).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 Bell traces and all 16 Rogers traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 70.25.0.1` or `mtr -rwzc 50 72.138.0.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Canada Dedicated Server page](https://www.gowebing.com/canada-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
