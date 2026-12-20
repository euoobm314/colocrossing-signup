# ColoCrossing sign up: where the account gets created, what the order form asks for, and what you pay (VPS from $3.95, colo from $59)

ColoCrossing runs two separate sign-up routes, and picking the wrong one costs you time. A Cloud VPS account is created in the cloud store, which has its own registration and login pages. Colocation and dedicated servers go through the order form in the client portal, where you fill in your contact details, accept two agreements, and finish on a button labelled **Create Order & Generate Invoice**.

Entry prices are monthly and quoted before tax: **Cloud VPS from $3.95**, a **1U colocation slot at $59**, and the dedicated server configuration listed on the portal order page at **$199.95**.

> **Quick pick**
> - One small site, a staging box or a VPN: Cloud VPS 1GB at $3.95/mo (1 vCPU, 25GB SSD, 20TB transfer)
> - You already own the hardware and want it racked: 1U colocation at $59/mo
> - You want a ready-built machine with 256GB RAM and dual NVMe: the $199.95/mo Dual Gold 6152 config
>
> 👉 [Open the ColoCrossing cloud store and start an account](https://cloud.colocrossing.com/aff.php?aff=2350)

## Cloud VPS plans and prices

The cloud store lists six plans, all monthly, all with one IPv4 address and 20TB of transfer on a 1Gbps port.

| Plan | vCPU / RAM | SSD | Transfer | Price/mo | Order |
| --- | --- | --- | --- | --- | --- |
| 1GB | 1 vCPU / 1GB | 25GB | 20TB | $3.95 | [Order the 1GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 2GB | 2 vCPU / 2GB | 50GB | 20TB | $6.95 | [Order the 2GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 4GB | 3 vCPU / 4GB | 100GB | 20TB | $13.95 | [Order the 4GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 8GB | 4 vCPU / 8GB | 165GB | 20TB | $24.95 | [Order the 8GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 12GB | 6 vCPU / 12GB | 200GB | 20TB | $39.00 | [Order the 12GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |
| 16GB | 8 vCPU / 16GB | 330GB | 20TB | $45.00 | [Order the 16GB plan](https://cloud.colocrossing.com/aff.php?aff=2350) |

The ladder is close to linear on RAM, so there's no single sweet spot where the value suddenly improves. The 8GB plan at $24.95 is the first one with enough room for a small production site plus a database, and at $3.12 per GB of RAM it's also cheaper per gigabyte than the 1GB plan. Two plans showed **0 available** on the store page (12GB and 16GB), so treat those as wait-list options rather than something you can buy today.

Prices are displayed as "starting from" and the store advertises both Linux and Windows templates, so the final figure depends on what you configure inside the plan.

## Colocation: $59 for one server, $2,499 for a cage

All four colocation tiers include 100 Mbps of transfer, a 1Gbps uplink that can be upgraded to 100Gbps, and a /29 IPv4 block (5 usable addresses).

| Plan | Rack space and power | Network | Price/mo | Order |
| --- | --- | --- | --- | --- |
| Single Server | 1U, 1A/120V | 100 Mbps, 1Gbps port | $59 | [Ask about single-server colocation](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Half Cabinet | 20U, 1.92 kW (20A/120V) | 100 Mbps, 1Gbps port | $699 | [Ask about half-cabinet colocation](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Full Cabinet | 42U, 3.84 kW (40A/120V) | 100 Mbps, 1Gbps port | $1,399 | [Ask about full-cabinet colocation](https://cloud.colocrossing.com/aff.php?aff=2350) |
| Cage Space | 2 × 42U, 7.68 kW (80A/120V) | 100 Mbps, 1Gbps port | $2,499 | [Ask about cage space](https://cloud.colocrossing.com/aff.php?aff=2350) |

Run the per-unit maths and the tiers stop looking interchangeable. A single server costs $59 per U. The half cabinet works out to roughly $35 per U, the full cabinet to $33, and the cage to about $30. Power tells the same story: $364 per kW at half and full cabinet, $325 per kW in the cage, $492 per kW for a single 1U slot.

The cage is the only tier with a genuine volume discount. Two full cabinets would cost $2,798 and deliver the same 84U and 7.68 kW; the cage is $2,499.

One spec doesn't scale with the plan: transfer stays at 100 Mbps whether you spend $59 or $2,499. Before signing anything, ask sales what that means in monthly terabytes and what overage costs, because it's the number most likely to surprise you later.

Colocation isn't a self-checkout product. Every button on the pricing page says "GET MORE INFO" and leads to a contact form, so pricing is confirmed by a quote. High-density colocation for HPC and machine learning hardware is a separate page and also goes through sales.

## Dedicated servers: what $199.95 actually buys

The portal order page lists one configuration in full detail: **dual Intel Xeon Gold 6152**, 256GB DDR4, two 2TB NVMe drives, a 10Gbps port, 40TB of transfer, a /30 IPv4 block (1 usable address), and free OS installation either through IPMI or from a template list covering AlmaLinux, CentOS, Ubuntu 20.x through 24.x, Debian, CloudLinux, VMware ESXi, XenServer and FreeBSD. Windows Server 2016 to 2025 is **+$40** unless you supply your own licence.

Storage and port speed are generous at the base price. IP addresses are not. That's where the upsell sits.

| Upgrade | Added per month |
| --- | --- |
| RAM: 512GB DDR4 / 1TB DDR4 | +$50 / +$150 |
| Second 10Gbps port | +$25 |
| Transfer: 50TB / 100TB / 1,000TB / unmetered | +$10 / +$25 / +$500 / +$2,500 |
| IPs: /29 (5 usable) / /28 (13) / /27 (29) | +$8 / +$16 / +$32 |
| ColoSafe backup, 1TB through 10TB | +$25 to +$250 ($25 per TB) |
| Windows Server 2016–2025 Standard, licensed | +$40 |
| cPanel Solo Metal / cPanel WHM Premier 100–500 | +$21 / +$55 to +$165 |
| Uptime monitoring | +$10 |
| DDoS 2Gbps protection | Free, Buffalo NY only |

👉 [Configure the $199.95 dedicated server and see the live total](https://cloud.colocrossing.com/aff.php?aff=2350)

## What the order form asks for

Ten fields, three optional ones, and two agreements. The required account details are first name, last name, organization, phone number, address, city, U.S. state or Canadian province, zip code, password and password confirmation. Below that sit Referred By, Referred By Comment and a Preferred Payment Method dropdown whose options aren't listed until you're in the form. You then tick a box confirming you've read the Privacy Policy and the Master Products and Services Agreement.

Two details in that form matter more than they look.

The page states that **any taxes will be added to the invoice once the order has been submitted**. The subtotal you watch while ticking options is not the amount you'll pay.

There's also an "Additional Requests" box for things like hard drive partitioning or software configuration, and the page warns that additional charges may apply. Use it for requests you've already had quoted, not as a place to brainstorm. The order page has a promo code field, but nothing on it advertises a current code, so don't build your budget around one.

Ordering doesn't provision anything. The final button generates an invoice, and the build follows payment.

## What shows up after the invoice clears

The colocation side of the business carries a **100% network uptime SLA**, backed by redundant architecture and diverse power routes, multiple Tier 1 transit providers, a 24/7/365 operations centre, certified on-site technicians for installs and troubleshooting, and spare parts stocked at every site. Ten data centers are listed: Buffalo, New York City, Chicago, Dallas, Los Angeles, Atlanta, Seattle, San Jose, Toronto and Dublin.

The client portal is where day-to-day control lives: power and network port management, bandwidth graphs, rDNS configuration, Remote Hands ticket submission and real-time device monitoring. For a single racked server, the bandwidth graph and rDNS access are the two features you'll actually open.

## The fine print that decides whether it's worth signing up

Most of what changes the real cost isn't on the pricing page.

**No refunds on Cloud VPS.** The provider's knowledge base states plainly that Cloud VPS services are not refunded, monthly or annual, including partial months and unused time. Pay monthly until a server has proven itself.

**A card surcharge may apply.** Section 4.5 of the Master Products and Services Agreement imposes a 3.5% service charge on invoices paid by card or PayPal, and the document accepts card, PayPal, ACH, wire or check. On a $1,399 cabinet that's about $49 a month. Whether the surcharge reaches cloud store orders isn't stated, so confirm before you hand over card details.

**The uptime SLA pays out in credits, capped.** The agreement's remedy works out to one day of prorated fees per hour of downtime in a month, capped at 50% of that month's fees, with scheduled maintenance of up to 20 minutes a month excluded. A 100% SLA and an uncapped 100% refund are not the same promise.

**Support can be billable.** The older terms of service put support at $125 per hour in 15-minute increments and don't specify which tickets are exempt. For an unmanaged box, ask what's included before opening a ticket.

**Cancellation has a deadline.** Requests arriving later than six days before the invoice due date take effect from the following billing cycle, and that invoice still gets paid. Services renew automatically.

👉 [Check the current ColoCrossing plans and start your order](https://cloud.colocrossing.com/aff.php?aff=2350)

## Resellers get their own track

There's a reseller programme behind an application rather than a checkout page. Approved resellers get exclusive pricing, can manage allocated ColoCrossing hardware through their own WHMCS install, issue client control panels, control power and network ports, manage rDNS and apply or remove null routes. If you're planning to resell, apply before you buy at retail.

## Which sign-up fits your situation

A single site, a staging environment or a VPN endpoint: the $3.95 Cloud VPS, moving to the 8GB plan at $24.95 only when memory pressure shows up.

One or two physical servers you already own: the $59 1U slot. Expect to negotiate on transfer, and get the monthly terabyte figure in writing.

A rack's worth of gear: skip the half cabinet unless you're stopping at 20U. The full cabinet at $1,399 and the cage at $2,499 are the two that make sense once you're past a dozen machines, and the cage is cheaper than two full cabinets.

A machine you'd rather not build: the $199.95 dedicated config, with a /29 IP block for $8 if you're hosting more than one site.

Three things to settle before you submit the form: the tax-inclusive total, whether a card payment adds 3.5%, and whether the free DDoS protection matters to you, since the complimentary 2Gbps tier is Buffalo only.

👉 [Create your ColoCrossing account and generate the invoice](https://cloud.colocrossing.com/aff.php?aff=2350)
