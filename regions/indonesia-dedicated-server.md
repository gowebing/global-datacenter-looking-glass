# Indonesia Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Indonesia.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:** All benchmark targets are IP addresses of Indonesia's three largest domestic telecom operators — **Telkom Indonesia** (`203.130.196.1`, AS7713, Jakarta, `ns1.telkom.net.id` subnet), **Indosat Ooredoo Hutchison** (`202.152.165.36`, AS4761, Jakarta, `ns2.indosat.com`) and **XL Axiata** (`112.215.37.179`, AS17885, Surabaya, `ns2.xl.net.id`). Each address is live and ICMP-responsive, geolocated in Indonesia, and its origin ASN was verified via [RIPEstat prefix-overview](https://stat.ripe.net/data/prefix-overview/data.json?resource=203.130.196.1) and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Indonesia dedicated server page does not publish its own Test IP, so these three local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Indonesia (East Jakarta; Biznet DCI, Jl. Raya Bogor KM 19, Ciracas, East Jakarta) |
| **Test IP (IPv4)** | Telkom Indonesia `203.130.196.1` (AS7713) · Indosat `202.152.165.36` (AS4761) · XL Axiata `112.215.37.179` (AS17885) |
| **Details & Pricing** | [Gowebing Indonesia Dedicated Server](https://www.gowebing.com/indonesia-dedicated-server) |
| **Upstream / Peering** | Multi-carrier high-capacity BGP backbone with direct access to Indonesia's largest Internet exchange; 25 IX peering points and 36 PoPs across the Gowebing network, 5.5 Tbps available capacity. Measured domestic carriers: Telkom Indonesia (AS7713), Indosat (AS4761), XL Axiata (AS17885), with observed transit Arelion (AS1299), RETN (AS9002), Cogent (AS174), NTT (AS2914), Orange (AS5511), PCCW Global (AS3491), IIJ (AS2497) and Cloudflare (AS13335) |
| **Port / Bandwidth** | 100 Mbps committed bandwidth with dedicated port on plans A–F, 1 Gbps on plan G ($259–$529/month); Dell / Supermicro enterprise hardware with Intel Xeon and AMD EPYC CPUs, DDR4/DDR5 memory and SSD, U.2 or NVMe storage |
| **DDoS Protection** | Optional edge DDoS mitigation on every Indonesia server; customer-portal firewall rules and null routes; free firewall and intrusion detection system |
| **Routing / SLA** | 99.99% uptime SLA (Biznet DCI Jakarta) and 100% network & power uptime SLA on dedicated servers; Tier-III carrier-grade facility supporting thousands of racks, dual independent city power feeds, N+1 modular UPS, redundant diesel generators, cold aisle containment, VESDA and FM200 fire suppression, biometric access and 24/7 CCTV; dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 3 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Telkom Indonesia `203.130.196.1` (AS7713): 15 of 16 probes completed a full trace to the target with 0.0% end-target loss; median latency ~199.7 ms, min ~14.7 ms (Singapore), max ~345.6 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Singapore, SG (AS31898) | ~14.7 ms | 8 | 0.0% | via Arelion (AS1299) |
| **Asia** | Tokyo, JP (AS3258) | ~87.9 ms | 14 | 0.0% | via IIJ (AS2497) |
| **Oceania** | Sydney, AU (AS142064) | ~105.4 ms | 13 | 0.0% | via Global Secure Layer (AS7578) |
| **Oceania** | Sydney, AU (AS31898) | ~106.1 ms | 12 | 0.0% | via Vocus (AS4826) |
| **Oceania** | Auckland, NZ (AS61138) | ~128.1 ms | 14 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **Europe** | Frankfurt, DE (AS31898) | ~165.7 ms | 9 | 0.0% | via Arelion (AS1299) |
| **Asia** | Mumbai, IN (AS31898) | ~171.7 ms | 9 | 0.0% | via Bharti Airtel (AS9498) |
| **Europe** | Helsinki, FI (AS24940) | ~199.7 ms | 9 | 0.0% | Direct / unlabeled hops |
| **Europe** | Nuremberg, DE (AS197540) | ~202.7 ms | 9 | 0.0% | via Anexia (AS47147) |
| **Africa** | Cairo, EG (AS136907) | ~207.4 ms | 13 | 0.0% | via Orange (AS5511) |
| **North America** | Kansas City, US (AS32097) | ~238.6 ms | 13 | 0.0% | via Arelion (AS1299) |
| **North America** | Los Angeles, US (AS36352) | ~239.2 ms | 15 | 0.0% | via Arelion (AS1299) |
| **North America** | Buffalo, US (AS36352) | ~248.3 ms | 13 | 0.0% | via Arelion (AS1299) |
| **Africa** | Lagos, NG (AS214354) | ~291.1 ms | 10 | 0.0% | via Workonline (AS37271) |
| **Africa** | Johannesburg, ZA (AS31898) | ~345.6 ms | 14 | 0.0% | via Workonline (AS37271) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Singapore sees **~14.7 ms** via Arelion (AS1299) → Telkom (AS7713); Tokyo ~87.9 ms via IIJ (AS2497), Mumbai ~171.7 ms via Bharti Airtel (AS9498); Sydney and Auckland sit at **~105–128 ms**.
* **Europe**: Probes observe **~166–203 ms** RTT, mainly via **Arelion (AS1299)**, **Anexia (AS47147)** and **Orange (AS5511)** → **Telkom (AS7713)**, with Hetzner (AS24940) probes reaching Telkom directly.
* **North America & Africa**: North America sees **~239–248 ms** via Arelion (AS1299); Africa ranges **~207–346 ms**, with Cairo ~207.4 ms via Orange (AS5511), and Lagos / Johannesburg ~291–346 ms via Workonline (AS37271).
* **Loss Interpretation**: All 15 complete traces to Telkom `203.130.196.1` recorded 0.0% target loss (one Falkenstein probe returned no hops); Indosat and XL Axiata each returned 16 complete traces, with 1 low-sample 33.3% drop on Indosat (Johannesburg) and 1 on XL Axiata (Kuala Lumpur) — 1 of 3 ICMP packets, typically ICMP rate limiting. Any `(waiting for reply)` intermediate hop reflects router filtering; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Indonesia's Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the three domestic carriers as a routing sanity check:

| Source Region | Probe Location | Telkom `203.130.196.1` (AS7713) | Indosat `202.152.165.36` (AS4761) | XL Axiata `112.215.37.179` (AS17885) |
| :--- | :--- | :--- | :--- | :--- |
| Asia | Tokyo, JP (AS3258) | ~87.9 ms | ~86.9 ms | ~100.3 ms |
| Oceania | Sydney, AU (AS142064) | ~105.4 ms | ~104.0 ms | ~162.3 ms |
| Oceania | Sydney, AU (AS31898) | ~106.1 ms | ~105.4 ms | ~160.7 ms |
| Oceania | Auckland, NZ (AS61138) | ~128.1 ms | ~126.7 ms | ~186.2 ms |
| Europe | Frankfurt, DE (AS31898) | ~165.7 ms | ~182.8 ms | ~204.6 ms |
| Europe | Helsinki, FI (AS24940) | ~199.7 ms | ~188.5 ms | ~206.6 ms |
| North America | Los Angeles, US (AS36352) | ~239.2 ms | ~174.1 ms | ~199.7 ms |
| North America | Buffalo, US (AS36352) | ~248.3 ms | ~245.9 ms | ~258.5 ms |
| Africa | Lagos, NG (AS214354) | ~291.1 ms | ~281.8 ms | ~297.3 ms |

Median across complete traces per carrier (15 / 16 / 16 respectively, 9 probes shared by all three runs): **Telkom ~199.7 ms**, Indosat ~175.7 ms, XL Axiata ~202.1 ms. These are three distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Telkom Indonesia (AS7713)
ping -c 10 203.130.196.1
mtr -rwzc 50 203.130.196.1

# Indosat Ooredoo Hutchison (AS4761)
ping -c 10 202.152.165.36
mtr -rwzc 50 202.152.165.36

# XL Axiata (AS17885)
ping -c 10 112.215.37.179
mtr -rwzc 50 112.215.37.179

# Globalping from World
globalping mtr 203.130.196.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 203.130.196.1
tracert -d 203.130.196.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"203.130.196.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Singapore, SG (AS31898) -> 203.130.196.1 | Avg: 14.7 ms | Hops: 8 | Loss: 0.0%
5. AS1299  telekomunikasi-ic-373812.ip.twelve99-cust.net (62.115.162.251)    0.0%    0   3  2.5    0.1   0.1
6. AS7713  180.240.204.9 (180.240.204.9)                                     0.0%    0   3  3.2    0.1   0.1
8. AS7713  203.130.196.1 (203.130.196.1)                                     0.0%    0   3 14.7    0.0   0.0

# Tokyo, JP (AS3258) -> 203.130.196.1 | Avg: 87.9 ms | Hops: 14 | Loss: 0.0%
11. AS???  telin-as7713.sgix.sg (103.16.102.34)    0.0%    0   3 99.7   32.7  20.5
12. AS7713 180.240.191.165 (180.240.191.165)       0.0%    0   3 75.9    0.1   0.1
14. AS7713 203.130.196.1 (203.130.196.1)           0.0%    0   3 87.9    0.1   0.1

# Frankfurt, DE (AS31898) -> 203.130.196.1 | Avg: 165.7 ms | Hops: 9 | Loss: 0.0%
6. AS1299  telekomunikasi-ic-363501.ip.twelve99-cust.net (213.248.76.169)    0.0%    0   3  16.3    0.0   0.0
7. AS7713  180.240.196.56 (180.240.196.56)                                   0.0%    0   3 155.6    0.1   0.1
9. AS7713  203.130.196.1 (203.130.196.1)                                     0.0%    0   3 165.7    0.0   0.0

# Los Angeles, US (AS36352) -> 203.130.196.1 | Avg: 239.2 ms | Hops: 15 | Loss: 0.0%
12. AS1299 telekomunikasi-ic-363501.ip.twelve99-cust.net (213.248.76.169)    0.0%    0   3 152.1    0.0   0.0
13. AS7713 180.240.196.56 (180.240.196.56)                                  33.3%    1   2 226.8    0.2   0.1
15. AS7713 203.130.196.1 (203.130.196.1)                                     0.0%    0   3 239.2    0.0   0.0
```

## FAQ

### Who is an Indonesia dedicated server best suited for?
Ideal for businesses targeting users in Indonesia and Southeast Asia, workloads requiring Indonesian data residency, and latency-sensitive services (fintech, local e-commerce, gaming, media delivery) that benefit from direct access to Indonesia's largest Internet exchange and regional peering (~15–172 ms across Asian and Oceania probes to Telkom's domestic network, and ~166–203 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. Always run a longer test (`mtr -rwzc 50 203.130.196.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Indonesia Dedicated Server page](https://www.gowebing.com/indonesia-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
