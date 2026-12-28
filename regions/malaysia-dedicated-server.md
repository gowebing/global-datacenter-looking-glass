# Malaysia Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Malaysia.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 28, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Malaysia's two largest domestic telecom operators — **Telekom Malaysia / TM** (`202.188.3.1`, AS4788) and **Maxis / Binariang Berhad** (`121.122.0.1`, AS9534) — and **our Malaysia data center (Jalan Teknologi 5, Kota Damansara, Selangor) is located with these two domestic carriers**, so these addresses directly reflect the local carrier paths serving our servers. Each address is live and ICMP-responsive, geolocated in Malaysia, and its origin ASN was verified via RIPEstat prefix-overview, APNIC WHOIS and ipinfo before running 16-probe Globalping MTR traces. Gowebing's Malaysia dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for domestic routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Malaysia (data center at Jalan Teknologi 5, Kota Damansara, Selangor, with native local IP resources serving Malaysia and Southeast Asia) |
| **Test IP (IPv4)**&#8203; | Telekom Malaysia `202.188.3.1` (AS4788) · Maxis `121.122.0.1` (AS9534) |
| **Details & Pricing** | [Gowebing Malaysia Dedicated Server](https://www.gowebing.com/malaysia-dedicated-server) |
| **Upstream / Peering** | Our Malaysia data center is located with the country's two largest domestic carriers, **Telekom Malaysia (AS4788)**&#8203; and **Maxis / Binariang Berhad (AS9534)**&#8203;, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Hurricane Electric (AS6939), TATA Communications (AS6453), Cogent (AS174), Ezee Fiber (AS35847), Megaport (AS49915), Global Secure Layer (AS7578), SEACOM (AS37100), Workonline (AS37271), Leaseweb Singapore (AS59253) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all four published Malaysia plans ($259–$499/month); Intel Xeon E3-1230 and dual Xeon E5-2620 CPUs, 8–64 GB RAM and 1 TB SATA storage |
| **DDoS Protection** | Firewall & Intrusion Detection System, customer portal with null routing, IP management and traffic/bandwidth measurements; free OS installation, remote power reboots and dedicated IPMI / iKVM access on every server |
| **Routing / SLA** | 100% network and power uptime SLA; ISO certified top-tier facility with carrier-grade redundant power supply, precision cooling, 24/7 on-site security and video surveillance; free OS installation (CentOS, Windows, Ubuntu, Debian, FreeBSD, Fedora) and private networking support |
| **Benchmark Source** | Globalping MTR network (Dec 28, 2026; 16 global probes, 3 packets/hop, 2 domestic carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 28, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Telekom Malaysia `202.188.3.1` (AS4788): 16 of 16 probes completed a full trace to the target; median latency ~196.9 ms, min ~11.3 ms (Kuala Lumpur), max ~317.0 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Asia** | Kuala Lumpur, MY (AS4788) | ~11.3 ms | 4 | 0.0% | Direct / unlabeled hops |
| **Asia** | Singapore, SG (AS59253) | ~16.1 ms | 8 | 0.0% | via TATA Communications (AS6453) |
| **Oceania** | Sydney, AU (AS142064) | ~97.1 ms | 6 | 0.0% | Direct / unlabeled hops |
| **Oceania** | Auckland, NZ (AS61138) | ~120.9 ms | 17 | 0.0% | via Megaport (AS49915) / Global Secure Layer (AS7578) |
| **Europe** | Frankfurt, DE (AS31898) | ~161.7 ms | 7 | 0.0% | via Hurricane Electric (AS6939) |
| **Europe** | Falkenstein, DE (AS24940) | ~171.7 ms | 12 | 0.0% | via Hurricane Electric (AS6939) |
| **Europe** | Nuremberg, DE (AS24940) | ~171.9 ms | 12 | 0.0% | via Hurricane Electric (AS6939) |
| **Europe** | Helsinki, FI (AS24940) | ~192.3 ms | 12 | 0.0% | via Hurricane Electric (AS6939) |
| **Oceania** | Sydney, AU (AS31898) | ~201.4 ms | 4 | 0.0% | Direct / unlabeled hops |
| **Asia** | Tokyo, JP (AS3258) | ~221.8 ms | 14 | 0.0% | via Hurricane Electric (AS6939) |
| **Africa** | Lagos, NG (AS214354) | ~261.6 ms | 11 | 0.0% | via Workonline (AS37271) / Hurricane Electric (AS6939) |
| **North America** | Houston, US (AS399646) | ~263.5 ms | 15 | 0.0% | via Ezee Fiber (AS35847) / Hurricane Electric (AS6939) |
| **North America** | Buffalo, US (AS36352) | ~291.1 ms | 18 | 0.0% | via Cogent (AS174) / TATA Communications (AS6453) |
| **North America** | Los Angeles, US (AS36352) | ~301.7 ms | 18 | 0.0% | via Cogent (AS174) / TATA Communications (AS6453) |
| **Africa** | Cape Town, ZA (AS37053) | ~305.0 ms | 19 | 0.0% | via SEACOM (AS37100) |
| **Africa** | Johannesburg, ZA (AS395092) | ~317.0 ms | 11 | 0.0% | via Hurricane Electric (AS6939) |

### Key Routing Observations
* **Asia-Pacific & Oceania**: Nearest probe in Kuala Lumpur sees **~11.3 ms** Direct / unlabeled hops → Telekom Malaysia (AS4788); Asian and Oceania probes span **~11–222 ms**, mainly via **TATA Communications (AS6453) / Megaport (AS49915) / Global Secure Layer (AS7578)**&#8203;.
* **Europe**: European probes observe **~162–192 ms** (Frankfurt ~161.7 ms) via **Hurricane Electric (AS6939)**&#8203; → **Telekom Malaysia (AS4788)**&#8203;.
* **North America & Africa**: North America sees **~264–302 ms** (Los Angeles ~301.7 ms) via **Cogent (AS174) / TATA Communications (AS6453) / Ezee Fiber (AS35847)**&#8203;; Africa ranges **~262–317 ms** via **Hurricane Electric (AS6939) / Workonline (AS37271) / SEACOM (AS37100)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to TM `202.188.3.1` and 16 to Maxis `121.122.0.1` recorded 0 / 0 low-sample loss events respectively — all 32 traces reached their target with 0.0% end-target loss and no ICMP filtering at the carrier border in this run. Intermittent `(waiting for reply)` hops on other runs usually reflect router ICMP rate limiting rather than an outage; re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Malaysia's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 28, 2026) comparing the two domestic carriers that host our Malaysia data center as a routing sanity check:

| Source Region | Probe Location | Telekom Malaysia `202.188.3.1` (AS4788) | Maxis `121.122.0.1` (AS9534) |
| :--- | :--- | :--- | :--- |
| Asia | Kuala Lumpur, MY (AS4788) | ~11.3 ms | — |
| Asia | Singapore, SG (AS59253) | ~16.1 ms | — |
| Oceania | Sydney, AU (AS142064) | ~97.1 ms | ~125.4 ms |
| Oceania | Auckland, NZ (AS61138) | ~120.9 ms | ~148.6 ms |
| Europe | Frankfurt, DE (AS31898) | ~161.7 ms | ~188.0 ms |
| Europe | Falkenstein, DE (AS24940) | ~171.7 ms | ~194.3 ms |
| Europe | Nuremberg, DE (AS24940) | ~171.9 ms | ~191.5 ms |
| Europe | Helsinki, FI (AS24940) | ~192.3 ms | ~228.7 ms |
| Oceania | Sydney, AU (AS31898) | ~201.4 ms | ~127.1 ms |
| Asia | Tokyo, JP (AS3258) | ~221.8 ms | ~116.2 ms |
| Africa | Lagos, NG (AS214354) | ~261.6 ms | ~270.6 ms |
| North America | Houston, US (AS399646) | ~263.5 ms | — |
| North America | Buffalo, US (AS36352) | ~291.1 ms | ~270.5 ms |
| North America | Los Angeles, US (AS36352) | ~301.7 ms | ~217.9 ms |
| Africa | Cape Town, ZA (AS37053) | ~305.0 ms | — |
| Africa | Johannesburg, ZA (AS395092) | ~317.0 ms | — |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **Telekom Malaysia ~196.9 ms**, Maxis ~192.9 ms. These are two distinct domestic carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Telekom Malaysia / TM (AS4788)
ping -c 10 202.188.3.1
mtr -rwzc 50 202.188.3.1

# Maxis / Binariang Berhad (AS9534)
ping -c 10 121.122.0.1
mtr -rwzc 50 121.122.0.1

# Globalping from World
globalping mtr 202.188.3.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 202.188.3.1
tracert -d 202.188.3.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"202.188.3.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 28, 2026)

```text
# Kuala Lumpur, MY (AS4788) -> 202.188.3.1 | Avg: 11.3 ms | Hops: 4 | Loss: 0.0%
2. AS4788 180.74.47.65 (180.74.47.65)               0.0%    0   3  4.1    0.3   0.4
3. AS???  10.55.52.246 (10.55.52.246)              33.3%    1   2  4.9    0.0   0.0
4. AS4788 kbu01-ether0-0.tm.net.my (202.188.3.1)    0.0%    0   3 11.3    4.4   2.8
# Frankfurt, DE (AS31898) -> 202.188.3.1 | Avg: 161.7 ms | Hops: 7 | Loss: 0.0%
5. AS6939  port-channel26.core4.mrs1.he.net (184.105.213.246)                0.0%    0   3  14.2    0.0   0.0
6. AS6939  telekom-malaysia-inc.e0-33.switch1.mrs1.he.net (216.66.89.226)    0.0%    0   3 153.0    0.1   0.0
7. AS4788  kbu01-ether0-0.tm.net.my (202.188.3.1)                            0.0%    0   3 161.7    0.5   0.3
# Los Angeles, US (AS36352) -> 202.188.3.1 | Avg: 301.7 ms | Hops: 18 | Loss: 0.0%
15. AS6453 195.219.213.133 (195.219.213.133)                                   33.3%    1   2 168.9    0.1   0.1
16. AS6453 195.219.175.189 (195.219.175.189)                                    0.0%    0   3 155.6    0.3   0.2
18. AS4788 kbu01-ether0-0.tm.net.my (202.188.3.1)                               0.0%    0   3 301.7    0.4   0.2
# Sydney, AU (AS142064) -> 202.188.3.1 | Avg: 97.1 ms | Hops: 6 | Loss: 0.0%
4. AS???    172.31.255.7 (172.31.255.7)               0.0%    0   3  0.2    0.0   0.0
5. AS???    4788.syd.equinix.com (45.127.172.172)     0.0%    0   3 92.7    0.6   0.7
6. AS4788   kbu01-ether0-0.tm.net.my (202.188.3.1)    0.0%    0   3 97.1    0.7   0.9
```

## FAQ

### Who is a Malaysia dedicated server best suited for?
Ideal for businesses targeting users in Malaysia (Kuala Lumpur, Selangor and nationwide) and Southeast Asia, workloads requiring Malaysian data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery) that benefit from local connectivity across Telekom Malaysia and Maxis (~11–222 ms across Asian and Oceania probes to TM's domestic network, and ~162–192 ms from Europe).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 32 domestic carrier traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 202.188.3.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Malaysia Dedicated Server page](https://www.gowebing.com/malaysia-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
