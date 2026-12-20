# ColoCrossing Los Angeles Colocation Pricing: What Does $59/Month Include, What Do Half and Full Cabinets Cost, and Which Tier Do You Need? (Four-Tier Table + Fees to Ask About)

ColoCrossing's published entry price for Los Angeles colocation is **$59/month for 1U** at 1200 W 7th St., Los Angeles, CA 90017. That single figure is the only firm public number attached to this facility, and it buys a specific, fairly small amount of space, power and bandwidth. Half cabinets, full cabinets and private cages are priced per deployment, so the honest answer for anything above one server is "get a quote."

What follows is what the $59 covers down to the amp and the IP block, which line items typically land on top of it, how the number sits against Los Angeles wholesale and national retail benchmarks, and a tier-by-tier rule for matching your hardware to the right product.

## Quick pick before you read the rest

> **One or two low-power servers under about 100W each → the 1U single-server plan at $59/month.**
> **More than roughly 10U of hardware, or any box that pulls a sustained 200W+ → skip straight to a half or full cabinet quote.** The $59 plan does not scale into a rack by adding zeros; power, cooling and cross-connects get priced separately.

👉 [Check the current Los Angeles colocation entry price](https://cloud.colocrossing.com/aff.php?aff=2350)

## All four tiers side by side

ColoCrossing sells Los Angeles space in four configurations. Only the first has a published price that has been reconfirmed recently.

| Configuration | Space and power (as published) | Price | Who it fits | Order |
| --- | --- | --- | --- | --- |
| Single server (1U) | 1U rack space, 1A/120V, 100 Mbps bandwidth on a 1 Gbps port, /29 IPv4 | **$59/mo** (list) | One low-power server, a router, a lab box, a first US-West presence | [Start with 1U](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Half cabinet | Roughly half a 42U cabinet (industry half cabinets run 20–23U); power sized to your load | Quote required. ColoCrossing pages from late 2024 listed **$699/mo**; not reconfirmed since | 8–15 servers, a growing SaaS or game backend | [Request a half cabinet quote](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Full cabinet | 42U, power and cooling sized to the deployment; high-density power available for HPC and ML loads | Quote required; no public list price | 20+ servers, dense compute, sustained multi-kW draw | [Price a full cabinet](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Private cage | Locked enclosure holding multiple cabinets, custom security and access rules | Quote required; no public list price | Compliance-driven isolation, mixed-vendor equipment, dedicated access control | [Ask about a private cage](https://cloud.colocrossing.com/aff.php?aff=2350) |

Two caveats on that table. The $699 half-cabinet figure comes from ColoCrossing's own site as it read in late 2024, and nothing more recent confirms it, so treat it as a conversation opener rather than a bookable rate. And if you compare it to the $59 1U price, note that a half cabinet carries 20-plus times the space and far more power and cooling, so the jump is not a markup on rack space alone.

High-density deployments (HPC, machine learning, GPUs, anything unusual per rack unit) are handled as a custom configuration with higher-density power distribution and cooling, not as a fixed SKU.

## What the $59 single-server plan actually includes

The line item breakdown matters more than the headline:

- **1U of rack space.** One rack unit, 1.75 inches. Enough for a 1U server, a firewall, a switch, or a router.
- **1A at 120V.** That is 120W at the wall, and US electrical practice derates a continuous load to 80% of the circuit, so plan on roughly **96W usable**. A modern single-socket server with a few drives idles in the 60–90W range and fits. A dual-socket box with 12 drives or a GPU does not. This is the single most common place people get surprised, and it is arithmetic, not policy.
- **100 Mbps of bandwidth on a 1 Gbps port.** The port is gigabit and can be upgraded as high as 100 Gbps; the included commit is 100 Mbps. For a DNS server, a small API, a backup node or a game session host, that is plenty. For video streaming at scale, it is a starting point that you will outgrow.
- **A /29 IPv4 block.** Five usable addresses in practice (eight minus network, gateway and broadcast).

👉 [See the 1U plan and current Los Angeles availability](https://cloud.colocrossing.com/aff.php?aff=2350)

## Where the $59 stops: costs that get quoted on top

Across the colocation market, the base monthly fee normally covers rack or cabinet space, the committed power circuit, cooling, physical security and a basic Remote Hands allowance. Everything else is metered or billed separately, and ColoCrossing's published entry price does not itemize which of these apply to a given deployment. Ask about each one before you sign:

1. **Power beyond the included amp.** Overages are typically billed per kWh or per additional amp circuit. On a 1U plan, going from 1A to 2A changes the monthly number.
2. **Cross-connects.** A physical cable to a carrier or another customer in the building, usually billed monthly per connection plus a one-time install. This is how you reach a second network for redundancy.
3. **IP transit beyond the included commit.** Bandwidth above 100 Mbps, or a dedicated commit rather than a shared port.
4. **Remote Hands beyond the included allowance.** ColoCrossing staffs certified technicians on site 24/7 for hardware installs, troubleshooting and maintenance, but time beyond whatever is bundled is billable.
5. **One-time setup or installation.** Nationally this ranges from $0 to about $2,250 depending on the provider and the size of the deployment.

If that list feels long, it is not a knock on this provider specifically. In a survey of 117 public retail colocation prices from 51 operators across 21 countries, only four listings mentioned cross-connects or Remote Hands at all. Pricing pages in this industry routinely leave the variable costs out, which is why the quote, not the list price, is the real number.

## How $59 compares with the rest of the Los Angeles market

Los Angeles is a competitive market: 20 operators running 23 live data centers, with more than 62 MW of published capacity and one facility marketed as AI-ready. CoreSite operates the most sites in the metro with three; Equinix, Digital Realty, Prime Data Centers (33 MW), Evocative (27 MW), DataBank, Telehouse and a long tail of regional providers all compete for the same racks.

Benchmarks worth holding next to the $59:

| Reference point | Figure | What it tells you |
| --- | --- | --- |
| Los Angeles wholesale, 250–500 kW commitments | **$213/kW/month** (CBRE, H1 2026) | The floor for large power deals, electricity usually excluded |
| Los Angeles full-cabinet list price, market-wide | from **$1,399/mo** | Entry point for a whole cabinet in this metro; not tied to a named operator |
| US retail, 1U | **$59–$99/mo**, typically 1A@120V plus a 1 Gbps port | The $59 sits at the bottom of the national band |
| US retail, half cabinet (20–23U, 2–3 kW) | from **$454/mo** | ColoCrossing's 2024 half-cabinet figure is above this floor |
| US retail, full 42U cabinet (2–5 kW) | from **$600/mo** | Cheapest full cabinets nationally are promotional or power-light |
| US full cabinet, derived per kW | **$212–$1,787/kW/mo**, median $467 | The spread is mostly about how much power and service is bundled |

The takeaway: $59 for 1U is genuinely at the low end of the US retail range, and the Los Angeles wholesale benchmark of $213/kW says nothing about whether a single-server plan is cheap or expensive, because wholesale pricing assumes 250 kW+ commitments and multi-year terms. Where the comparison does bite is at the cabinet level. A 2 kW full cabinet at $600/month works out to roughly $300/kW, which is above the wholesale floor because it bundles power, a port and service. If a quoted cabinet price lands far above the per-kW medians in that table, ask what is included.

For context on how far Los Angeles pricing can stretch, a half cabinet at Psychz Networks lists at $599/month and a full cabinet at 1.92 kW at $907/month plus a $2,250 setup; Hurricane Electric has advertised a promotional 42U cabinet at $600/month. Those are published list prices, not quotes, and availability varies.

## What you are actually buying at 1200 W 7th St.

The facility itself is the part of a colocation purchase that a price table cannot show, and it is where ColoCrossing's Los Angeles site has specific, checkable claims:

- **Network position.** The LA location is marketed at media streaming, gaming, SaaS and global businesses, with direct connections to major carriers and a stated focus on reaching Asia-Pacific markets and West Coast network routes. If your users or partners sit across the Pacific, that routing matters more than a few dollars of monthly difference.
- **Uptime commitment.** A 100% network uptime SLA, backed by redundant architecture and multiple power feeds.
- **Physical security.** Biometric access control, surveillance and controlled facility entry.
- **Spare parts on site.** ColoCrossing states it keeps a parts inventory in the Los Angeles facility so failed hardware can be swapped quickly instead of waiting on a shipment. For a single-server deployment, this is the difference between a two-hour outage and a two-day one.
- **24/7 Remote Hands.** Certified on-site technicians available around the clock for installs, troubleshooting and maintenance.
- **A control panel that does real work.** Power and network port control, bandwidth graphs, rDNS configuration, Remote Hands ticket submission and real-time device monitoring. Being able to power-cycle your own box at 3 a.m. without opening a ticket is worth more than it sounds.
- **Room to grow sideways.** The same account can add server capacity or bandwidth, or extend into the other nine ColoCrossing locations (Buffalo, New York City, Chicago, Dallas, Atlanta, Seattle, San Jose, Toronto, Dublin).

👉 [Ask ColoCrossing what a Los Angeles deployment would cost for your hardware](https://cloud.colocrossing.com/aff.php?aff=2350)

## Questions people ask before signing

**Is 1U at $59 enough for a real workload?**
For one server drawing under about 96W with modest bandwidth, yes. It is a sensible way to put a presence on the West Coast without committing to a cabinet.

**Can I move up to a half or full cabinet later?**
Yes. The product line runs single server, half cabinet, full cabinet, private cage, and ColoCrossing describes upgrades and added resources as part of the offering. Confirm the notice period and whether the move involves a physical relocation within the building.

**Does the price include electricity?**
The 1A/120V circuit is included. Anything beyond that circuit is billed, usually metered. Get the overage rate in writing.

**What about a contract term and setup fee?**
Not published for this facility. Ask directly, along with whether the quoted monthly rate holds for the full term.

**How do I get an exact price?**
Call (800) 518-9716 with a hardware list: number of servers, rack units per server, measured or nameplate wattage per server, bandwidth commit, number of cross-connects, and whether you need a private cage. That list turns a vague quote into a comparable one.

## Which tier to pick

- **A router, a firewall, a backup node, or one low-power server → 1U at $59/month.** Nothing above it makes financial sense at that scale.
- **Two to four servers, still under ~100W each → start at 1U and price the second unit**, or ask whether a multi-unit discount exists before jumping to a half cabinet.
- **8–15 servers, or any single box pulling 300W+ → half cabinet.** This is where included power actually starts to matter.
- **20+ servers or a sustained multi-kW draw → full cabinet**, and ask specifically about high-density power and cooling if you run GPUs or HPC nodes.
- **Mixed vendors, auditors, or separate access rules for different teams → private cage.**

Before you sign anything, confirm four things in writing: the power overage rate, the cross-connect monthly and install fees, the Remote Hands hourly rate beyond the included allowance, and the exact monthly figure after any promotional period ends. Every price in this article is a published list price, not a locked quote, and list prices in this market change with availability.

👉 [Get a Los Angeles colocation quote based on your actual hardware list](https://cloud.colocrossing.com/aff.php?aff=2350)
