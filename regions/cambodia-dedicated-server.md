# Cambodia Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Cambodia.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Cambodia's two largest local telecom operators — **Metfone / Viettel (Cambodia) Pte. Ltd.** (`175.100.72.1`, AS38623, Phnom Penh) and **Smart Axiata Co., Ltd.** (`103.145.136.1`, AS45498, Phnom Penh) — and **our Cambodia data center (Mekong Datacenter, No. 215, Preah Monivong Boulevard, Phnom Penh 12207) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses are live and ICMP-responsive, geolocated in Phnom Penh, and their origin ASNs were verified via RIPEstat prefix-overview and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Cambodia dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Cambodia (Mekong Datacenter at No. 215, Preah Monivong Boulevard, Phnom Penh 12207, with native local IP resources serving Cambodia and Southeast Asia) |
| **Test IP (IPv4)**&#8203; | Metfone / Viettel Cambodia `175.100.72.1` (AS38623) · Smart Axiata `103.145.136.1` (AS45498) |
| **Details & Pricing** | [Gowebing Cambodia Dedicated Server](https://www.gowebing.com/cambodia-dedicated-server) |
| **Upstream / Peering** | Our Cambodia data center is located with the country's two largest local carriers, **Metfone / Viettel Cambodia (AS38623)**&#8203; and **Smart Axiata (AS45498)**&#8203;, with multi-carrier peering and local Internet exchange connectivity, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: SG.GS (AS24482), Arelion (AS1299), Telstra Global (AS4637), Lumen (AS3356), PCCW Global (AS3491), Orange (AS5511), Global Secure Layer (AS7578), Megaport (AS49915), Telekom Malaysia (AS4788), Gateway Communications (AS31713), China Mobile International (AS58453), Workonline (AS37271), Hetzner (AS24940), OVH (AS16276) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all three published Cambodia plans ($449–$529/month); Intel Xeon E3-1230 CPU, 8–32 GB RAM and 1 TB SATA storage |
| **DDoS Protection** | Optional DDoS mitigation available on every Cambodia server with attack traffic filtered at the network edge; customer portal firewall rules and null routes, plus free firewall and intrusion detection |
| **Routing / SLA** | 100% network and power uptime SLA (99.9% uptime SLA stated for Mekong Datacenter); dual independent municipal power supply, N+1 modular UPS systems, standby diesel generators, N+1 precision air conditioning, cold aisle containment, VESDA ultra-early smoke detection and clean gas fire suppression, multi-factor biometric access control and 24/7 HD CCTV; free OS installation and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Metfone / Viettel Cambodia `175.100.72.1` (AS38623): 16 of 16 probes completed a full trace to the target; median latency ~206.2 ms, min ~43.8 ms (Singapore), max ~311.5 ms (Lagos).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS16276) | ~43.8 ms | 14 | 0.0% | Direct / unlabeled hops |
| **Asia** | Kuala Lumpur, MY (AS4788) | ~70.6 ms | 12 | 0.0% | via SG.GS (AS24482) |
| **Asia** | Tokyo, JP (AS3258) | ~84.3 ms | 13 | 0.0% | via SG.GS (AS24482) |
| **Oceania** | Sydney, AU (AS31898) | ~124.0 ms | 14 | 0.0% | via Telstra (AS1221) / Telstra Global (AS4637) |
| **Oceania** | Sydney, AU (AS142064) | ~140.0 ms | 14 | 0.0% | via Global Secure Layer (AS7578) |
| **Oceania** | Auckland, NZ (AS61138) | ~174.9 ms | 14 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **North America** | Los Angeles, US (AS36352) | ~182.0 ms | 11 | 0.0% | via Arelion (AS1299) |
| **Europe** | Frankfurt, DE (AS31898) | ~203.8 ms | 8 | 0.0% | via SG.GS (AS24482) |
| **Europe** | Falkenstein, DE (AS24940) | ~208.6 ms | 13 | 0.0% | via SG.GS (AS24482) |
| **Europe** | Nuremberg, DE (AS24940) | ~208.8 ms | 13 | 0.0% | via SG.GS (AS24482) |
| **Africa** | Cairo, EG (AS136907) | ~220.0 ms | 15 | 0.0% | via TE Data (AS8452) / Lumen (AS3356) / Orange (AS5511) |
| **Europe** | Helsinki, FI (AS24940) | ~249.2 ms | 10 | 0.0% | via SG.GS (AS24482) |
| **North America** | Kansas City, US (AS32097) | ~257.6 ms | 13 | 0.0% | via Arelion (AS1299) |
| **North America** | Buffalo, US (AS36352) | ~279.8 ms | 13 | 0.0% | via Arelion (AS1299) |
| **Africa** | Johannesburg, ZA (AS136907) | ~310.0 ms | 19 | 0.0% | via AS749 / Vodacom (AS36994) / SG.GS (AS24482) |
| **Africa** | Lagos, NG (AS214354) | ~311.5 ms | 10 | 0.0% | via Workonline (AS37271) / SG.GS (AS24482) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore sees **~43.8 ms** Direct / unlabeled hops → Metfone (AS38623); Asian and Oceania probes span **~44–175 ms**, mainly via **SG.GS (AS24482) / Global Secure Layer (AS7578) / Telstra (AS1221)**&#8203;.
* **Europe**: European probes observe **~204–249 ms** (Frankfurt ~203.8 ms) via **SG.GS (AS24482)**&#8203; → **Metfone (AS38623)**&#8203;.
* **North America & Africa**: North America sees **~182–280 ms** (Los Angeles ~182.0 ms) via **Arelion (AS1299)**&#8203;; Africa ranges **~220–312 ms** (Cairo ~220.0 ms, Lagos ~311.5 ms) via **SG.GS (AS24482) / TE Data (AS8452) / Lumen (AS3356)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to Metfone `175.100.72.1` and 16 to Smart Axiata `103.145.136.1` recorded 0 / 0 low-sample loss events respectively — all 32 traces reached their target with 0.0% end-target loss and no ICMP filtering at the carrier border in this run. Intermittent `(waiting for reply)` hops on other runs usually reflect router ICMP rate limiting rather than an outage; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Cambodia's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two domestic carriers that host our Cambodia data center as a routing sanity check:

| Source Region | Probe Location | Metfone `175.100.72.1` (AS38623) | Smart Axiata `103.145.136.1` (AS45498) |
| :--- | :--- | :--- | :--- |
| Asia | Singapore, SG (AS16276) | ~43.8 ms | — |
| Asia | Kuala Lumpur, MY (AS4788) | ~70.6 ms | — |
| Asia | Tokyo, JP (AS3258) | ~84.3 ms | ~94.2 ms |
| Oceania | Sydney, AU (AS31898) | ~124.0 ms | ~143.7 ms |
| Oceania | Sydney, AU (AS142064) | ~140.0 ms | ~127.2 ms |
| Oceania | Auckland, NZ (AS61138) | ~174.9 ms | ~150.0 ms |
| North America | Los Angeles, US (AS36352) | ~182.0 ms | ~201.5 ms |
| Europe | Frankfurt, DE (AS31898) | ~203.8 ms | ~261.1 ms |
| Europe | Falkenstein, DE (AS24940) | ~208.6 ms | ~210.9 ms |
| Europe | Nuremberg, DE (AS24940) | ~208.8 ms | ~198.1 ms |
| Africa | Cairo, EG (AS136907) | ~220.0 ms | ~256.2 ms |
| Europe | Helsinki, FI (AS24940) | ~249.2 ms | ~234.1 ms |
| North America | Kansas City, US (AS32097) | ~257.6 ms | ~228.1 ms |
| North America | Buffalo, US (AS36352) | ~279.8 ms | ~259.7 ms |
| Africa | Johannesburg, ZA (AS136907) | ~310.0 ms | — |
| Africa | Lagos, NG (AS214354) | ~311.5 ms | ~363.9 ms |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **Metfone ~206.2 ms**, Smart Axiata ~206.2 ms. These are two distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Metfone / Viettel Cambodia (AS38623)
ping -c 10 175.100.72.1
mtr -rwzc 50 175.100.72.1

# Smart Axiata (AS45498)
ping -c 10 103.145.136.1
mtr -rwzc 50 103.145.136.1

# Globalping from World
globalping mtr 175.100.72.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 175.100.72.1
tracert -d 175.100.72.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"175.100.72.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Singapore, SG (AS16276) -> 175.100.72.1 | Avg: 43.8 ms | Hops: 14 | Loss: 0.0%
12. AS???   103.231.152.191 (103.231.152.191)                0.0%    0   3  1.3    0.2   0.2
13. AS38623 36.37.255.36 (36.37.255.36)                      0.0%    0   3 43.9    0.1   0.1
14. AS38623 dynamic-ip-adsl.metfone.com.kh (175.100.72.1)    0.0%    0   3 43.8    0.1   0.1
# Frankfurt, DE (AS31898) -> 175.100.72.1 | Avg: 203.8 ms | Hops: 8 | Loss: 0.0%
6. AS24482 49.213.24.66 (49.213.24.66)                      0.0%    0   3 204.0    0.4   0.3
7. AS38623 36.37.255.36 (36.37.255.36)                      0.0%    0   3 209.6    3.1   3.6
8. AS38623 dynamic-ip-adsl.metfone.com.kh (175.100.72.1)    0.0%    0   3 203.8    0.0   0.0
# Los Angeles, US (AS36352) -> 175.100.72.1 | Avg: 182.0 ms | Hops: 11 | Loss: 0.0%
 9. AS1299  viettel-ic-380468.ip.twelve99-cust.net (62.115.184.167)    0.0%    0   3 171.1    0.1   0.1
10. AS38623 36.37.255.36 (36.37.255.36)                                0.0%    0   3 190.0    0.9   0.5
11. AS38623 dynamic-ip-adsl.metfone.com.kh (175.100.72.1)              0.0%    0   3 182.0    0.0   0.0
# Sydney, AU (AS31898) -> 175.100.72.1 | Avg: 124.0 ms | Hops: 14 | Loss: 0.0%
12. AS4637  unknown.telstraglobal.net (210.176.138.230)                       0.0%    0   3  96.1    0.8   1.0
13. AS38623 36.37.255.36 (36.37.255.36)                                       0.0%    0   3 147.2   10.0  10.9
14. AS38623 dynamic-ip-adsl.metfone.com.kh (175.100.72.1)                     0.0%    0   3 124.0    0.0   0.0
```

## FAQ

### Who is a Cambodia dedicated server best suited for?
Ideal for businesses targeting users in Cambodia (Phnom Penh, Sihanoukville, Battambang and nationwide) and Southeast Asia, workloads requiring Cambodian data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery) that benefit from local connectivity across Metfone and Smart Axiata (~44–175 ms across Asian and Oceania probes to Metfone's network, and ~204–249 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 32 domestic carrier traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 175.100.72.1` or `mtr -rwzc 50 103.145.136.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Cambodia Dedicated Server page](https://www.gowebing.com/cambodia-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
 
