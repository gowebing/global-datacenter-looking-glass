# Mexico Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Mexico.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 29, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Mexico's two largest local telecom operators — **Telmex / Uninet (Teléfonos de México, América Móvil)**&#8203; (`189.240.64.1`, AS8151, Mexico City, `rclea-mex-culhuacan-72-ge0-0-1-1.uninet.net.mx`) and **izzi telecom / Cablevisión** (`189.216.40.1`, AS28548, Mexico City, `customer-189-216-40-1.cablevision.net.mx`) — and **our Mexico data center (KIO Networks Querétaro Data Center, Av. Antea 1050, Parque Industrial Querétaro, 76220 Santiago de Querétaro, Qro., Mexico) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, PTR, ipinfo geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Mexico dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Mexico (KIO Networks Querétaro Data Center, Av. Antea 1050, Parque Industrial Querétaro, 76220 Santiago de Querétaro, Qro., Mexico, serving Mexico, North America and Latin America) |
| **Test IP (IPv4)**&#8203; | Telmex / Uninet `189.240.64.1` (AS8151) · izzi / Cablevisión `189.216.40.1` (AS28548) |
| **Details & Pricing** | [Gowebing Mexico Dedicated Server](https://www.gowebing.com/mexico-dedicated-server) |
| **Upstream / Peering** | Our Mexico data center is located with the country's two largest local carriers, **Telmex / Uninet (AS8151)**&#8203; and **izzi / Cablevisión (AS28548)**&#8203;, inside the carrier-neutral KIO Networks Querétaro campus with direct cloud interconnection and diverse fiber routes, combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Arelion (AS1299), Zayo (AS6461), Cogent (AS174), Operbes (AS18734), Transtelco (AS32098), Hurricane Electric (AS6939), NTT (AS2914), GTT (AS3257), Core-Backbone (AS201011), Proximus / BICS (AS6774), RETN (AS9002), Global Secure Layer (AS7578), Bharti Airtel (AS9498), SoftBank (AS17676), Chunghwa Telecom / HiNet USA (AS3462 / AS9680), Workonline (AS37271), Liquid Intelligent Technologies (AS37153), AfricaINX (AS37179), Anexia (AS47147) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on all five published Mexico plans ($299–$549/month); Intel Xeon E3-1230 / E3-1271 / E5-2620x2 / E5-2680x2, 8–128 GB RAM, 1 TB SATA storage |
| **DDoS Protection** | Firewall and intrusion detection system included; customer portal and API for firewall rules, null routing, IP management, OS reloads and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA; KIO Networks Querétaro is engineered to Uptime Institute Tier III standards with dual utility feeds, N+1 UPS and backup generators, fully redundant power and cooling, carrier-neutral interconnection and diverse fiber routes across Mexico, the United States and Latin America; free OS installation (CentOS, Windows, Ubuntu, Debian, FreeBSD, Fedora) and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 29, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 29, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows Telmex / Uninet `189.240.64.1` (AS8151): 16 of 16 probes completed a full trace to the target; median latency ~202.6 ms, min ~38.6 ms (Los Angeles), max ~324.3 ms (Johannesburg).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **North America** | Los Angeles, US (AS36352) | ~38.6 ms | 10 | 0.0% | via Cogent (AS174) |
| **North America** | Edmonton, CA (AS852) | ~104.8 ms | 13 | 0.0% | via Hurricane Electric (AS6939) |
| **North America** | Buffalo, US (AS36352) | ~111.3 ms | 12 | 0.0% | via Arelion (AS1299) |
| **Asia** | Tokyo, JP (AS3258) | ~140.5 ms | 11 | 0.0% | via Hurricane Electric (AS6939) |
| **Oceania** | Sydney, AU (AS142064) | ~171.2 ms | 14 | 0.0% | via Global Secure Layer (AS7578) |
| **Oceania** | Auckland, NZ (AS61138) | ~191.9 ms | 9 | 0.0% | via Hurricane Electric (AS6939) |
| **Oceania** | Sydney, AU (AS31898) | ~195.4 ms | 12 | 0.0% | via Cogent (AS174) |
| **Europe** | Nuremberg, DE (AS197540) | ~197.9 ms | 11 | 0.0% | via Anexia (AS47147) / Arelion (AS1299) |
| **Europe** | Helsinki, FI (AS24940) | ~207.3 ms | 22 | 0.0% | via Arelion (AS1299) |
| **Europe** | Nuremberg, DE (AS24940) | ~218.3 ms | 21 | 0.0% | via Arelion (AS1299) |
| **Europe** | Falkenstein, DE (AS24940) | ~221.6 ms | 22 | 0.0% | via Arelion (AS1299) |
| **Africa** | Cairo, EG (AS136907) | ~224.7 ms | 20 | 0.0% | via Cogent (AS174) |
| **Asia** | Singapore, SG (AS16509) | ~225.6 ms | 10 | 0.0% | via NTT (AS2914) |
| **Africa** | Lagos, NG (AS214354) | ~271.3 ms | 12 | 0.0% | via Workonline (AS37271) / Hurricane Electric (AS6939) |
| **Asia** | Mumbai, IN (AS31898) | ~271.4 ms | 10 | 0.0% | via Bharti Airtel (AS9498) / Hurricane Electric (AS6939) |
| **Africa** | Johannesburg, ZA (AS60068) | ~324.3 ms | 9 | 0.0% | Direct / unlabeled hops |

### Key Routing Observations
* **North America**: Nearest probe in Los Angeles, US sees **~38.6 ms** via Cogent (AS174) → Telmex / Uninet (AS8151); North American probes span **~39–111 ms** (Los Angeles ~38.6 ms, Edmonton ~104.8 ms, Buffalo ~111.3 ms) via **Cogent (AS174) / Hurricane Electric (AS6939) / Arelion (AS1299)**&#8203;.
* **Europe**: European probes observe **~198–222 ms** (Nuremberg ~197.9 ms, Helsinki ~207.3 ms, Falkenstein ~221.6 ms) via **Arelion (AS1299) / Anexia (AS47147)**&#8203; → Telmex / Uninet (AS8151).
* **Asia-Pacific & Oceania**: Asian and Oceania probes span **~140–271 ms** (Tokyo ~140.5 ms, Sydney ~171.2 ms, Singapore ~225.6 ms, Auckland ~191.9 ms) via **Hurricane Electric (AS6939) / NTT (AS2914) / Bharti Airtel (AS9498) / Global Secure Layer (AS7578)**&#8203;.
* **Africa**: African probes observe **~225–324 ms** (Cairo ~224.7 ms, Lagos ~271.3 ms, Johannesburg ~324.3 ms) via **Cogent (AS174) / Workonline (AS37271) / Hurricane Electric (AS6939)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to Telmex `189.240.64.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For izzi `189.216.40.1`, 16 of 16 probes completed a trace (median ~185.5 ms) with 0 loss events. Both Mexican carriers allow clean external ICMP measurement on these addresses; if you see `(waiting for reply)` hops or isolated drops from your own network, re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Mexico's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 29, 2026) comparing the two local carriers that host our Mexico data center as a routing sanity check:

| Source Region | Probe Location | Telmex / Uninet `189.240.64.1` (AS8151) | izzi / Cablevisión `189.216.40.1` (AS28548) |
| :--- | :--- | :--- | :--- |
| North America | Los Angeles, US (AS36352) | ~38.6 ms | ~57.6 ms |
| North America | Edmonton, CA (AS852) | ~104.8 ms | — |
| North America | Buffalo, US (AS36352) | ~111.3 ms | ~61.0 ms |
| Asia | Tokyo, JP (AS3258) | ~140.5 ms | ~179.3 ms |
| Oceania | Sydney, AU (AS142064) | ~171.2 ms | ~199.9 ms |
| Oceania | Auckland, NZ (AS61138) | ~191.9 ms | ~211.2 ms |
| Oceania | Sydney, AU (AS31898) | ~195.4 ms | ~211.5 ms |
| Europe | Nuremberg, DE (AS197540) | ~197.9 ms | ~143.9 ms |
| Europe | Helsinki, FI (AS24940) | ~207.3 ms | ~172.3 ms |
| Europe | Nuremberg, DE (AS24940) | ~218.3 ms | ~160.2 ms |
| Europe | Falkenstein, DE (AS24940) | ~221.6 ms | ~158.7 ms |
| Africa | Cairo, EG (AS136907) | ~224.7 ms | ~191.7 ms |
| Asia | Singapore, SG (AS16509) | ~225.6 ms | — |
| Africa | Lagos, NG (AS214354) | ~271.3 ms | ~236.8 ms |
| Asia | Mumbai, IN (AS31898) | ~271.4 ms | — |
| Africa | Johannesburg, ZA (AS60068) | ~324.3 ms | — |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **Telmex / Uninet ~202.6 ms**, **izzi / Cablevisión ~185.5 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# Telmex / Uninet (AS8151)
ping -c 10 189.240.64.1
mtr -rwzc 50 189.240.64.1

# izzi telecom / Cablevisión (AS28548)
ping -c 10 189.216.40.1
mtr -rwzc 50 189.216.40.1

# Globalping from World
globalping mtr 189.240.64.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 189.240.64.1
tracert -d 189.240.64.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"189.240.64.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 29, 2026)

```text
# Los Angeles, US (AS36352) -> 189.240.64.1 | Avg: 38.6 ms | Hops: 10 | Loss: 0.0%
 7. AS174   be3243.ccr41.lax05.atlas.cogentco.com (154.54.27.118)               0.0%    0   3  1.1    0.2   0.1
 9. AS???   inet-mex-culhuacan-102-tge0-1-0_0.uninet.net.mx (189.246.133.74)    0.0%    0   3 38.6    0.5   0.6
10. AS8151  rclea-mex-culhuacan-72-ge0-0-1-1.uninet.net.mx (189.240.64.1)       0.0%    0   3 38.6    0.0   0.0
# Buffalo, US (AS36352) -> 189.240.64.1 | Avg: 111.3 ms | Hops: 12 | Loss: 0.0%
10. AS1299  telmex-ic-358805.ip.twelve99-cust.net (213.155.141.11)              33.3%    1   2  62.3    0.0   0.0
11. AS???   inet-mex-culhuacan-102-tge0-0-1_0.uninet.net.mx (189.246.133.114)    0.0%    0   3 112.6    1.8   1.1
12. AS8151  rclea-mex-culhuacan-72-ge0-0-1-1.uninet.net.mx (189.240.64.1)        0.0%    0   3 111.3    0.1   0.1
# Nuremberg, DE (AS197540) -> 189.240.64.1 | Avg: 197.9 ms | Hops: 11 | Loss: 0.0%
 9. AS1299   telmex-ic-358805.ip.twelve99-cust.net (213.155.141.11)              0.0%    0   3 158.3    0.1   0.1
10. AS???    inet-mex-culhuacan-102-tge0-1-0_0.uninet.net.mx (189.246.133.74)    0.0%    0   3 204.8   11.7   7.2
11. AS8151   rclea-mex-culhuacan-72-ge0-0-1-1.uninet.net.mx (189.240.64.1)       0.0%    0   3 197.9    0.0   0.0
# Tokyo, JP (AS3258) -> 189.240.64.1 | Avg: 140.5 ms | Hops: 11 | Loss: 0.0%
 7. AS???  101.203.88.74 (101.203.88.74)                                   66.7%    2   1    4.8    0.0   0.0
 8. AS6939 be15.core1.lax2.he.net (184.105.65.96)                          66.7%    2   1  101.4    0.0   0.0
11. AS8151 rclea-mex-culhuacan-72-ge0-0-1-1.uninet.net.mx (189.240.64.1)    0.0%    0   3  140.5    0.1   0.1
```

## FAQ

### Who is a Mexico dedicated server best suited for?
Ideal for businesses targeting users in Mexico and Latin America, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across Telmex and izzi (~39–111 ms across North American probes and ~198–222 ms from Europe to Telmex's network).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 Telmex traces and all 16 izzi traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 189.240.64.1` or `mtr -rwzc 50 189.216.40.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Mexico Dedicated Server page](https://www.gowebing.com/mexico-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
