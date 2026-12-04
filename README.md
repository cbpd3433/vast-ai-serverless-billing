# Vast.ai Serverless Pricing: What Per-Second Billing Really Costs, Why Idle Workers Still Charge for Storage, and Which Rental Mode Fits Bursty Inference (Full Billing Tables)

Vast.ai Serverless has no pricing tiers. Workloads bill per second at the same rate as the underlying Vast.ai GPU instance, with no surcharge added for the serverless layer, and the account minimum is $5. What decides your monthly invoice is what keeps billing when nothing is running: GPU compute stops, storage and bandwidth do not.

Below are the billing rules pulled from Vast's pricing documentation into one place, every way to rent a GPU on the platform, the launch-time per-GPU rates with the caveat they deserve, and three billing details that rarely make it into comparison posts.

## Quick pick: match the rental mode to your traffic

- **Requests arrive in bursts with gaps in between** → Serverless with `cold_workers: 0`, so the autoscaler only recruits capacity when traffic shows up.
- **One deployment that runs for weeks** → Reserved, up to 50% off by pre-paying.
- **Batch work you can checkpoint** → Interruptible, often 50%+ cheaper than on-demand, may be paused when outbid.
- **Something that must stay online** → On-demand, high priority.

👉 [See live GPU offers and current per-hour rates on Vast.ai](https://cloud.vast.ai/create/?ref_id=893641)

## The whole lineup: four rental modes on one marketplace

Vast.ai doesn't sell Starter, Pro or Enterprise SKUs, so there is no plan ladder to climb. All four rental modes rent the same underlying marketplace capacity from independent hosts. What changes is how you pay for it and what guarantees come attached.

| Rental mode | Priority and guarantee | Best for | How you save | Start here |
| --- | --- | --- | --- | --- |
| On-demand | High priority, guaranteed uptime | Production, time-sensitive jobs | Shop hosts for the best price on the GPU you need | [Rent on-demand](https://cloud.vast.ai/create/?ref_id=893641) |
| Reserved | High priority, prepaid term | Long projects with predictable usage | Up to 50% off by pre-paying | [Reserve capacity](https://cloud.vast.ai/create/?ref_id=893641) |
| Interruptible | Low priority, bid-based, can be paused when outbid | Fault-tolerant or checkpointed work | Often 50%+ cheaper than on-demand | [Bid interruptible](https://cloud.vast.ai/create/?ref_id=893641) |
| Serverless | Managed, autoscaler handles recruitment and release | Bursty inference, variable demand | Autoscaler recruits the best price-performance workers, no surcharge | [Launch a serverless endpoint](https://cloud.vast.ai/create/?ref_id=893641) |

Because hosts set their own rates, none of these has a fixed price list. The same H100 can carry different hourly rates depending on the machine, its location and its reliability record.

## Billing by worker state: the table that decides your invoice

A serverless endpoint is a collection of workers, and each worker's state determines which meters run.

| Worker state | What it means | GPU compute | Storage | Bandwidth |
| --- | --- | --- | --- | --- |
| Ready | Active and serving traffic | Billed | Billed | Billed |
| Loading | Model is loading onto the GPU | Billed | Billed | Billed |
| Creating | Worker is being recruited | Not billed | Billed | Billed |
| Inactive | Cold worker, sitting idle | Not billed | Billed | Billed |

Two rows carry most of the weight. **Creating** and **Inactive** are the only states where compute is free, which is why a scale-to-zero endpoint can sit quiet without burning GPU hours. Storage and bandwidth keep running in every state, including the two that cost you nothing in compute.

## The four lines that show up on your bill

Every rental on Vast, serverless included, bills three components, and the endpoint state decides whether they run at all.

**GPU compute**, charged per second while a worker is in a billable state. It varies by GPU model, count, reliability and region.

**Storage**, charged continuously while the instance exists, *including while it is stopped*. The documented way to end storage billing is to delete the instance, not stop it.

**Bandwidth**, charged per byte in both directions, ingress and egress. Hosts set these rates themselves, so a data-heavy workload can cost noticeably more than the headline hourly rate suggests. Check the transfer rate on an offer before committing to it.

**Endpoint state** sits above all three. Active endpoints bill every worker at its own state. Suspended endpoints stop recruiting and releasing, and any worker mid-creation or mid-load finishes to Ready and bills as Ready. Stopped endpoints convert every worker to Inactive, which kills compute charges but keeps storage and bandwidth. Destroyed is the only state where all billing stops.

That last distinction matters more than it looks. Stopping an endpoint saves the expensive part of the bill and none of the cheap parts, and "cheap" adds up over weeks. Vast's billing documentation is blunt about the consequence: stopped instances keep accruing storage charges even when the balance goes negative, and accounts without a saved card have their instances and data destroyed to stop unpaid usage. The Charges tab itemizes GPU usage, reserved disk and upload/download separately, which is the fastest way to see which meter is actually growing.

👉 [Open the Vast.ai console to review endpoint states and itemized charges](https://cloud.vast.ai/?ref_id=893641)

## What serverless GPUs cost: launch-time reference rates

At the December 2025 launch, Vast published these hourly figures for serverless capacity:

| GPU | Vast.ai rate at launch | Vast's claim against "next best price in class" |
| --- | --- | --- |
| RTX 5090 | $0.37/hr | 4X cheaper |
| RTX 4090 | $0.29/hr | 4X cheaper |
| RTX 3090 | $0.13/hr | 5X cheaper |
| H100 | $1.56/hr | 2X cheaper |
| H200 | $2.11/hr | 2X cheaper |

Treat those as reference points from the launch announcement, not quotes. Hosts reset prices continuously as supply, demand and hardware availability shift, and Vast's own documentation tells users to query current rates rather than rely on any published figure. The gap between the cheapest listing and a typical one is real: an independent tracker that samples marketplace listings hourly put the cheapest H100 SXM on-demand offer at $1.73/hr against a median of $3.03/hr in early December 2026.

👉 [Check today's rate for the exact GPU your model needs](https://cloud.vast.ai/create/?ref_id=893641)

For budget planning, the honest method is to price your target GPU at the median listing rather than the cheapest one, then add storage and expected transfer volume.

## Three billing rules that change the invoice

**Loading time is billed even if the worker never serves a request.** A worker removed before reaching Ready still costs its full model load in GPU time. Large models with slow cold starts pay this on every scale-up that gets cancelled.

**Contract-end replacements overlap for up to an hour.** When a host's rental contract nears its end, the engine starts a replacement worker up to one hour before the end date. Both workers bill until the old one is removed, so plan for occasional double billing on long-running endpoints.

**Scale-down kills the wrong workers first.** When demand drops, the engine removes workers in this order: workers that need an update, workers still loading for the first time, Unavailable or Offline workers, then the worst price-performance workers. The cheapest, most reliable worker is the last to go, which is good for your latency and means the average cost per request drifts up slightly as traffic falls.

## How Vast.ai Serverless compares to Modal and RunPod

Vast's own marketing is aggressive here. Its launch post claimed teams using Modal or RunPod were "overpaying by 2-5X" and put savings at roughly 50% lower inference cost for many production setups. An April 2026 company article went further, claiming savings "of up to 75% or more compared to traditional providers with centralized infrastructure" and calling itself the lowest-cost autoscaling GPU cloud.

All of those numbers come from Vast, and none has independent verification behind it. They compare list prices, and list prices are not the whole product: managed platforms bundle queueing, observability, support commitments and compliance paperwork that a marketplace of independent hosts handles differently.

Where the marketplace model does win clearly is on raw GPU-hour cost for bursty inference, especially on consumer-class cards. Where it loses is everywhere a procurement team asks for a signed SLA and a named account manager.

## When Vast.ai Serverless is the wrong choice

**You run a handful of short jobs a week.** Starting an on-demand instance and deleting it when finished is less setup than defining an endpoint, workergroups and scaling rules. Serverless earns its keep when requests arrive unpredictably, not when you know exactly what you're running and when.

**Your budget needs a fixed unit price.** Host-set pricing moves with supply and demand. If finance wants a single number per GPU-hour locked for the year, a marketplace is structurally the wrong instrument, and Reserved capacity only discounts the rate rather than fixing it.

**You need strict isolation on every workload.** Vast runs SOC 2 Type II with audits every 12 months, and its Secure Cloud tier runs on datacenter partners holding at least ISO 27001, with isolated instances, direct SSH/CLI/API access, optional private VPN and audit logs. Compliance-sensitive workloads belong there rather than on the open marketplace.

## What you get for the price

The fleet behind a serverless endpoint spans RTX-class consumer cards through A100s, H100s and B200s, drawn from more than 17,000 GPUs hosted by 1,400+ providers across 500+ locations. Each endpoint can hold multiple workergroups with different GPU types, so a single API can route light requests to consumer cards and heavy inference to H100s without manual intervention. Predictive optimization pre-provisions reserve workers from historical usage patterns and live market benchmarks to cut cold starts, and prebuilt images cover vLLM, TGI and Oobabooga for Llama 3, DeepSeek or your own fine-tune.

## Before you order

Pick by workload, not by the biggest number on a spec sheet:

- Predictable long-running inference → Reserved, prepaid, up to 50% off.
- Bursty traffic with idle gaps → Serverless with `cold_workers: 0`.
- Tolerant of restarts → Interruptible, checkpoint everything.
- Must never drop a request → On-demand.

Then confirm two things. First, the live rate for the specific GPU and location you want, because no published figure survives contact with a marketplace for long. Second, whether the instance behind your endpoint still exists, since deleting it is the only action that ends storage billing.

👉 [Start with $5 and price your workload against live marketplace rates](https://cloud.vast.ai/create/?ref_id=893641)
