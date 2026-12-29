# Costa Rica Dedicated Server & Global Ping Benchmark

Real-world network routing, Test IP, global latency measurements, and deployment notes for dedicated servers hosted in Costa Rica.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK). Measurements collected with the public [Globalping](https://globalping.io/) probe network on **Dec 29, 2026** (3 packets per hop, 16 probes per target).

> **Test IP note:**&#8203; Both benchmark targets are IP addresses of Costa Rica's two largest local telecom operators — **ICE / Grupo ICE (Instituto Costarricense de Electricidad y Telecom)**&#8203; (`201.200.0.1`, AS11830, Barva / Greater San José Area) and **Cable Tica / Liberty Costa Rica** (`179.50.134.1`, AS52228, San José, `ip1-134-50-179.ct.co.cr`) — and **our Costa Rica data center (RACSA San José Data Center, 300 mts norte del Puente de la Y Griega, Zapote, San José, Costa Rica, operated by the state telecommunications provider) is located with these two local carriers**, so these addresses directly reflect the local carrier paths serving our servers. Both addresses were verified via RIPEstat announced-prefixes / prefix-overview, PTR, ipinfo geolocation and Globalping ICMP checks before running 16-probe MTR traces. Gowebing's Costa Rica dedicated server page does not publish its own Test IP, so these two local carrier IPs are used as the reference for local routing and international reachability. Please keep diagnostic probes polite.

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | Costa Rica (RACSA San José Data Center, 300 mts norte del Puente de la Y Griega, Zapote, San José, Costa Rica, serving Costa Rica, Central America, North America and the Caribbean) |
| **Test IP (IPv4)**&#8203; | ICE / Grupo ICE `201.200.0.1` (AS11830) · Cable Tica / Liberty Costa Rica `179.50.134.1` (AS52228) |
| **Details & Pricing** | [Gowebing Costa Rica Dedicated Server](https://www.gowebing.com/rica-dedicated-server) |
| **Upstream / Peering** | Our Costa Rica data center is located with the country's two largest local carriers, **ICE / Grupo ICE (AS11830)**&#8203; and **Cable Tica / Liberty Costa Rica (AS52228)**&#8203;, inside the carrier-neutral RACSA San José facility with direct access to regional fiber backbones and transcontinental submarine cables (MAYA-1, ARCOS), combined with Gowebing's global network of 25 Internet Exchange peering points and 36 PoPs across Europe, the U.S. and Asia with 5.5 Tbps available capacity. Observed international transit and peering: Lumen / Level 3 (AS3356 / AS3549), Arelion (AS1299), Liberty Networks / Columbus Networks (AS23520), Cogent (AS174), GTT (AS3257), PCCW Global (AS3491), Gateway Communications (AS31713), Vocus (AS4826), Liquid Telecommunications (AS30844), Zayo (AS6461), RETN (AS9002), NTT (AS2914), IIJ (AS2497), SoftBank (AS17676), Chunghwa Telecom / HiNet USA (AS3462 / AS9680), Global Secure Layer (AS7578), Bharti Airtel (AS9498), Telkom SA (AS5713), Workonline (AS37271), Anexia (AS47147) |
| **Port / Bandwidth** | 100 Mbps dedicated port and 1 dedicated IPv4 on seven of the eight published Costa Rica plans ($159–$379/month; Server-G is 10 Mbps); Intel Core i3 / i5 / Xeon E3-1230 / E5-2620x2 / E5-2690x2 / E5-2680x2, 4–128 GB RAM, 1 TB SATA storage |
| **DDoS Protection** | Firewall and intrusion detection system included; customer portal and API for firewall rules, null routing, IP management, OS reloads and traffic/bandwidth measurements |
| **Routing / SLA** | 100% network and power uptime SLA; RACSA San José is engineered to Tier III standards with N+1 redundant power and cooling, dual utility feeds, UPS systems and backup generators, carrier-neutral interconnection and direct access to MAYA-1 and ARCOS submarine cable systems; free OS installation (CentOS, Windows, Ubuntu, Debian, FreeBSD, Fedora) and dedicated IPMI / iKVM access |
| **Benchmark Source** | Globalping MTR network (Dec 29, 2026; 16 global probes, 3 packets/hop, 2 local carrier IPs) |

## Typical Latency Measurements

Measured via Globalping MTR probes on **Dec 29, 2026** (3 packets per hop; values reflect probe snapshots, not SLA guarantees). Main table shows ICE / Grupo ICE `201.200.0.1` (AS11830): 16 of 16 probes completed a full trace to the target; median latency ~214.4 ms, min ~79.5 ms (Ashburn), max ~322.7 ms (Singapore).

| Source Region | Probe Location | Est. Latency (Avg) | Hops | End-Target Loss | Routing Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **North America** | Ashburn, US (AS31898) | ~79.5 ms | 7 | 0.0% | via Lumen (AS3356) / Level 3 (AS3549) |
| **North America** | Los Angeles, US (AS36352) | ~91.8 ms | 13 | 0.0% | via ServerCentral / DEFT (AS23352) / Zayo (AS6461) / Lumen (AS3356) |
| **North America** | Buffalo, US (AS36352) | ~95.3 ms | 11 | 0.0% | via GTT (AS3257) / Lumen (AS3356) / Level 3 (AS3549) |
| **Europe** | Nuremberg, DE (AS197540) | ~172.9 ms | 9 | 0.0% | via Anexia (AS47147) / RETN (AS9002) / Level 3 (AS3549) |
| **Europe** | Nuremberg, DE (AS24940) | ~182.7 ms | 12 | 0.0% | via Lumen (AS3356) / Level 3 (AS3549) |
| **Europe** | Falkenstein, DE (AS24940) | ~184.1 ms | 12 | 0.0% | via Lumen (AS3356) / Level 3 (AS3549) |
| **Europe** | Helsinki, FI (AS24940) | ~189.7 ms | 12 | 0.0% | via Lumen (AS3356) / Level 3 (AS3549) |
| **Africa** | Cairo, EG (AS136907) | ~207.6 ms | 13 | 0.0% | via IDDQD-AS (AS8452) / Lumen (AS3356) / Level 3 (AS3549) |
| **Asia** | Tokyo, JP (AS3258) | ~221.3 ms | 17 | 0.0% | via SoftBank (AS17676) / NTT (AS2914) / Lumen (AS3356) |
| **Oceania** | Auckland, NZ (AS61138) | ~239.7 ms | 11 | 0.0% | via Cogent (AS174) / Level 3 (AS3549) / Lumen (AS3356) |
| **Asia** | Taipei, Taiwan, China (AS3462) | ~256.8 ms | 16 | 0.0% | via HiNet USA (AS9680) / Level 3 (AS3549) / Lumen (AS3356) |
| **Oceania** | Sydney, AU (AS31898) | ~261.3 ms | 10 | 0.0% | via Vocus (AS4826) / Lumen (AS3356) / Level 3 (AS3549) |
| **Africa** | Lagos, NG (AS214354) | ~264.1 ms | 9 | 0.0% | via Workonline (AS37271) / Level 3 (AS3549) / Lumen (AS3356) |
| **Oceania** | Sydney, AU (AS142064) | ~268.6 ms | 11 | 0.0% | via Global Secure Layer (AS7578) / Lumen (AS3356) / Level 3 (AS3549) |
| **Africa** | Cape Town, ZA (AS37053) | ~302.3 ms | 12 | 0.0% | via Telkom SA (AS5713) / Lumen (AS3356) / Level 3 (AS3549) |
| **Asia** | Singapore, SG (AS8888) | ~322.7 ms | 13 | 0.0% | via PCCW Global (AS3491) / Gateway Communications (AS31713) / Level 3 (AS3549) |

### Key Routing Observations
* **North America**: Nearest probe in Ashburn, US sees **~79.5 ms** via Lumen (AS3356) / Level 3 (AS3549) → ICE / Grupo ICE (AS11830); North American probes span **~80–95 ms** (Ashburn ~79.5 ms, Los Angeles ~91.8 ms, Buffalo ~95.3 ms) via **Lumen (AS3356) / Level 3 (AS3549) / ServerCentral / DEFT (AS23352) / Zayo (AS6461)**&#8203;.
* **Europe**: European probes observe **~173–190 ms** (Nuremberg ~172.9 ms, Falkenstein ~184.1 ms, Helsinki ~189.7 ms) via **Level 3 (AS3549) / Lumen (AS3356) / Anexia (AS47147) / RETN (AS9002)**&#8203; → ICE / Grupo ICE (AS11830).
* **Asia-Pacific & Oceania**: Asian and Oceania probes span **~221–323 ms** (Tokyo ~221.3 ms, Taipei ~256.8 ms, Sydney ~261.3 ms, Singapore ~322.7 ms) via **Lumen (AS3356) / Level 3 (AS3549) / SoftBank (AS17676) / NTT (AS2914)**&#8203;.
* **Africa**: African probes observe **~208–302 ms** (Cairo ~207.6 ms, Lagos ~264.1 ms, Cape Town ~302.3 ms) via **Lumen (AS3356) / Level 3 (AS3549) / IDDQD-AS (AS8452) / Workonline (AS37271)**&#8203;.
* **Loss Interpretation**: All 16 complete traces to ICE `201.200.0.1` recorded 0 low-sample loss events (0.0% end-target loss across the board). For Cable Tica `179.50.134.1`, 16 of 16 probes completed a trace (median ~239.7 ms) with 0 loss events. Both Costa Rican carriers allow clean external ICMP measurement on these addresses; if you see `(waiting for reply)` hops or isolated drops from your own network, re-test with `mtr -rwzc 50` before drawing conclusions.

## Cross-Check Against Costa Rica's Two Major Telecom IPs

Same Globalping run (3 packets/hop, Dec 29, 2026) comparing the two local carriers that host our Costa Rica data center as a routing sanity check:

| Source Region | Probe Location | ICE / Grupo ICE `201.200.0.1` (AS11830) | Cable Tica `179.50.134.1` (AS52228) |
| :--- | :--- | :--- | :--- |
| North America | Ashburn, US (AS31898) | ~79.5 ms | — |
| North America | Los Angeles, US (AS36352) | ~91.8 ms | ~79.0 ms |
| North America | Buffalo, US (AS36352) | ~95.3 ms | ~90.8 ms |
| Europe | Nuremberg, DE (AS197540) | ~172.9 ms | ~171.6 ms |
| Europe | Nuremberg, DE (AS24940) | ~182.7 ms | ~172.0 ms |
| Europe | Falkenstein, DE (AS24940) | ~184.1 ms | ~181.9 ms |
| Europe | Helsinki, FI (AS24940) | ~189.7 ms | ~169.7 ms |
| Africa | Cairo, EG (AS136907) | ~207.6 ms | — |
| Asia | Tokyo, JP (AS3258) | ~221.3 ms | ~237.4 ms |
| Oceania | Auckland, NZ (AS61138) | ~239.7 ms | ~256.9 ms |
| Asia | Taipei, Taiwan, China (AS3462) | ~256.8 ms | — |
| Oceania | Sydney, AU (AS31898) | ~261.3 ms | ~263.3 ms |
| Africa | Lagos, NG (AS214354) | ~264.1 ms | ~257.1 ms |
| Oceania | Sydney, AU (AS142064) | ~268.6 ms | ~241.9 ms |
| Africa | Cape Town, ZA (AS37053) | ~302.3 ms | ~300.3 ms |
| Asia | Singapore, SG (AS8888) | ~322.7 ms | — |

Median across complete traces per carrier (16 / 16 of 16 probes respectively; `—` marks probes that were not selected in that carrier's measurement round, since Globalping samples from its probe pool per run): **ICE / Grupo ICE ~214.4 ms**, **Cable Tica / Liberty Costa Rica ~239.7 ms**. These are two distinct local carrier networks — use the comparison as a routing sanity check and always test from your own user locations.

## Quick Test Commands

```bash
# ICE / Grupo ICE (AS11830)
ping -c 10 201.200.0.1
mtr -rwzc 50 201.200.0.1

# Cable Tica / Liberty Costa Rica (AS52228)
ping -c 10 179.50.134.1
mtr -rwzc 50 179.50.134.1

# Globalping from World
globalping mtr 201.200.0.1 from World --limit 16
```

Windows equivalents:

```powershell
ping -n 10 201.200.0.1
tracert -d 201.200.0.1
```

Reproduce via Globalping REST API:

```bash
curl -s -X POST https://api.globalping.io/v1/measurements \
  -H 'Content-Type: application/json' \
  -d '{"type":"mtr","target":"201.200.0.1","locations":[{"continent":"EU"},{"continent":"AS"},{"continent":"NA"},{"continent":"OC"},{"continent":"AF"}],"limit":16,"measurementOptions":{"packets":3}}'
```

## Sample MTR Snapshots (Globalping, Dec 29, 2026)

```text
# Ashburn, US (AS31898) -> 201.200.0.1 | Avg: 79.5 ms | Hops: 7 | Loss: 0.0%
4. AS3549  ae1.9.edge1.maz1.ciriontechnologies.net (200.189.207.254)    0.0%    0   3 49.3    5.5   4.6
5. AS3356  8.243.238.18 (8.243.238.18)                                 33.3%    1   2 80.0    0.6   0.5
7. AS11830 201.200.0.1 (201.200.0.1)                                    0.0%    0   3 79.5    0.1   0.1
# Los Angeles, US (AS36352) -> 201.200.0.1 | Avg: 91.8 ms | Hops: 13 | Loss: 0.0%
10. AS3549  ae1.9.edge1.maz1.ciriontechnologies.net (200.189.207.254)    0.0%    0   3 42.7    0.3   0.3
11. AS3356  8.243.238.18 (8.243.238.18)                                 33.3%    1   2 78.4    4.9   3.5
13. AS11830 201.200.0.1 (201.200.0.1)                                    0.0%    0   3 91.8    0.1   0.1
# Nuremberg, DE (AS197540) -> 201.200.0.1 | Avg: 172.9 ms | Hops: 9 | Loss: 0.0%
6. AS3549   ae1.9.edge1.maz1.ciriontechnologies.net (200.189.207.254)    0.0%    0   3 145.1    0.5   0.3
7. AS3356   8.243.238.18 (8.243.238.18)                                 33.3%    1   2 173.4    0.2   0.2
9. AS11830  201.200.0.1 (201.200.0.1)                                    0.0%    0   3 172.9    0.1   0.1
# Tokyo, JP (AS3258) -> 201.200.0.1 | Avg: 221.3 ms | Hops: 17 | Loss: 0.0%
14. AS3549  ae1.9.edge1.maz1.ciriontechnologies.net (200.189.207.254)    0.0%    0   3 164.3    9.9  11.5
15. AS3356  8.243.221.6 (8.243.221.6)                                   33.3%    1   2 217.0    0.0   0.0
17. AS11830 201.200.0.1 (201.200.0.1)                                    0.0%    0   3 221.3    0.4   0.3
```

## FAQ

### Who is a Costa Rica dedicated server best suited for?
Ideal for businesses targeting users in Costa Rica and Central America, workloads requiring local data residency, and latency-sensitive services (local e-commerce, fintech, gaming, media delivery, and regional API endpoints) that benefit from local connectivity across ICE and Cable Tica (~80–95 ms across North American probes and ~173–190 ms from Europe to ICE's network).

### How should I interpret intermediate timeouts or low-sample ICMP loss?
Intermediate `(waiting for reply)` hops and single-packet drops (such as 33.3% or 66.7% out of 3 ICMP packets) commonly reflect router ICMP rate limiting or filtering rather than an outage. In this run all 16 ICE traces and all 16 Cable Tica traces reached their targets with 0.0% loss; always run a longer test (`mtr -rwzc 50 201.200.0.1` or `mtr -rwzc 50 179.50.134.1`) from your actual target network before ordering.

### Where can I check current hardware specs, pricing, and availability?
Visit the official [Gowebing Costa Rica Dedicated Server page](https://www.gowebing.com/rica-dedicated-server) for current configurations, pricing, OS options, IPMI access, and custom hardware builds.
