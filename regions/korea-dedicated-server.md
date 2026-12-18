# South Korea Dedicated Server & Global Ping Benchmark

Global latency snapshots, packet-loss observations, routing guidance, and deployment notes for dedicated servers in South Korea using Test IP `112.196.222.1`.

Maintained by [Gowebing](https://www.gowebing.com/) (GOWEBING LTD, UK).

## Node Overview

| Parameter | Details |
| :--- | :--- |
| **Country / Region** | South Korea (Seoul metro) |
| **Test IP (IPv4)** | `112.196.222.1` |
| **Details & Pricing** | [Gowebing Korea Dedicated Server](https://www.gowebing.com/korea-dedicated-server) |
| **Benchmark Source** | MTR.tools Global Ping (305 online probes; 301 responded at snapshot time; note: test was still in progress at ~5% of packets sent) |
| **Regional Highlights** | Sub-10 ms latency from Seoul probes; ~33–74 ms from Tokyo/Osaka; ~61–73 ms from Taipei/Taichung |

## Global Latency Summary by Region

Snapshot metrics from MTR.tools Global Ping against `112.196.222.1` (treat as point-in-time probe observations, not an SLA guarantee):

| Region | Probe Count | Median Latency | Probes With Loss | Key Takeaways |
| :--- | :--- | :--- | :--- | :--- |
| **Asia** | 41 | 66.8 ms | 20 | Fastest regional tier; Seoul probes range from ~3.8 ms to ~9.1 ms avg |
| **Oceania** | 12 | 156 ms | 7 | Sydney ~132–213 ms avg; Perth ~147 ms avg; Guam ~102 ms avg |
| **North America** | 92 | 174 ms | 51 | US West/Pacific NW often ~120–148 ms avg; US East/Central commonly ~155–241 ms avg |
| **Europe** | 132 | 267 ms | 79 | Mostly ~220–330 ms avg; higher variance across transcontinental routes |
| **Middle East** | 7 | 281 ms | 2 | ~254–306 ms avg across Istanbul, Tel Aviv, Baghdad, and UAE probes |
| **South America** | 13 | 322 ms | 6 | ~269–433 ms avg; long-haul transit penalties |
| **Africa** | 8 | 336 ms | 5 | ~270–424 ms avg; limited direct peering |

## Representative Probe Snapshots

| Source Location | Provider / ASN | Loss | Sent | Avg | Best / Worst |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Seoul, KR** | Digital Layer (AS20200) | 0% | 5 | 3.79 ms | 3.08 / 5.84 ms |
| **Seoul, KR** | LG DACOM (AS3786) | 0% | 5 | 5.20 ms | 3.87 / 7.95 ms |
| **Seoul, KR** | LG POWERCOMM (AS17858) | 0% | 5 | 4.82 ms | 4.14 / 5.68 ms |
| **Seoul, KR** | Korea Telecom (AS4766) | 50% | 4 | 9.13 ms | 5.37 / 12.9 ms |
| **Osaka, JP** | xTom (AS4785) | 0% | 3 | 36.5 ms | 35.5 / 38.4 ms |
| **Tokyo, JP** | RustBanned (AS52025) | 0% | 6 | 37.6 ms | 33.2 / 54.9 ms |
| **Taipei, TW** | Fast Line (AS131657) | 0% | 7 | 63.1 ms | 60.9 / 69.7 ms |
| **Singapore, SG** | ExtraVM (AS212238) | 0% | 3 | 66.8 ms | 65.9 / 67.4 ms |
| **Hong Kong, HK** | DMIT (AS906) | 0% | 3 | 44.7 ms | 43.3 / 47.0 ms |
| **Seattle, US** | Pudu (AS47689) | 25% | 8 | 120 ms | 117 / 128 ms |
| **San Jose, US** | DMIT (AS906) | 0% | 6 | 137 ms | 136 / 138 ms |
| **Los Angeles, US** | HostHatch (AS63473) | 0% | 6 | 135 ms | 135 / 136 ms |
| **Ashburn, US** | OneProvider (AS136258) | 0% | 4 | 205 ms | 205 / 206 ms |
| **Frankfurt, DE** | OneProvider (AS136258) | 0% | 5 | 220 ms | 217 / 229 ms |
| **London, UK** | iFog (AS34927) | 0% | 5 | 227 ms | 227 / 227 ms |

## Quick Verification Commands

```bash
ping -c 10 112.196.222.1
mtr -rwzc 50 112.196.222.1
```

## Operational Notes on Packet Loss & Partial Runs

* **In-progress probe snapshots**: The MTR.tools run above was captured while still in progress (`RUNNING · 5% OF PACKETS SENT`), with small per-probe packet counts (typically 2–8 packets). Treat loss percentages as directional until you run longer `mtr -rwzc 50` or TCP/HTTP checks.
* **ICMP filtering vs. congestion**: Single-probe loss (such as 25%–50% on short bursts) can reflect ICMP rate limiting, firewall policies, or asymmetric return paths rather than sustained application packet loss.
* **Cross-check with main specs**: Review hardware options, bandwidth tiers, and currency/billing details on the [Gowebing Korea Dedicated Server page](https://www.gowebing.com/korea-dedicated-server).

## FAQ

### Who should deploy a South Korea dedicated server?
Teams serving South Korean users, gaming/API backends needing single-digit millisecond local RTT, or East Asian workloads where Seoul peering outperforms transpacific routing.

### How fast is `112.196.222.1` from neighboring Asian hubs?
In the captured snapshot, Seoul probes averaged roughly 3.8–9.1 ms, while select Japan, Hong Kong, Taiwan, and Singapore probes ranged roughly from ~35 ms to ~112 ms depending on transit and packet-loss filtering.

### Why do some North American and European probes show packet loss in the table?
Short-sample Global Ping runs frequently trigger ICMP throttling or asymmetric routing artifacts on specific ASNs. Confirm real-world stability with sustained `mtr` reports and application-layer tests from your target cohorts.

### Where can I check plans, OS choices, and availability?
Visit [Gowebing Korea Dedicated Server](https://www.gowebing.com/korea-dedicated-server) for current configurations and ordering details.
