# Bare Metal Server Pricing Explained: Real Monthly Costs, Hidden Fees, and How to Compare Providers Before You Buy

If you just want a working number before you commit, here it is: bare metal server pricing in today’s market runs from about **$28–€28 a month** for entry-level reused hardware to **$190–$380 a month** for mainstream modern Ryzen and EPYC configurations, and **$1,500 to $3,600+ a month** for dual-socket, high-memory, or heavy-storage machines. Specialist servers with GPUs, unmetered 10 Gbps ports, or massive drive arrays go higher still.

Cherry Servers, the provider this guide focuses on, lists its dedicated servers from **$0.090 per hour**, with roughly **$60 a month** cited as the typical entry point on its bare metal overview page. That makes it neither the absolute cheapest provider on the board nor an overpriced outlier once you account for traffic allowances, hourly flexibility, and support terms.

*Disclosure: I earn a commission if you order Cherry Servers through the links in this article, at no extra cost to you. That only works out for me if you pick a server that fits and stick with it, so I have included the billing traps, refund limits, and scenarios where a competitor is the better buy.*

If you already know you want hourly or fixed-term bare metal with root access and a generous traffic allowance, you can [👉 check Cherry Servers’ current bare metal configurations and live pricing](https://www.cherryservers.com/?affiliate=0CQVNCGA) right now and verify the exact build in the configurator before paying.

## Cherry Servers plans and pricing: what is currently offered

Cherry Servers does not sell a tiny fixed menu of three or four locked bundles. Its model is a catalog of preconfigured bare metal servers plus custom builds, all billed hourly, on a fixed term, or (on selected plans) at spot rates. The official pricing page advertises a starting rate of **$0.090/hour** and an average deployment time of **12 minutes** for preconfigured machines.

Because Cherry Servers adjusts promotional pricing and stock across locations, treat any specific dollar figure below other than the official starting rate as a reference point to confirm in the live order panel. Independent plan-page snapshots have documented the following lines:

| Server line | CPU / positioning | Price & billing cycle | Traffic, port & key differences | Where to buy |
| --- | --- | --- | --- | --- |
| Entry dedicated (E3-1240 v3 class) | Intel Xeon E3-1240 v3; legacy budget hardware | Official site-wide entry starts around **$0.090/hr (~$60/mo)**. A third-party plan snapshot listed this model at **$57.33/mo** fixed term or **$0.098/hr** hourly | 1 Gbps port; **30 TB** free monthly egress (ingress unmetered). Cheapest tier, older CPU platform | [ View entry dedicated plans](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| Ryzen 7900 line | Modern high-clock AMD Ryzen, general production workloads | Hourly or fixed-term; quote shown in live configurator by region and term | **3 Gbps** port and **100 TB** free monthly egress on documented plan pages | [ Check Ryzen bare metal pricing](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| Ryzen 9950X line | High-core-count, high-clock Ryzen for heavier compute, gaming, and streaming | Hourly or fixed-term; exact rate depends on term and location | Plan page lists a **10 Gbps uplink** and **100 TB** free monthly egress | [ Compare Ryzen 9950X builds](https://www.cherryservers.com/?affiliate=0CQVNCGA) |
| Custom / EPYC builds | AMD EPYC up to 128 cores (up to 64 cores in APAC locations per official location pages), custom RAM and storage | Fixed-term or hourly depending on configuration; custom builds can take longer to deploy | Component choice drives price; review data cites an EPYC 7313P example around **$158.13/mo on an annual plan**, so confirm the current term discount yourself | [ Request or build a custom server](https://www.cherryservers.com/?affiliate=0CQVNCGA) |

On RAM, storage, and exact CPU model availability, the live configurator is the authority. Specific drives and memory capacities vary by build, and custom components can have stock limits.

### The hourly-versus-monthly math most buyers miss

The biggest trap in bare metal pricing is assuming the hourly rate is simply the monthly price divided by 720 or 730 hours.

With Cherry Servers’ documented E3-1240 v3 example, **$0.098/hour multiplied by 730 hours is $71.54**, while the monthly rate on that same snapshot was **$57.33**. Running a machine on hourly billing for a full month therefore costs roughly **25% more** than committing to the monthly term. The same pattern shows up across the industry: Scaleway’s entry Elastic Metal server EM-A116X-SSD is listed at **€27.99/month** or **€0.077/hour**, which works out to about **€56.21** if left running for 730 hours.

Use hourly billing for what it is good at: tests, short rendering or migration jobs, load testing, and workloads you tear down after a few days. Once a server becomes permanent infrastructure, switch to a fixed monthly term.

## How bare metal prices compare across major providers

To know whether Cherry Servers’ quote is fair for your workload, it helps to see what the rest of the market actually charges on official pricing pages. All figures below are before tax unless stated otherwise, and competitor names are provided for information only.

| Provider and example | Hardware summary | Published price | Billing terms, fees & bandwidth notes |
| --- | --- | --- | --- |
| Scaleway Elastic Metal EM-A116X-SSD | Xeon E3 1220 or equiv., 4C/4T, 32 GB DDR3, 2×1.02 TB SSD | **€27.99/mo** or €0.077/hr | Monthly billing adds a one-month commitment fee; no fee on hourly. 500 Mbps public (up to 1 Gbps). Cheapest entry point here, on older DDR3 hardware |
| Scaleway Lithium storage (EM-L101X-SATA / L110X) | 96 GB RAM with 2×6 TB HDD up to 4×12 TB HDD | **€43.99 to €131.99/mo** | 1 Gbps port, strong local HDD capacity per dollar |
| Cherry Servers Dedicated | Modern Ryzen and EPYC options plus entry Xeon, custom builds available | **From $0.090/hr (~$60/mo official typical entry)** | Hourly, fixed-term, and spot options; 30 TB to 100 TB egress depending on plan |
| OVHcloud Advance-12026 / Game-1 / Game-2 | EPYC 4245P 32 GB RAM from $189; Ryzen 7 9800X3D 64 GB from $331; Ryzen 9 9950X3D from $371 | **$189 to $371/mo** (entry Game/Advance) | Setup fee equal to one month’s rent ($189 setup on the $189 Advance). Game servers include 1 Gbps public bandwidth with **no private bandwidth** |
| Hostman Bare Metal | EPYC 4344P 8c/64 GB $190; EPYC 4245P 6c/32 GB $200; Ryzen 7 9800X3D 64 GB $340; Ryzen 9 9950X3D $380 | **$190 to $380/mo** (also $0.25956–$0.51913/hr) | Billed by the hour with no minimum term, and the hourly rate converts cleanly to the monthly figure. Note that the 6-core 4245P costs more than the 8-core 4344P, so compare full specs rather than core count |
| Radon bare metal (Frankfurt) | From Xeon E-2286G 6c/32 GB ($253) and Ryzen 9 9950X 16c/192 GB ($647) to 64-core EPYC ($926–$1,902) and an H200 GPU server ($12,758) | **$253 to $12,758/mo** | Every size includes a **10 Gbps unshared, unmetered** port, IPMI, and ECC memory. Built for blockchain validators and heavy network workloads; around 24 hours to ready |
| OVHcloud Scale / High Grade | Dual Xeon or dual EPYC machines, large NVMe/HDD arrays, 50 Gbps private bandwidth | **$638–$708/mo** (Scale examples); **$1,481–$3,615/mo** (High Grade) | Installation fee again equals one month’s rent on listed models; built for clustered, high-resilience infrastructure |
| Bare-Metal.io | Silver: 48 cores, 512 GB RAM, 19.5 TB RAID 6 SSD. Gold: 80 cores, 1 TB RAM. Platinum: 80 cores, 3 TB RAM, 150 TB SSD | **$1,000 / $2,800 / $4,000 per month** starting | Enterprise bundles with 1 Gbps unlimited internet, managed firewall, and KVM over IP. Overkill if you only need a single 16-core box |

A few practical conclusions fall out of that table. Scaleway is hard to beat on pure entry price if you can live with an older Xeon and do not mind the monthly commitment fee. Hostman is refreshingly straightforward about hourly-to-monthly conversion and competes directly with Cherry Servers on Ryzen 9800X3D and 9950X3D boxes. OVHcloud’s Advance and Game ranges are aggressive on monthly list price, though you must budget for that upfront installation fee and the lack of private networking on Game servers. Radon charges more per machine, but a dedicated, unmetered 10 Gbps port with IPMI on every tier is a genuinely different product from a shared uplink.

## The real cost drivers behind a bare metal quote

Official pricing pages like OVHcloud’s point out the obvious variables—CPU, RAM, storage, and network—but the way those variables interact is where budgets go wrong.

### 1. CPU generation matters more than core count

An older Xeon E3 or first-generation EPYC server with 16 cores can lose badly to a 16-core Ryzen 9 9950X on single-threaded work, while costing nearly the same once the provider clears inventory. Game servers, trading bots, and high-frequency RPC workloads care about clock speed and cache; databases, virtualization hosts, and CI runners care about memory bandwidth and total cores. Hostman’s $200 price on a 6-core EPYC 4245P versus $190 on an 8-core EPYC 4344P is a clean reminder that newer platform generation and I/O can carry a price premium over raw core count.

### 2. RAM and storage upgrades push you into another server tier

Bare metal upgrades are not elastic cloud sliders. Jumping from 64 GB to 256 GB RAM or from two 960 GB drives to enterprise NVMe arrays can move you from an Advance-class machine to a Scale-class machine, doubling the monthly bill. Plan for peak memory rather than average usage, and leave headroom for filesystem cache if you run databases.

### 3. Operating system and software licenses

Linux distributions such as Ubuntu, Debian, CentOS-compatible options, Fedora, and Rocky or Alma are generally free on bare metal. Windows Server is not. To show how license costs scale, Scaleway publishes per-core rates of **€3.15/month per core for Windows Server Standard** and **€21.00/month per core for Datacenter**, with a minimum of **8 cores per processor** and every core on the server required to be covered. On a 32-core dual-processor box, that is a substantial recurring line item. Cherry Servers lists Windows Server 2019 and 2022 on selected configurations, so confirm the license fee in the order summary before checkout.

### 4. IP addresses, private networking, and extras

Extras look small individually and add up on a multi-server deployment. As reference points from published price sheets:

- Cherry Servers lists **floating IPs from $2.14/month**, **public IP subnets from $17.12/month for 5 IPs** (up to 61 usable IPs available), and **load balancers from $10.85/month**. It also lists elastic block storage from **$0.071/GB/month** (up to 5 TB per volume) and states backup storage is free for dedicated servers.
- Scaleway charges **€0.005/hour for a flexible IPv4 address** (IPv6 is free), **€9.99 to €749.99/month for private network bandwidth tiers** on Elastic Metal, and **€9.99/month extra** just to lift public bandwidth to an unmetered 1 Gbps on certain configurations.

## Bandwidth and egress: where bare metal beats hyperscalers

If your workload pushes serious outbound traffic, bandwidth policy can outweigh the server’s base price.

Cherry Servers states that ingress is unmetered and that free monthly egress is **30 TB on the entry E3 plan** and **100 TB on the Ryzen plans**, with its marketing highlighting 100 TB of free monthly egress per server for bandwidth-heavy deployments such as game servers. It cites hyperscaler egress rates of roughly **$0.08–$0.12 per GB**. Even at the bottom of that range, 100 TB (100,000 GB) of outbound transfer priced by the gigabyte would be $8,000 on a metered cloud bill. Bare-Metal.io uses a $0.05/GB AWS egress example in its own marketing to argue that egress alone can exceed $16,000 a month on large transfer volumes—that is a vendor’s illustration rather than a universal bill, since reserved bandwidth, CDN caching, and committed-use discounts change real cloud pricing, but the direction of the math is sound.

What you should check on any bare metal quote is the **uplink port speed** versus the **transfer cap**. A server advertising a 10 Gbps uplink with 100 TB of included traffic cannot run at 10 Gbps continuously; 10 Gbps flat-out moves roughly 3.2 PB in a 30-day month. Cherry Servers’ Ryzen 7900 tier at 3 Gbps and Ryzen 9950X tier at 10 Gbps are generous uplinks for burst-heavy workloads, whereas Radon’s 10 Gbps unshared, unmetered port targets sustained high-throughput jobs and charges accordingly.

One caveat you will not find on a pricing page deserves attention. Reviews of Cherry Servers, including Cybernews’s 2026 testing, note that its default DDoS protection uses **null routing**—blocking traffic to an IP entirely when an attack is detected rather than only scrubbing malicious packets. Cybernews also praised its free default DDoS protection and 24/7 network monitoring, and recorded 100% uptime and zero failures in its VPS stress test, but null routing can cause total unavailability for an attacked IP during mitigation. If you run a public game server, trading endpoint, or revenue-critical API, ask support exactly how null routing thresholds work and whether custom filtering is available.

## Refunds, SLAs, deployment times, and other contract fine print

A low monthly rate matters much less if you are locked into a year of prepaid service on a machine that does not fit.

- **Refund window:** Cherry Servers’ terms allow a refund request within the **first 15 days** of an order, provided you have not breached the agreement. Refunds are paid within **7 days**, minus **setup fees, non-standard servers or components ordered on request, and third-party licenses**. After that window, there is no refund for the unused portion of a prepaid fixed term. Paying annually for a discount is a real commitment—only do it after testing on hourly or monthly billing first.
- **Crypto payments and refunds:** Cherry Servers supports more than 20 payment methods including cryptocurrency, but refunds are issued in the fiat currency used and, for crypto payments, calculated from the euro value. Do not treat crypto checkout as a risk-free reversible payment.
- **Uptime SLA:** Cherry Servers’ SLA promises **99.97% uptime for network and power**, with compensation paid in **service credits as days added to your term**, not cash refunds. That is standard industry practice, and it protects your uptime budget better than your wallet.
- **Deployment times:** Different official pages give different numbers. The dedicated pricing page states an average of **12 minutes** for preconfigured servers, individual plan pages and FAQs cite **15 to 30 minutes for Linux**, and the SLA allows **1 to 3 hours after payment**. Expect minutes for stock configurations, and do not schedule a hard launch cutoff around the 12-minute marketing average. Custom builds and specific locations take longer.
- **Support terms:** Support is advertised as free 24/7 by live chat and email, with US, UK, and Lithuanian phone lines. The SLA specifies a first ticket response within 15 minutes, updates at least every hour while work is ongoing, and a live chat reply within 1 minute. Account actions like restarts, terminations, downgrades, and IP changes go through email rather than live chat.

## Where Cherry Servers has data centers—and why that changes the price

Cherry Servers operates in Šiauliai (Lithuania), Amsterdam (Equinix AM4), Frankfurt (Equinix FR13), Stockholm (Equinix SK3), Chicago (CoreSite CH2), Singapore (Equinix), and Tokyo (Equinix TY15). Hardware availability and pricing can vary by location; Scaleway’s pricing pages make this phenomenon very visible, showing several newer Elastic Metal storage and GPU models unavailable in Amsterdam (PAR-1 zone listed on page, actually NL-AMS-1) and only orderable in Paris.

Its strongest arguments are geographic and practical: European coverage with low latency across Western and Northern Europe, US Midwest/East Coast reach from Chicago (advertised sub-20 ms to major Midwest and East Coast cities), and an Asia-Pacific footprint in Singapore and Tokyo that is convenient for crypto validators and fintech workloads. Locations carry compliance credentials such as SOC 2 Type II, ISO 27001/22301/9001, and PCI DSS depending on the facility.

## Which provider should you actually choose?

Buying on price alone usually backfires in one of two ways: either you rent a cheap legacy box and hit its limits in three months, or you pay for enterprise hardware your workload never touches.

Choose **Scaleway Elastic Metal** (or a budget equivalent) if your top priority is the lowest possible monthly entry price, your workload fits on 16–32 GB RAM and modest CPU power, and you are comfortable with a one-month commitment fee on monthly billing. Keep in mind Scaleway has announced price updates taking effect **January 1, 2027**, so verify rates again if you order after that date.

Choose **OVHcloud Advance or Game** if you want a predictable monthly machine from $189 (Advance) or $331–$371 (Game with Ryzen X3D chips), plan to keep it long term, and do not mind paying a one-month setup fee upfront or lacking private bandwidth on Game plans.

Choose **Hostman** if you want strictly no-minimum-term hourly billing where the hourly rate matches the monthly cost without a full-month markup, paired with modern NVMe configurations around $190–$380/month.

Choose **Radon** if you are running a Solana validator or similar workload where a 10 Gbps unshared, unmetered port, IPMI out-of-band access, and meeting specific validator hardware minimums are non-negotiable. Its $1,902/month metal.max (EPYC 9575F 64-core, 256 GB ECC, 2×3.84 TB NVMe) is explicitly built around Agave and Firedancer requirements.

Choose **Cherry Servers** if you want modern Ryzen 7900/9950X or EPYC hardware with **30–100 TB of included monthly egress**, the option to start on **hourly or spot billing** before locking into a fixed term, a European/Asian/American footprint, and 24/7 support backed by a written response-time SLA. Just start with hourly or monthly billing rather than prepaying a year, verify your OS license cost, and make sure null-routing DDoS handling is acceptable for your application.

## A five-minute checklist before you click order

1. Confirm whether the price shown is **hourly or fixed-term monthly**, and multiply the hourly rate by 730 to see your true full-month exposure.
2. Check **egress allowance and port speed** separately—100 TB at 3 Gbps behaves very differently from 30 TB at 1 Gbps.
3. Add setup fees, Windows or control-panel licenses, extra IPv4 addresses, and private networking to get your **real first-month invoice**.
4. Test on hourly or monthly billing for at least a couple of weeks, well inside the 15-day refund window if you plan to prepay, keeping in mind setup fees and licenses are excluded from refunds.
5. Match CPU architecture to your bottleneck: X3D Ryzen for cache-sensitive game servers, high-clock single-socket EPYC/Ryzen for low-latency threads, and higher RAM capacity before extra cores for databases.

If that profile sounds like your workload, you can [👉 view Cherry Servers’ live bare metal server pricing and deploy a test server](https://www.cherryservers.com/?affiliate=0CQVNCGA) and check the exact configuration, term discount, and bandwidth terms in the order panel before committing.
