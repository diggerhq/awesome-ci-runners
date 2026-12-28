# Awesome CI Runners [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> 100+ places to run your CI jobs instead of GitHub-hosted runners, with honest tradeoffs. Most are a one-line change to `runs-on:`.

**Made by [OpenComputer](https://opencomputer.dev), for OpenComputer.** An OpenComputer agent researched, scored and wrote this whole list from a Slack thread, logos and charts included. OpenComputer is the open-source Devin alternative: a coding agent your team works with in Slack, on its own computers, in your cloud or ours. [Try it in Slack](https://app.opencomputer.dev) · [Star it on GitHub](https://github.com/diggerhq/opencomputer)

![GitHub Actions runner tier list](assets/tier-list.png)

Prices are list prices for a **2 vCPU Linux x64** runner unless noted, checked November 2026. They change often, and many comparison sites are run by the vendors themselves, so check the provider's own pricing page before you commit. Spotted something stale? Open a PR.

## Contents

- [Tier list](#tier-list)
- [Top 10 by criterion](#top-10-by-criterion)
- [Price table](#price-table)
- [Managed runners for GitHub Actions](#managed-runners-for-github-actions)
- [Agent sandboxes that also run CI](#agent-sandboxes-that-also-run-ci)
- [macOS runners](#macos-runners)
- [GPU runners](#gpu-runners)
- [Runners in your own cloud](#runners-in-your-own-cloud)
- [Self-hosted, open source](#self-hosted-open-source)
- [Remote build caches and execution](#remote-build-caches-and-execution)
- [Hosted runners on other CI platforms](#hosted-runners-on-other-ci-platforms)
- [Shut down or winding down](#shut-down-or-winding-down)
- [How to choose](#how-to-choose)
- [Benchmarks and price trackers](#benchmarks-and-price-trackers)
- [Beyond CI: computers for coding agents](#beyond-ci-computers-for-coding-agents)

## Tier list

A composite score out of 100, from our 0–10 ratings on seven criteria: price 20%, speed 20%, OS/arch/GPU coverage 15%, caching and developer experience 15%, trust and maturity (track record, SOC2, not in beta) 10%, free tier 10%, and bring your own cloud (runs in your AWS, GCP or Azure account, or on your own hardware) 10%. The ratings are our judgment from list prices, public benchmarks and docs, November 2026. It covers 60 providers: hosted runners, runners in your own cloud, the main self-hosted tools and macOS hosts. macOS- and GPU-only specialists lose points on coverage, so check the [top 10s](#top-10-by-criterion) for those. Disagree with a score? Open a PR with a source.

| Tier | Provider (score) |
|---|---|
| **S** | RunsOn (80), WarpBuild (76), ARC (74) |
| **A** | Depot (73), Namespace (72), Blacksmith (72), Philips runners (71), Avrea (70), Cirun (69) |
| **B** | HyperEnv (67), Aspect Workflows (66), SuperCI (65), Ubicloud (64), Manage Runners (62) |
| **C** | GitHub-hosted (59), Actuated (59), gcrunner (58), enomem (58), Sengi (58), Codemagic (58), Azure ACA jobs (58), DiscountRunners (57), AWS CodeBuild (57), Xcode Cloud (56), Luxor (56), Lizard (56), Jog (56), BuildPulse (56), Appcircle (56), Celesto (55), Buildkite hosted (55) |
| **D** | runners.io (54), StarSling (54), Machine.dev (54), Skipbox (52), Preloop (52), Anka (52), exe.dev (51), Vitko (51), GetMac (50), Bitrise (50), Revyl (49), NoMac (49), MacStadium Orka (49), FlameWill (49), RunJob (48), InstaBox (47) |
| **E** | compiler.dev (46), AWS EC2 Mac (46), tempus.build (45), Latchkey (45), boat (44), Scaleway Mac (44), My Remote Mac (42), OakHost (41), RentaMac (40), Flow Swiss (40), MacRun (39), CRACI (39), MacinCloud (38) |

<details><summary>All scores</summary>

| # | Provider | Score | Price | Speed | Coverage | Cache & DX | Trust | Free tier | BYOC |
|---|---|---|---|---|---|---|---|---|---|
| 1 | RunsOn | **80** | 9 | 8 | 8 | 7 | 8 | 6 | 10 |
| 2 | WarpBuild | **76** | 5.5 | 8 | 8 | 8.5 | 9 | 6 | 9 |
| 3 | ARC | **74** | 8 | 6 | 7 | 4 | 10 | 10 | 10 |
| 4 | Depot | **73** | 2.5 | 9 | 10 | 10 | 9 | 4 | 7 |
| 5 | Namespace | **72** | 5 | 10 | 8 | 9 | 9 | 6 | 2 |
| 6 | Blacksmith | **72** | 5.5 | 9 | 7 | 9.5 | 9 | 8 | 1 |
| 7 | Philips runners | **71** | 8 | 6 | 6 | 4 | 8 | 10 | 10 |
| 8 | Avrea | **70** | 5.5 | 9.5 | 8 | 8.5 | 6 | 8 | 1 |
| 9 | Cirun | **69** | 8 | 6 | 7 | 5 | 7 | 6 | 10 |
| 10 | HyperEnv | **67** | 8 | 6 | 6 | 6 | 6 | 5 | 10 |
| 11 | Aspect Workflows | **66** | 4 | 9 | 5 | 9 | 7 | 2 | 10 |
| 12 | SuperCI | **65** | 9 | 6 | 5 | 5 | 4 | 7 | 9 |
| 13 | Ubicloud | **64** | 9 | 5 | 4 | 6 | 8 | 7 | 6 |
| 14 | Manage Runners | **62** | 9 | 6 | 3 | 6 | 4 | 6 | 9 |
| 15 | GitHub-hosted | **59** | 3 | 5 | 10 | 5 | 10 | 7 | 3 |
| 16 | Actuated | **59** | 6 | 7 | 4 | 5 | 7 | 3 | 9 |
| 17 | gcrunner | **58** | 8 | 5 | 3 | 4 | 4 | 8 | 10 |
| 18 | enomem | **58** | 8 | 5 | 4 | 4 | 4 | 6 | 10 |
| 19 | Sengi | **58** | 9.5 | 7 | 2 | 5 | 5 | 8 | 1 |
| 20 | Codemagic | **58** | 5 | 7 | 6 | 6 | 7 | 7 | 2 |
| 21 | Azure ACA jobs | **58** | 8 | 4 | 2 | 3 | 8 | 8 | 10 |
| 22 | DiscountRunners | **57** | 8 | 6.5 | 6 | 8 | 3 | 3 | 1 |
| 23 | AWS CodeBuild | **57** | 4 | 4 | 7 | 5 | 9 | 5 | 9 |
| 24 | Xcode Cloud | **56** | 8 | 6 | 1 | 6 | 9 | 8 | 1 |
| 25 | Luxor | **56** | 5.5 | 6.5 | 4 | 6 | 6 | 10 | 1 |
| 26 | Lizard | **56** | 10 | 6 | 2 | 7 | 4 | 5 | 1 |
| 27 | Jog | **56** | 9 | 6 | 2 | 5 | 5 | 9 | 1 |
| 28 | BuildPulse | **56** | 5.5 | 7 | 4 | 7 | 6 | 8 | 1 |
| 29 | Appcircle | **56** | 5 | 6 | 5 | 6 | 6 | 6 | 6 |
| 30 | Celesto | **55** | 9.5 | 5 | 2 | 6 | 5 | 8 | 1 |
| 31 | Buildkite hosted | **55** | 3 | 6 | 7 | 7 | 9 | 4 | 3 |
| 32 | runners.io | **54** | 5.5 | 6 | 6 | 6 | 4 | 8 | 1 |
| 33 | StarSling | **54** | 5.5 | 8.5 | 4 | 7 | 5 | 4 | 1 |
| 34 | Machine.dev | **54** | 6 | 6 | 6 | 5 | 6 | 5 | 2 |
| 35 | Skipbox | **52** | 8 | 7 | 2 | 7 | 4 | 4 | 1 |
| 36 | Preloop | **52** | 7 | 7 | 2 | 8 | 3 | 5 | 1 |
| 37 | Anka | **52** | 4 | 7 | 2 | 5 | 7 | 3 | 9 |
| 38 | exe.dev | **51** | 7 | 7 | 2 | 6 | 5 | 5 | 1 |
| 39 | Vitko | **51** | 7.5 | 7 | 2 | 6 | 3 | 6 | 1 |
| 40 | GetMac | **50** | 7 | 7 | 2 | 5 | 6 | 4 | 1 |
| 41 | Bitrise | **50** | 3 | 6 | 4 | 7 | 8 | 5 | 2 |
| 42 | Revyl | **49** | 6 | 6 | 2 | 6 | 5 | 7 | 1 |
| 43 | NoMac | **49** | 9 | 6 | 2 | 5 | 3 | 4 | 1 |
| 44 | MacStadium Orka | **49** | 3 | 7 | 2 | 5 | 8 | 2 | 8 |
| 45 | FlameWill | **49** | 9.5 | 6 | 2 | 4 | 4 | 4 | 1 |
| 46 | RunJob | **48** | 8 | 5 | 2 | 5 | 4 | 6 | 1 |
| 47 | InstaBox | **47** | 9 | 5 | 2 | 4 | 2 | 7 | 1 |
| 48 | compiler.dev | **46** | 6.5 | 6 | 4 | 4 | 5 | 3 | 1 |
| 49 | AWS EC2 Mac | **46** | 2 | 7 | 2 | 3 | 9 | 2 | 10 |
| 50 | tempus.build | **45** | 5.5 | 6 | 2 | 6 | 5 | 4 | 1 |
| 51 | Latchkey | **45** | 7 | 5 | 2 | 6 | 4 | 4 | 1 |
| 52 | boat | **44** | 5 | 6 | 2 | 7 | 5 | 3 | 1 |
| 53 | Scaleway Mac | **44** | 6 | 6 | 2 | 2 | 7 | 2 | 5 |
| 54 | My Remote Mac | **42** | 6 | 7 | 2 | 2 | 4 | 2 | 4 |
| 55 | OakHost | **41** | 6 | 6 | 2 | 2 | 6 | 1 | 4 |
| 56 | RentaMac | **40** | 6 | 6 | 2 | 2 | 4 | 2 | 4 |
| 57 | Flow Swiss | **40** | 5 | 6 | 2 | 2 | 6 | 2 | 4 |
| 58 | MacRun | **39** | 6 | 6 | 2 | 2 | 3 | 2 | 4 |
| 59 | CRACI | **39** | 5.5 | 5 | 2 | 4 | 4 | 4 | 1 |
| 60 | MacinCloud | **38** | 5 | 5 | 2 | 3 | 6 | 2 | 3 |
</details>

## Top 10 by criterion

![Top 10 runners by criterion](assets/top-10.png)

Our picks from the list below. Price rankings use published list prices. Speed rankings lean on [RunsOn's benchmarks](https://runs-on.com/benchmarks/) and hardware specs, so treat them as a shortlist to test, not a verdict.

**Cheapest Linux x64 (2 vCPU, hosted)**
1. Lizard $0.00027
2. Celesto $0.00067
3. Sengi Basic $0.001
4. Jog $0.0012
5. Ubicloud $0.00125
6. DiscountRunners $0.00175 (waitlist)
7. Vitko $0.002 (private beta)
8. Latchkey $0.0025 + plan
9. Preloop ~$0.0026 (by request)
10. compiler.dev, Sengi Premium $0.003

**Fastest builds**
1. Namespace - fastest x64 single-thread in RunsOn's benchmark
2. Avrea - tops the ARM benchmark
3. Blacksmith - gaming-class CPUs, colocated cache
4. Depot - NVMe build cache, Graviton4
5. WarpBuild - snapshots for warm starts
6. StarSling - 5th-gen EPYC, persistent disks
7. Sengi Premium
8. RunsOn - pick any EC2 instance, including the newest
9. Vitko - warm starts and test splitting
10. Jog Max

**ARM (arm64 Linux)**
1. FlameWill $0.0009
2. Ubicloud $0.00125
3. DiscountRunners $0.00175
4. Blacksmith $0.0025
5. WarpBuild $0.003
6. RunsOn (Graviton spot in your AWS)
7. Depot (Graviton4)
8. runners.io
9. BuildPulse
10. Avrea (Apple M5 Max: fastest, not cheap)

**macOS**
1. NoMac from $0.015 (verify first)
2. compiler.dev from $0.028
3. GetMac (plan minutes)
4. Namespace ~$0.04
5. Revyl $0.05, 1,200 free min
6. GitHub $0.062
7. Blacksmith $0.08
8. Depot $0.08
9. Avrea $0.08
10. WarpBuild, Luxor

**Windows**
1. Blacksmith $0.008 (beta)
2. Depot $0.008
3. Avrea $0.008
4. GitHub $0.010
5. runners.io
6. Namespace (Team plan)
7. WarpBuild $0.016 (4 vCPU minimum)
8. Buildkite hosted $0.016
9. RunsOn (your AWS)
10. Azure Pipelines $40/mo flat per parallel job

**GPU**
1. Machine.dev - T4 to 8x RTX 6000, spot option
2. StarSling - RTX 4090, 5090, PRO 6000
3. DiscountRunners - L4, T4 (waitlist)
4. Depot
5. GitHub larger runners - T4 on Team and Enterprise
6. RunsOn - any EC2 GPU in your AWS
7. Cirun - GPUs in any cloud
8. HyperEnv - EC2 GPUs in your AWS
9. GitLab hosted GPU runners
10. CircleCI GPU executors

**Docker-heavy builds**
1. Depot
2. Blacksmith
3. Namespace
4. WarpBuild
5. Avrea
6. DiscountRunners
7. Skipbox (layers stay warm)
8. StarSling (persistent disks)
9. RunsOn (S3 cache)
10. Buildkite (cache volumes)

**Free tier (private repos, per month unless noted)**
1. Luxor $100 credit, one-off (~25,000 min)
2. Celesto $5 credit, one-off (~7,500 min)
3. Jog 5,000 min
4. Sengi 3,000 min
5. Blacksmith 3,000 min
6. Avrea 3,000 min
7. runners.io 3,000 min
8. BuildPulse 3,000 min
9. Ubicloud $2.50 credit (~2,000 min)
10. Vitko 2,000 min

Public repos: GitHub-hosted is free and unlimited.

**Runs in your own cloud**
1. RunsOn - AWS
2. Cirun - AWS, GCP, Azure, OCI, DigitalOcean, OpenStack
3. WarpBuild BYOC - AWS, GCP, Azure
4. Depot Business - AWS
5. HyperEnv - AWS Marketplace
6. SuperCI - open source, multi-cloud
7. Actuated - your servers
8. Manage Runners - Hetzner, DigitalOcean
9. enomem - Azure
10. AWS CodeBuild

**Agent-friendly**
1. boat - agent VMs as `runs-on: boat`, CLI for logs and cost
2. Celesto - agent sandbox company, open source SDK
3. Latchkey - CLI and MCP server for agents
4. Jog - built for agent-scale PR volume
5. Namespace - runners and devboxes on one platform
6. Luxor - runners plus agent sandboxes
7. exe.dev - warm-cloned VMs in under 0.5 s
8. Depot - sandboxes next to its runners
9. RWX - agent sandboxes next to its CI
10. Manage Runners - MCP server

## Price table

| Provider | $/min, 2 vCPU x64 | vs GitHub | Free usage |
|---|---|---|---|
| [Lizard](https://lizard.build/ci) | $0.00027 | −96% | 7-day trial |
| [Celesto](https://celesto.ai/ci) | $0.00067 | −89% | $5 trial credit |
| [FlameWill](https://flamewill.com) | $0.0009 (arm64 only) | −85% | — |
| [Sengi](https://sengi.run) Basic | $0.001 | −83% | 3,000 min/mo |
| [Jog](https://usejog.com) | $0.0012 | −80% | 5,000 min/mo |
| [Ubicloud](https://www.ubicloud.com/use-cases/github-actions) | $0.00125 | −79% | $2.50 credit/mo |
| [DiscountRunners](https://discountrunners.io) | $0.00175 | −71% | Waitlist |
| [Vitko Runners](https://vitko.inc) | $0.002 | −67% | 2,000 min/mo |
| [Latchkey](https://latchkey.dev) | $0.0025 | −58% | Plans from $5/mo |
| [Preloop](https://preloop.dev) | ~$0.0026–0.003 | −50–57% | 1,000 min/mo (by request) |
| [compiler.dev](https://compiler.dev) | $0.003 ($0.002 for orgs before Nov 4) | −50% | — |
| [Sengi](https://sengi.run) Premium | $0.003 | −50% | — |
| [Blacksmith](https://www.blacksmith.sh) | $0.004 | −33% | 3,000 min/mo |
| [WarpBuild](https://www.warpbuild.com) | $0.004 | −33% | $10 credit |
| [Avrea](https://avrea.com) | $0.004 | −33% | 3,000 min/mo |
| [StarSling](https://starsling.dev) | $0.004 | −33% | — |
| [Luxor](https://luxor.ai) (formerly Tenki) | $0.004 | −33% | $100 credit |
| [runners.io](https://www.runners.io) | $0.004 | −33% | 3,000 min/mo |
| [BuildPulse](https://buildpulse.io/runners) | $0.004 | −33% | 3,000 min |
| [CRACI](https://craci.com) | $0.004 | −33% | — |
| [tempus.build](https://tempus.build) | $0.004 | −33% | — |
| [Namespace](https://namespace.so) | $0.004–0.006 | 0–33% | 30-day trial |
| GitHub-hosted | $0.006 | — | Free on public repos |
| [Depot](https://depot.dev) | $0.006 + plan | 0% | 2,000 min on $20 plan |
| [RunsOn](https://runs-on.com) | ~$0.0009 AWS spot + license | −85% | Free for OSS |
| [Skipbox](https://skipbox.dev) | $39/mo flat, 4 vCPU, unlimited minutes | — | — |

Rate per minute is not cost per job: faster machines bill fewer minutes, and providers round differently. See [Benchmarks](#benchmarks-and-price-trackers).

## Managed runners for GitHub Actions

Someone else runs the machines. Install a GitHub App and change `runs-on:`.

- [Avrea](https://avrea.com) - Fast runners with per-step metrics, searchable logs and SSH into live jobs.
  - ➕ Tops RunsOn's ARM benchmark, Linux, Windows and macOS, 3,000 free minutes.
  - ➖ ARM runs on Apple M5 Max, which costs far more per minute than server ARM.
- [BuildPulse Runners](https://buildpulse.io/runners) - Runners for GitHub Actions, CircleCI and Semaphore, with flaky-test detection.
  - ➕ Up to 64 vCPU, fixed egress IPs, KVM for Android emulators, 3,000 free minutes.
  - ➖ No Windows or macOS.
- [Blacksmith](https://www.blacksmith.sh) - Gaming-class CPUs with colocated Docker layer cache and sticky disks.
  - ➕ Strong Docker caching, no plan fee, 3,000 free minutes, ARM at $0.0025.
  - ➖ Cache add-ons billed per GB. macOS ($0.08) costs more than GitHub. Windows in beta.
- [compiler.dev](https://compiler.dev) - Cheap hosted runners with automatic fallback to GitHub.
  - ➕ Low rate, simple switch, macOS M4 Pro from $0.028.
  - ➖ Prepaid credit, no free tier.
- [DiscountRunners](https://discountrunners.io) - Runners on GCP with Docker layer cache, sticky disks and SSH into failed jobs.
  - ➕ Low rate, arm64, FreeBSD, L4 and T4 GPUs, static egress IP, auto re-run on preemption.
  - ➖ New sign-ups go to a waitlist. Org repos only.
- [CRACI](https://craci.com) - Per-second-billed Linux runners.
  - ➕ Per-second billing.
  - ➖ One published size (2 vCPU, 6 GB).
- [Depot](https://depot.dev) - Fast remote Docker builds, plus runners, a CI engine and sandboxes.
  - ➕ Best-in-class Docker builds with persistent NVMe cache, per-second billing, Graviton4 ARM.
  - ➖ GitHub's rate plus a $20 or $200 plan. Savings come from speed, not price.
- [EngFlow CI Runners](https://www.engflow.com/product/ciRunners) - Runners from a Bazel remote-execution vendor.
  - ➕ Pairs with EngFlow's remote cache and execution. ➖ Beta sign-up, no public pricing.
- [FasterCI](https://fasterci.com) - Managed or on-prem runners tuned for Bazel.
  - ➕ Persistent runners and cache, free starter plan. ➖ Small vendor, Bazel focus.
- [FlameWill](https://flamewill.com) - ARM64 runners in the EU, sized by memory.
  - ➕ Cheapest ARM rate, up to 32 GB RAM on small vCPU counts.
  - ➖ arm64 only (x64 announced), prepaid balance.
- [IBM Power and Z runners](https://github.com/IBM/actionspz) - Hosted runners on real ppc64le and s390x hardware.
  - ➕ Free for approved open source projects. ➖ Apply per project.
- [Incredibuild CI Runners](https://www.incredibuild.com/ci-runners) - `runs-on: incredibuild-runner` with Incredibuild's build cache built in.
  - ➕ Cached from the first build, free for 3 months. ➖ Beta, Ubuntu x64 only.
- [Jog](https://usejog.com) - Cheap Ubuntu VMs for private repos, aimed at agent-scale PR volume.
  - ➕ $0.0012/min, 5,000 free minutes, works on personal accounts, a faster Max tier.
  - ➖ Runner image lacks some of GitHub's preinstalled tools. Linux only.
- [Latchkey](https://latchkey.dev) - Runners plus a CLI and MCP server for coding agents.
  - ➕ Low rate, agent tooling.
  - ➖ Monthly plan required. Linux x64 only: no Windows, macOS, ARM or GPU.
- [Lizard](https://lizard.build/ci) - Firecracker VM per job, with its own checkout, cache and Docker build actions.
  - ➕ Lowest list rate we found, per-second billing, cache disk kept between jobs.
  - ➖ Linux x64 only, orgs only. Check whether a plan fee applies.
- [Luxor](https://luxor.ai) (formerly Tenki) - Runners priced per vCPU-minute, plus agent sandboxes and an AI code reviewer.
  - ➕ $100 credit, queue time free, macOS on M4 Pro, single-use VM per job.
  - ➖ Prepaid: jobs stop when the balance runs out unless auto-reload is on. No Windows.
- [Namespace](https://namespace.so) - Runners, remote builders, Bazel cache and devboxes on its own hardware.
  - ➕ Fastest x64 single-thread in RunsOn's benchmark, cheapest macOS start, Windows GA.
  - ➖ Unit-minute billing (vCPU x minutes x OS multiplier) is hard to predict. Best rates need a plan.
- [Preloop](https://preloop.dev) - MicroVM runners with content-addressed cache, test selection and retry from the failed step.
  - ➕ `plp ci migrate` rewrites your `runs-on:` lines, per-second billing.
  - ➖ Access by request, new.
- [RunJob](https://runjob.eu) - EU runners for GitHub and GitLab, billed on measured CPU load rather than wall time.
  - ➕ Idle time is nearly free, fresh KVM per job, GitLab web terminal.
  - ➖ ARM and Docker layer cache still "coming soon". Hard to compare with per-minute prices.
- [runners.io](https://www.runners.io) - Fresh VM per job on Linux x64, arm64 and Windows.
  - ➕ Windows Server 2022 and 2025, 3,000 free minutes, queue time not billed.
  - ➖ Metering started October 2026, so it's very new.
- [Sengi](https://sengi.run) - Two tiers: Basic for price, Premium for speed.
  - ➕ Lowest hosted x64 list rate, 3,000 free minutes, boot and teardown not billed.
  - ➖ Linux only, max 8 vCPU.
- [Skipbox](https://skipbox.dev) - A dedicated warm VM for a flat monthly price.
  - ➕ Unlimited minutes, Docker layers and package caches stay warm, forks get a throwaway VM.
  - ➖ One concurrent job on the base plan. Warm, not fresh.
- [StarSling](https://starsling.dev) - Runners on 5th-gen EPYC, plus agents that open PRs to speed up your workflows.
  - ➕ Per-second billing, persistent disks, GPU runners, 2–64 vCPU.
  - ➖ Ubuntu only.
- [tempus.build](https://tempus.build) - EU-hosted runners with signed images, SBOM and SLSA provenance.
  - ➕ Supply-chain transparency, the app gets no access to your code, per-second billing.
  - ➖ Orgs only, 8 vCPU on request.
- [Ubicloud](https://www.ubicloud.com/use-cases/github-actions) - Open source cloud (AGPL) on bare metal.
  - ➕ Among the lowest rates, x64 and ARM at the same price, open source.
  - ➖ No macOS or Windows. New accounts default to the pricier premium tier. Slow on some benchmarks.
- [Vitko Runners](https://vitko.inc) - One flat rate with warm starts and test splitting.
  - ➕ No sizes to pick, hard monthly spend cap, 2,000 free minutes.
  - ➖ Private beta, Ubuntu x64 only.
- [WarpBuild](https://www.warpbuild.com) - Linux, ARM, macOS and Windows, hosted or in your cloud.
  - ➕ Widest OS coverage, snapshots, BYOC on AWS, GCP or Azure.
  - ➖ Smallest Windows runner is 4 vCPU ($0.016).

## Agent sandboxes that also run CI

Companies that built VMs for AI agents now sell the same machines as CI runners.

- [boat](https://docs.boat.dev/ci) - Agent VMs, registered as `runs-on: boat`.
  - ➕ Services, containers, cache and artifacts work as on GitHub. CLI for logs and per-job cost.
  - ➖ Needs a $20+ plan. Linux only.
- [Celesto](https://celesto.ai/ci) - Fresh Linux microVMs per job, from an agent sandbox company.
  - ➕ Cheapest hosted rate we found, free Actions cache, open source SDK.
  - ➖ Linux x64 only, custom image (pin your tool versions), prepaid credit.
- [InstaBox](https://instabox.sh/docs/use-cases/ci) - Cloud computers for agents, usable as runners.
  - ➕ Very low per-hour machine pricing, free tier.
  - ➖ Seen as self-hosted by GitHub, so npm trusted publishing doesn't work. Reports of the service going away: confirm before adopting.
- [Namespace Devboxes](https://namespace.so/devbox) - Same platform as its runners, for agents.
- [exe.dev](https://exe.dev/deploy/github-actions) - Agent VMs with a guide for using them as runners.
  - ➕ A runner per job cloned from a warm VM in under half a second, flat $15/mo plan.
  - ➖ You run the dispatcher. GitHub sees it as self-hosted.
- [Beam](https://www.beam.cloud/use-cases/github-actions) - Agent sandbox and GPU cloud with a guide for persistent runner VMs.
  - ➕ Warm disk between jobs, GPUs. ➖ Seen as self-hosted, you register it yourself.
- [ComputeSDK Actions](https://www.computesdk.com/actions) - Runs supported workflows across sandbox providers like Modal and E2B.
  - ➖ Only supported workflows, not a full runner replacement.
- [Luxor](https://luxor.ai), [Depot](https://depot.dev) and [RWX](https://www.rwx.com) - Also sell agent sandboxes next to their CI.

## macOS runners

- [GetMac](https://getmac.io) - Managed M4 runners in its own racks, `runs-on: getmac`.
  - ➕ Lowest per-minute macOS if you use your plan's minutes.
  - ➖ Plans of minutes; jobs queue when they run out.
- [Namespace](https://namespace.so) - From ~$0.04/min on a plan, M4 Pro.
- [WarpBuild](https://www.warpbuild.com), [Blacksmith](https://www.blacksmith.sh), [Depot](https://depot.dev), [Avrea](https://avrea.com), [Tenki](https://tenki.cloud), [compiler.dev](https://compiler.dev) - All offer macOS alongside Linux.
- [Bitrise Build Hub](https://bitrise.io/platform/build-hub) - Mobile-first macOS and Linux runners.
  - ➕ Built for iOS and Android teams, common landing spot after Cirrus.
  - ➖ Monthly tiers; overkill for plain Linux CI.
- [MacStadium Orka](https://github.com/macstadium/orka-github-actions-integration) - Ephemeral macOS VMs on an Orka cluster.
  - ➕ Clean VM per job at scale, Android emulators on the same Macs.
  - ➖ You run the cluster. Hosted Macs prepaid monthly, no trial.
- [Scaleway](https://www.scaleway.com/en/) - Bare-metal Mac minis in Europe, you install the runner.
  - ➖ Apple's 24-hour minimum makes hourly billing less useful.
- [MacRun](https://macrun.dev) - Monthly Mac mini rental.
- [NoMac](https://nomac.app) - Fresh macOS VMs per job from $0.015/min, plus Macs for agents.
  - ➖ The CI product is mostly described on its own blog. Verify before adopting.
- [Revyl](https://revyl.com) - Single-use Macs, `runs-on: revyl-macos`, $0.05/min, 1,200 free minutes, plus device testing.
- [XenoBox](https://xenobox.dev/) - GitHub Actions macOS runners on Apple silicon, `runs-on: xenobox-macos-latest`, [$0.03/min](https://docs.xenobox.dev/reference/pricing) billed by the second.
  - ➕ No monthly base fee, 25GB Actions cache included per organization. Sticky disk is $0.50 per GB-month for what you use.
  - ➖ GitHub organizations only, macOS only, no spending limit that stops paid jobs. Free trial: 200 macOS minutes, no card, once per organization, 30 days from the first job, one job at a time, up to 30 minutes per job.
- [Anka Build Cloud](https://veertu.com/anka-build/) - macOS VMs on your own Macs or EC2 Mac, licensed.
- [AWS EC2 Mac](https://aws.amazon.com/ec2/instance-types/mac/) - Mac minis as dedicated hosts. Works with RunsOn, Anka and Orka. 24-hour minimum.
- [MacinCloud](https://www.macincloud.com) - Long-running Mac rental with a runner plan for GitHub, GitLab, Azure and Bitbucket.
- [Flow Swiss](https://flow.swiss/mac-bare-metal) - Hourly Mac bare metal in Switzerland.
- [OakHost](https://www.oakhost.com) - Dedicated Mac minis in Germany, from €70/mo.
- [My Remote Mac](https://myremotemac.com) - Dedicated M4 and M6 Mac minis, daily or monthly.
- [RentaMac](https://rentamac.io) - Dedicated Mac minis from about $4/day.
- [MacWeb](https://macweb.com) - Mac mini clusters for CI, enterprise sales.
- [Xcode Cloud](https://developer.apple.com/xcode-cloud/) - Apple's own CI, 25 hours/mo with the developer program.
- [Expo EAS Build](https://expo.dev/pricing) - Hosted iOS and Android builds for React Native.
- [Appcircle](https://appcircle.io) - Mobile CI/CD with a free tier, also self-hostable.
- [Codemagic](https://codemagic.io/pricing/) - Mobile CI with M2 and M4 Macs, 500 free minutes.

## GPU runners

- [Machine.dev](https://machine.dev) - Managed GPU runners from T4 to 8x RTX 6000, spot option.
  - ➕ CUDA and drivers preinstalled, per-minute billing.
  - ➖ AWS-backed, so GPU availability follows AWS.
- [StarSling](https://starsling.dev) - RTX 4090, 5090 and RTX PRO 6000 runners.
- [DiscountRunners](https://discountrunners.io) - L4 and T4 GPUs on GCP (waitlist).
- [Depot](https://depot.dev) - GPU runners alongside its Linux fleet.
- [Cirun](https://cirun.io) - GPU instances in your own cloud.
- [HyperEnv](https://hyperenv.com) - T4 and other EC2 GPUs in your AWS account.
- [RunsOn](https://runs-on.com) - Any EC2 GPU instance in your AWS account.
- GitHub-hosted [larger runners](https://docs.github.com/en/actions/concepts/runners/larger-runners) - T4 GPU on Team and Enterprise plans.

## Runners in your own cloud

The VMs live in your account. You pay your cloud bill plus a fee, and own quotas and upgrades.

- [RunsOn](https://runs-on.com) - CloudFormation stack that starts an EC2 instance per job.
  - ➕ Raw AWS prices with spot, any instance type, code never leaves your VPC. Free for OSS.
  - ➖ AWS only. License from €300 a year, tiered by runner count. You run the stack.
- [Cirun](https://cirun.io) - On-demand runners on AWS, GCP, Azure, OCI, DigitalOcean, OpenStack or on-prem.
  - ➕ Most clouds supported, free for public repos (conda-forge uses it).
  - ➖ Per-repo plans for private repos. Small team.
- [WarpBuild BYOC](https://www.warpbuild.com) - WarpBuild's control plane, your AWS, GCP or Azure.
  - ➖ $0.002/min on top of your cloud bill.
- [Depot](https://depot.dev) - Runners in your AWS account on the Business plan.
- [enomem](https://enomem.dev) - CLI that deploys autoscaling runners into your Azure account.
  - ➕ Free for personal use, flat team plan.
  - ➖ Azure only.
- [Actuated](https://actuated.com) - Firecracker microVM runners on your own servers.
  - ➕ Flat price per server, any amount of minutes, runs in your datacenter.
  - ➖ $150/month per server, plus the hardware.
- [HyperEnv](https://hyperenv.com) - Ephemeral EC2 runners in your AWS, billed through AWS Marketplace.
  - ➕ Spot, S3 cache, VPC access, GitHub Enterprise Server, ISO 27001.
  - ➖ AWS only.
- [SuperCI](https://superci.dev) - Open source (MIT) control plane that routes jobs across AWS spot, Cloudflare Containers and Modal.
  - ➕ No vendor account, works for GitHub and GitLab. ➖ You own the infrastructure.
- [Manage Runners](https://managerunners.com) - Autoscaling GitHub and GitLab runners on your Hetzner or DigitalOcean account.
  - ➕ €5.90/mo for unlimited runners on cheap servers, CLI and MCP. ➖ You pay and operate the servers.
- [Aspect Workflows](https://aspect.build) - Bazel CI runners and remote cache in your AWS or GCP. For Bazel shops.
- [Azure Managed DevOps Pools](https://learn.microsoft.com/en-us/azure/devops/managed-devops-pools/overview) - Microsoft-managed Azure Pipelines agents in your subscription.
- [gcrunner](https://gcrunner.com) - Short-lived runner VMs in your Google Cloud project via Cloud Run and Terraform.
- [Azure Container Apps jobs](https://learn.microsoft.com/en-us/azure/container-apps/tutorial-ci-cd-runners-jobs) - Event-driven runners as serverless container jobs in Azure.
- [AWS CodeBuild runners](https://docs.aws.amazon.com/codebuild/latest/userguide/action-runner.html) - CodeBuild as a GitHub Actions runner.
  - ➕ No servers to manage, AWS billing and IAM.
  - ➖ CodeBuild per-minute rates, AWS-flavoured setup.

## Self-hosted, open source

Free software, your machines, your on-call. Don't use self-hosted runners on public repos without locking down fork PRs.

- [Actions Runner Controller](https://github.com/actions/actions-runner-controller) - GitHub's official Kubernetes operator.
  - ➕ Official, free, any Kubernetes cluster.
  - ➖ You run Kubernetes, images, caches and capacity.
- [terraform-aws-github-runner](https://github.com/github-aws-runners/terraform-aws-github-runner) - Ephemeral runners on EC2 spot via Lambda and SQS.
  - ➕ Mature and widely used. ➖ Many moving parts.
- [garm](https://github.com/cloudbase/garm) - Runner manager with pluggable providers: Kubernetes, EC2, GCP, Azure, OpenStack, LXD, Incus and more.
- [forge](https://github.com/cisco-open/forge) - Cisco's multi-tenant layer over ARC and terraform-aws-github-runner.
- [ec2-github-runner](https://github.com/machulav/ec2-github-runner) - Start an EC2 runner for one job, stop it after.
- [gcp-hosted-github-runner](https://github.com/Privatehive/gcp-hosted-github-runner) - Autoscaling runners on Google Cloud.
- [sprinters](https://github.com/sprinters-sh/sprinters) - Ephemeral runners in your AWS account.
- [docker-github-actions-runner](https://github.com/myoung34/docker-github-actions-runner) - The common Docker image for a runner.
- [Tart](https://github.com/cirruslabs/tart) and [Orchard](https://github.com/cirruslabs/orchard) - macOS and Linux VMs on Apple Silicon, from Cirrus Labs, now free to use.
- [Potluck](https://potluck.sh) - Pools your team's idle Macs and Linux boxes into runners (Apache-2.0, by Sengi).
- [Codemany](https://codemany.com) - Fresh runners on your own Mac or Linux machines, $20/mo for 2 machines.
- [runner-modal](https://github.com/modal-projects/runner-modal) - Runners on Modal.
- [TestFlows GitHub Hetzner Runners](https://github.com/testflows/TestFlows-GitHub-Hetzner-Runners) - Autoscaling runners on Hetzner Cloud.
- [google-cloud-github-runner](https://github.com/Cyclenerd/google-cloud-github-runner) - Ephemeral runners on Google Cloud.
- [Runyard](https://github.com/frankievalentine/runyard) - Runners for GitHub and Forgejo on your machines or boat.
- [Fireactions](https://github.com/hostinger/fireactions) - Hostinger's ephemeral runners in Firecracker microVMs on your bare metal.
- [myshoes](https://github.com/whywaita/myshoes) - Autoscaling VM runners through pluggable providers such as LXD and OpenStack.
- [zoomies](https://github.com/eyupio/zoomies) - Lightweight fleet controller for ephemeral self-hosted runners.
- [ephemerd](https://github.com/ephemerd/ephemerd) - One binary for ephemeral runners: containers on Linux, Hyper-V on Windows.
- [kubevirt-actions-runner](https://github.com/electrocucaracha/kubevirt-actions-runner) - Runners as KubeVirt VMs, alongside ARC.
- [github-actions-runner-operator](https://github.com/evryfs/github-actions-runner-operator) - Community Kubernetes operator, an alternative to ARC.
- [hcloud-github-runner](https://github.com/Cyclenerd/hcloud-github-runner) - Action that creates a Hetzner Cloud runner for one job and deletes it after.
- [terraform-google-github-actions-runners](https://github.com/terraform-google-modules/terraform-google-github-actions-runners) - Google's official Terraform modules for runners on GCE or GKE.
- [actions/scaleset](https://github.com/actions/scaleset) - GitHub's official Go client for building your own autoscaler.

**macOS on Apple Silicon**

- [Cilicon](https://github.com/traderepublic/Cilicon) - Trade Republic's ephemeral macOS VMs for GitHub, GitLab and Buildkite.
- [Tartelet](https://github.com/framna-dk/tartelet) - macOS app that runs several runners, each in a throwaway Tart VM.
- [kinhin](https://github.com/RabinApps/kinhin) - Ephemeral autoscaling runners on your Mac for GitHub and GitLab.

**Actions-format workflows without GitHub's runner**

- [act](https://github.com/nektos/act) - Run GitHub Actions workflows locally in Docker. For testing, not a fleet.
- [github-act-runner](https://github.com/ChristopherHX/github-act-runner) - Drop-in self-hosted runner built on act.
- [Gitea runner](https://gitea.com/gitea/runner) - Official runner for Gitea Actions.
- [Forgejo Runner](https://code.forgejo.org/forgejo/runner) - Official runner for Forgejo Actions.

**GitLab, Buildkite and others**

- [GitLab Runner](https://gitlab.com/gitlab-org/gitlab-runner) - Official runner. Its docker-autoscaler executor with fleeting plugins replaces Docker Machine.
- [fleeting-plugin-hetzner](https://github.com/hetznercloud/fleeting-plugin-hetzner) - Hetzner's plugin for autoscaling GitLab Runner.
- [terraform-aws-gitlab-runner](https://github.com/cattle-ops/terraform-aws-gitlab-runner) - Autoscaling GitLab runners on EC2 spot.
- [Buildkite Elastic CI Stack for AWS](https://github.com/buildkite/elastic-ci-stack-for-aws) - Autoscaling Buildkite agents in your VPC.
- [Woodpecker CI](https://github.com/woodpecker-ci/woodpecker) - Self-hosted CI engine with Docker, Kubernetes or local agents.

> GitHub announced a $0.002/min fee on self-hosted runners for March 2026, then postponed it. As of November 2026 it is not in effect.

## Remote build caches and execution

Not runners, but often the bigger speedup: skip work instead of doing it faster.

- [BuildBuddy](https://www.buildbuddy.io) - Bazel remote cache, remote execution and workflows, generous free tier.
- [NativeLink](https://nativelink.com) - Source-available remote execution and cache for Bazel, Buck2 and others.
- [Develocity](https://develocity.ai) - Gradle and Maven build cache, test distribution and predictive test selection.
- [Turborepo Remote Cache](https://turborepo.dev/docs/core-concepts/remote-caching) - Vercel-hosted cache for JS monorepos.

## Hosted runners on other CI platforms

If you're open to leaving GitHub Actions entirely.

- [Buildkite hosted agents](https://buildkite.com/docs/pipelines/hosted-agents) - Linux $0.004 per vCPU-minute ($0.008 at 2 vCPU), macOS and Windows too, plus platform plan. Mixes hosted and self-hosted agents.
- [GitLab hosted runners](https://docs.gitlab.com/ci/runners/hosted_runners/) - Compute-minute quotas with size and OS multipliers.
- [CircleCI](https://circleci.com) - Credit-based, many executor types including macOS and GPU.
- [Azure Pipelines](https://azure.microsoft.com/en-us/products/devops/pipelines) - $40/month per parallel job with unlimited minutes.
- [Bitbucket Pipelines](https://www.atlassian.com/software/bitbucket/features/pipelines) - Bundled with Bitbucket plans.
- [Semaphore](https://semaphore.io) - Fast CI with an open source community edition.
- [Harness CI Cloud](https://www.harness.io/products/continuous-integration) - Hosted builds with test intelligence.
- [RWX](https://www.rwx.com) - CI with content-based caching, $0.00007 per vCPU-second, SOC2 Type 2.
- [Codemagic](https://codemagic.io) - Mobile CI, Linux and Windows $0.045/min, Macs from $0.095.
- [Travis CI](https://www.travis-ci.com) - Credits from $15/mo. Linux, ARM, IBM, FreeBSD, Windows, GPU.
- [AppVeyor](https://www.appveyor.com) - Windows-first, $29–99/mo per concurrent job.
- [garnix](https://garnix.io) - CI for Nix flakes, Linux and macOS.
- [Cloud-Runner](https://cloud-runner.com) and [RocketRunner](https://rocketrunner.io/gitlab-runners/) - Managed GitLab runners.
- [Google Cloud Build](https://cloud.google.com/build) - Serverless GCP CI, 2,500 free build minutes a month.
- [TeamCity Cloud](https://www.jetbrains.com/teamcity/cloud/) - JetBrains' hosted TeamCity, billed per committer.
- [Nx Cloud](https://nx.dev/pricing) - Distributed task execution that now runs whole pipelines. Best for Nx monorepos.
- [Dagger Cloud](https://dagger.io/pricing/) - Bills CPU actually used, cached work is cheaper. Requires Dagger.
- [Buddy](https://buddy.works) - Usage-based CI/CD with a visual pipeline editor.
- [Gitea Cloud](https://about.gitea.com/products/cloud/) - Hosted Gitea with on-demand Actions runners.
- [Codebahn](https://codebahn.net) and [Fjord](https://fjord.sh) - Managed Forgejo with CI runners, EU options.
- [Stackhero GitLab Runner](https://www.stackhero.io/en-US/services/GitLab-Runner/pricing) - Dedicated managed GitLab runner from $19/mo, unlimited minutes.
- [Depot CI](https://depot.dev/products/ci) - Depot's own CI engine, billed per vCPU-second.

## Shut down or winding down

Runner companies are not forever. Keep your `runs-on:` labels in one place so moving is a one-line change.

- **BuildJet** - Stopped running jobs on March 31, 2026, saying GitHub's own faster and ARM runners had closed the gap.
- **Cirrus CI** - Stopped June 1, 2026 when the Cirrus Labs team joined OpenAI's agent infrastructure group.
- **Cirrus Runners** - Closed to new customers since April 2026, existing contracts honored until they end.
- **Shipfox** - Pivoted to an AI agent workflow platform.
- **Earthly Satellites** - Earthly's site now sells a different product. The remote runner offering appears to be gone.
- **Ionic Appflow** - No new sales since February 2025, service ends December 31, 2027.

## How to choose

- **Lowest bill, Linux only:** Lizard, Celesto, Sengi Basic, Jog or Ubicloud.
- **Faster Linux builds, no plan fee:** Blacksmith, WarpBuild, Avrea or Sengi Premium.
- **Docker-heavy pipelines:** Depot or Blacksmith.
- **ARM:** FlameWill for price, Avrea for speed.
- **macOS:** Namespace or GetMac, or Tart on your own Macs.
- **GPU:** Machine.dev or StarSling hosted, Cirun or RunsOn in your cloud.
- **Code must stay in your account:** RunsOn, Cirun, WarpBuild BYOC, enomem or Actuated.
- **Public repos:** stay on GitHub-hosted. It's free.

## Benchmarks and price trackers

Most are run by a vendor that is also measured. Read the method.

- [RunsOn benchmarks](https://runs-on.com/benchmarks/) - CPU and real-build benchmarks across providers.
- [openrunners](https://openrunners.io) - List prices plus measured job cost, raw runs published.
- [runnersbench](https://runnersbench.com) - Cost per real build across providers.
- [CI Bench](https://cibench.com) - 12 open source workloads (maintained by Vitko).
- [github-actions-runner-prices](https://github.com/claycantrell/github-actions-runner-prices) - Dated JSON and CSV of list prices (maintained by Sengi).
- [cirunners.org](https://cirunners.org) - Directory of hosted runners.
- [agentsandboxes.org](https://agentsandboxes.org) - The same idea for agent sandboxes.
- [awesome-runners](https://github.com/jonico/awesome-runners) - Feature matrix of self-hosted runner tools.

## Beyond CI: computers for coding agents

Boat, Celesto, InstaBox and Namespace all started selling agent machines before CI. Cirrus Labs joined OpenAI's agent infrastructure group. The next big consumer of ephemeral build machines is coding agents: they need what CI needs (an isolated machine with your repo and toolchain), but for longer, with a human watching and steering.

- [OpenComputer](https://github.com/diggerhq/opencomputer) - Open source, self-hostable coding agent you work with in Slack. Each task gets its own computer, in your cloud or ours, and lands as a pull request.

## Contributing

Price wrong? Provider missing? Open a PR. Link the provider's own pricing page as the source, and say if you work for the provider.

Maintained by the [OpenComputer](https://opencomputer.dev) team. We don't sell CI runners.
