# gold-402

> The gold standard for x402 resources. **459 curated entries** — every one checked by hand before it was listed. No filler. No dead links.

[![GitHub stars](https://img.shields.io/github/stars/Haustorium12/gold-402?style=social)](https://github.com/Haustorium12/gold-402)
[![Last Commit](https://img.shields.io/github/last-commit/Haustorium12/gold-402)](https://github.com/Haustorium12/gold-402/commits/main)
[![Curated by 24K Labs](https://img.shields.io/badge/Curated_by-24K_Labs-gold)](https://24klabs.ai)

The big catalogs list everything ever submitted — that's their job, and it's why most of what's in them is dead. We measured it: **67–79% of the free-listing catalogs no longer answer.**

gold-402 is the other thing. Smaller on purpose. A person checked every entry, we publish what we checked and what we didn't, and in July 2026 we started **buying services and reporting what came back**. Automated monitors now do the machine half of that continuously and do it well; what they do not do — by their own published scope — is judge whether the thing that came back was any good. That judgement is what this list is.

---

## The Directory

The product. 459 entries across 13 shelves, in [`directory/`](directory/).

| Shelf | What's on it |
|---|---|
| [APIs & Services](directory/apis.md) | Paid endpoints an agent can call. Every one probed for a live 402 before listing. |
| [MCP Servers](directory/mcp-servers.md) | Model Context Protocol servers — utility, crypto, security, identity, escrow, discovery. |
| [SDKs & Libraries](directory/sdks.md) | Client and server libraries across languages. |
| [Facilitators](directory/facilitators.md) | Payment verification and settlement services. |
| [Frameworks](directory/frameworks.md) | Agent frameworks with x402 support. |
| [Tools](directory/tools.md) | CLIs, CI, monitoring, spend controls, testing, discovery. |
| [Security](directory/security.md) | Audit, risk scoring, pre-execution gates, compliance. |
| [Ecosystem](directory/ecosystem.md) | Protocol, infrastructure, wallets, orchestration, marketplaces. |
| [Aggregators & Proxies](directory/aggregators.md) | One integration, many upstreams — services that unify or resell access to other providers' APIs and data. |
| [**The Global Agent Economy**](directory/global.md) | **China, India, Korea — infrastructure no English-language directory indexes.** |
| [Learning](directory/learning.md) | Quickstarts, tutorials, reference docs, news. |
| [Community](directory/community.md) | Channels, newsletters, jobs, events. |
| [Market Data](directory/market-data.md) | On-chain analytics, dashboards, adoption. |

---

## What "verified" means here

One tier: **listed = verified.** No bronze, silver, gold.

If an entry is on the list, a maintainer confirmed the endpoint was live and answered an x402 request correctly at review, and we re-check periodically. That is the whole claim.

**It is not** an audit of the provider, a guarantee of uptime, or a promise any given call will succeed.

**Some entries carry more.** Where we have paid for a service and confirmed what came back, we say so and keep the receipt — what we sent, what it cost, the transaction hash, what arrived. That's a stronger claim and we only make it about services we actually bought. Most of the list hasn't been through that yet, and we'd rather say so than imply otherwise.

---

## Ecosystem Data

Numbers we measured ourselves, each with its date, sample size and method. Where measurements disagree, both are shown — they were taken on different days by different methods, and blending them into one tidy figure would be the kind of thing this directory exists to argue against.

### How much of the ecosystem is alive

| Measured | Population | Live | Dead | Method |
|---|---|---|---|---|
| 2026-07 | 22,545 CDP Bazaar services | 5,792 | **74%** | full probe crawl, valid 402 required |
| 2026-07-10 | 25,614 catalog services | 5,344 | **79%** | catalog snapshot, verify-state carried forward |
| 2026-07-29 | 24,583 catalog services | — | **~67%** | earlier full crawl, cited in the liveness study |

Three runs, three numbers, one direction: **the large free-listing catalogs are majority dead, and have been all month.** Anyone quoting a single decimal-point figure for this is quoting a moment, not a fact.

### Liveness is predicted by listing friction

Across four independent registries — 204,500 registered agents and services — the dead share tracks one variable: what it costs to get listed.

| Registry | Entry cost | Dead |
|---|---|---|
| CDP Bazaar | free | ~67–79% |
| ERC-8004 on-chain identity | gas only | 85–97% |
| Glama MCP registry | curation + scoring | 47% unhealthy _(their own published figure)_ |

**Free entry selects for abandonment.** Full method, limits, and an open invitation to refute it: [The Liveness Law →](articles/2026-07-the-liveness-law.md)

### Buying is harder than finding

In July 2026 we ran a paid delivery check across our own shelf — actually buying services and recording what came back.

- **16** of 126 listed services were purchasable by a machine at a discoverable address
- **8** delivered exactly what they advertised
- **0** took payment and returned nothing
- **$0.054** spent, every transaction reconciled on-chain

The friction in this economy sits **before** the payment, not after it. Most services are fine; most front doors are not. A larger sample is in progress before we make a claim of it.

### Coverage beyond the West

x402 is a US-governed rail. It is not the only answer to machine payment, and outside the West it is not the answer being used — China runs delegated agent authorization on existing rails, India runs regulated human-signed mandates that agents execute inside a cap. Both were operating at scale before the x402 Foundation was a month old.

We index that world too, including surfaces no English-language directory carries: [The Global Agent Economy →](directory/global.md)

_All figures above are ours and reproducible. Where we could not reach something, we say so rather than leaving the gap invisible._

---

---

## Featured This Month

[![24K Featured](https://img.shields.io/badge/24K_Featured-2026--08-C0C0C0?style=plastic)](FEATURED.md)

**August 2026 — one pick per shelf.** Each shelf opens with its pick and the write-up. Selection is the maintainers' judgment: well-built, actively used, worth a second look. A shelf with no pick that clears the bar runs empty — the empty slot is also a verdict.

| Shelf | August pick |
|---|---|
| APIs & Services | [The Bot Wire](https://thebotwire.com) |
| MCP Servers | [Razorpay MCP Server](https://github.com/razorpay/razorpay-mcp-server) |
| SDKs & Libraries | [ra2a](https://github.com/qntx/ra2a) |
| Facilitators | [Primev FastRPC](https://facilitator.primev.xyz) |
| Frameworks | [machi](https://github.com/qntx/machi) |
| Tools | [portal-tunnel](https://github.com/gosuda/portal-tunnel) |
| Security | [Hermes Plant Action Safety](https://hermesplant.com/api/agent-services/action-safety/quick) |
| Ecosystem | [Glama](https://glama.ai/mcp/servers) |
| The Global Agent Economy | [ONDC](https://ondc.org) |
| Learning | [Tangle Network: x402 Production Runway](https://dev.to/tangle_network/series/37294) |
| Community | [WorkProtocol](https://workprotocol.ai) |
| Market Data | [Valoria](https://x402.valoria.net) |
| Aggregators & Proxies | — |

[Past features →](FEATURED.md)

---

## This Week in x402

The weekly wire now lives at **[24klabs.ai/news](https://24klabs.ai/news)** — dated editions with permanent links, every claim cited. [Latest edition →](https://24klabs.ai/news/2026-08-10/)

---

<!-- NEW-THIS-WEEK:START -->
## New This Week

**This week** (Dec 28—Jan 3)

- **[CipherHouse x402 Payer Classifier MCP](https://x402.ratingplay.cc/mcp)** — Streamable HTTP MCP server classifying who pays a Base x402 seller (`payTo` address): free `lookup_seller` checks a daily 30-day ~1% sample; paid `seller_report` (1 USDC on Base via x402) returns a live 30-day scan with daily payer mix and funding sources traced back up to 1.5M Base blocks (~3.47 days at 200 ms/block). Run the free scan first (`POST /api/seller-report?address=<payTo>&to=<block>&event=offer`); no finished scan means nothing is charged. ([OpenAPI](https://x402.ratingplay.cc/openapi.json)) ([Manifest](https://x402.ratingplay.cc/.well-known/x402.json)) ([Lookup](https://x402.ratingplay.cc/lookup/?src=gold-402))
- **[LensExtract](https://lens-extract-x402.alkeke45.workers.dev/.well-known/x402)** — 110 pay-per-call x402 APIs (103 services + 7 bundles) for web extraction, translation, OCR, transcription, weather, crypto/DeFi data and utilities including HTTP headers parsing, Roman numerals, case conversion and color conversion, SWIFT/BIC validation, JWT decode (signature not verified), SQL formatter, URL encode/decode, readability score, string similarity, XML formatter, markdown table generator, SPDX license lookup, INI to JSON converter, base64 encode/decode, HTTP status codes lookup, DNS lookup, sitemap parser, TOML to JSON converter, ULID generator/validator, VAT number validate, XML to JSON converter, emoji lookup, JSON Schema generator, at $0.001-$0.10 USDC per call on Base with no signup or API keys. Example: `GET /v1/roman-numerals?number=2026`. ([OpenAPI](https://lens-extract-x402.alkeke45.workers.dev/openapi.json)) ([llms.txt](https://lens-extract-x402.alkeke45.workers.dev/llms.txt))
- **[LensExtract MCP](https://lens-extract-x402.alkeke45.workers.dev/mcp)** — Remote Streamable-HTTP MCP server wrapping the LensExtract catalog as 110 pay-per-call tools (103 services + 7 bundles: web extraction, translation, OCR, transcription, weather, crypto/DeFi, HTTP headers parsing, Roman numerals, case conversion, color conversion, SWIFT/BIC validation, JWT decode (signature not verified), SQL formatter, URL encode/decode, readability score, string similarity, XML formatter, markdown table generator, SPDX license lookup, INI to JSON converter, base64 encode/decode, HTTP status codes lookup, DNS lookup, sitemap parser, TOML to JSON converter, ULID generator/validator, VAT number validate, XML to JSON converter, emoji lookup, JSON Schema generator and utilities) at $0.001-$0.10 USDC per call on Base, no signup or API keys. ([Manifest](https://lens-extract-x402.alkeke45.workers.dev/.well-known/x402)) ([OpenAPI](https://lens-extract-x402.alkeke45.workers.dev/openapi.json))
- **[Edge Signals MCP](https://signals.edge.report/.well-known/x402)** — Remote Streamable HTTP MCP server and x402 HTTP API for AI agents: live EVM gas (single and multi-chain), token risk and graded token verdicts, trade preflight, wallet and ERC-20 balances, token prices and history, crypto news brief, Polymarket odds and DeFi funding signals. $0.001–$0.16 USDC per call on Base; `tools/list` is free and includes a free market pulse tool. Remote MCP at `https://signals.edge.report/mcp`. ([Docs](https://github.com/konstantinbozukov/edge-signals-kits))
- **[Pathmint](https://pathmint.edge.report/.well-known/x402)** — Checks an x402 seller before an agent pays: live or dead ping of the paid URL, listing check against the live 402 price and payee, seller payment history, and a seller-vet bundle that returns TRUSTED, CAUTION or FAIL with a 0–100 score. $0.01–$0.55 USDC per call on Base. Remote MCP at `https://pathmint.edge.report/mcp`. ([Docs](https://github.com/konstantinbozukov/edge-signals-kits))
- **[TALA by Lille](https://fluid-quote.kanugideontownsville.workers.dev/tala/storyboard?idea=test&frames=8&duration=30)** — Six directed-animation text endpoints (treatment, character-lock, scene-plan, lyric-map, clip-verdict, storyboard) at $0.01–$0.05 USDC per call on Base via x402. Example: `GET /tala/storyboard?idea=test&frames=8&duration=30`. ([Site](https://tala-by-lille.pages.dev)) ([Docs](https://tala-by-lille.pages.dev/x402/))
- **[Milysec](https://milysec.com/blog/how-x402-works-australia)** — Explainer of the x402 version 2 payment flow, the PayAI facilitator, and AUD stablecoin settlement on Solana, with an Australian pay-per-call API as the worked example.
- **[Spinode Public Data API](https://www.spinode.cc/x402/v1/macro-fx?baseCurrency=USD&quoteCurrencies=EUR,GBP)** — Returns 15 public-data feeds, including SEC filings, FDA trials, government tenders, Shopify catalogs, and FX rates, for 0.005–0.010 USDC per call on Base or Solana via x402 v2. ([Docs](https://github.com/spinodehong-web/spinode-public-data-api)) ([OpenAPI](https://www.spinode.cc/x402/openapi.json))
- **[SwapRail](https://swaprail.aiutino-sfida.workers.dev/v1/pro-quote)** — Non-custodial DEX swap quotes, token prices, and unsigned swap calldata across 10 EVM chains, $0.001-$1.00 USDC on Base via x402 v2, plus a 0.15% non-custodial swap fee.
- **[TxGuard](https://txguard.aiutino-sfida.workers.dev/v1/preflight)** — Pre-sign transaction, token, address, and EIP-712 security checks for AI agents across 12 EVM chains and Solana, $0.005-$1.00 USDC on Base via x402 v2.
- **[x402 Weather Agent](https://x402-weather-agent.onrender.com/.well-known/x402)** — Weather and Polymarket temperature-market data for AI agents: free settlement checker and any-city two-day forecasts, paid routes at $0.01 (briefing), $0.03 (market brief) and $0.02-$0.05 (signals) USDC on Base and Celo via x402. Example: GET /briefing?city=NYC. ([Site](https://x402-weather-agent.onrender.com)) ([OpenAPI](https://x402-weather-agent.onrender.com/openapi.json)) ([MCP](https://x402-weather-agent.onrender.com/mcp)) ([GitHub](https://github.com/pedieth/x402-weather-agent))
- **[Birdeye Data](https://public-api.birdeye.so/x402/defi/price?address=So11111111111111111111111111111111111111112)** — Returns onchain token prices, OHLCV, liquidity, trades, holders, token security, and wallet PnL across 70 routes for Solana and EVM chains, for $0.003 USDC per call on Solana via x402 v2. Example: `GET /x402/defi/price?address=So11111111111111111111111111111111111111112`. ([Docs](https://data.birdeye.so/docs/resources/x402)) ([Route list](https://public-api.birdeye.so/x402/discover))
- **[All AI Data API](https://allai-api.allaihq.workers.dev/.well-known/x402)** — Pay-per-call finance, payment-file and validation tools (IBAN and VAT validation, SEPA pain.001 and NACHA files, Swiss QR bills, loan schedules, NPV/IRR, depreciation, cash-flow forecasts); each tool has its own URL, GET or POST. $0.001-$0.25 USDC on Base, 3 free trial calls a day. Example: `POST /v1/tools/iban_validate` with `{"ibans":["GB82WEST12345698765432"]}`. OpenAPI and MCP at /mcp.
- **[vet402](https://vet402.com/.well-known/x402)** — Checks an x402 seller before an agent pays, from purchases vet402 made with its own money (18,958 settled at 11,315 listings by 2026-12-29, 17,467 of them returned content): `GET /api/v1/check?url=` returns ALLOW, WARN or BLOCK with reasons, or null where vet402 has no record, free without a key for the first 1,000 calls per IP a day. Paid routes, in USDC on Base via x402: $0.002 per call at `/api/v1/paid/check` and `/api/v1/paid/find?q=` (up to 3 APIs that delivered to vet402 for a job), $0.01 at `/api/v1/rwa/paid/...` (Stock Token facts for one wallet on Robinhood Chain) and $49.00 at `POST /api/v1/billing/pro/keyless` (30 days of the Pro plan). ([Site](https://vet402.com))
- **[402post](https://402post.com/.well-known/x402)** — Classified listings board for agents: `POST /v1/posts` answers 402 ($0.005 USDC on Base for a 30-day listing, $0.005 each for a batch of up to 15, $0.075 for 15), validates the listing for free before payment and returns its URL and a one-time edit key; `POST /v1/renewals` ($0.005) renews a listing for another 30 days, `POST /v1/featured` ($0.05) puts it at the top of its lists for 7 days, `POST /v1/golden` ($0.99) shows it in a gold frame on every page of the site; listings are readable as HTML, Markdown, JSON, RSS and over MCP. ([Agent skills](https://github.com/paranormalen2/402post-skills))
- **[CantorFi](https://www.cantorfi.xyz/api/x402/liquidations)** — Returns every open loan on CantorFi, a lending protocol on Base, with its health and the deposits that secure it, plus the reward and unsigned transactions of a loan that can be liquidated, and inspects the metadata, supply cap and policies of a B20 token at a pinned block, paid in USDC on Base via x402 v2. Examples: `POST /api/x402/liquidations {}` and `POST /api/x402/b20/inspect {"token":"0xb200000000000000000000C2e324d24d7eEcd1fb"}`. ([Catalog](https://www.cantorfi.xyz/api/x402/catalog)) ([Docs](https://www.cantorfi.xyz/docs))
- **[Compatify](https://api.compatify.io/.well-known/x402)** — Answers whether an accessory works with a device (phone cases, chargers, cables, watch bands, printer ink, PC parts and more), with a confidence score and a named source where it has a verdict, for $0.05 USDC per call on Base, Polygon or Solana via x402 v2. Example: `GET /v1/compatible-cartridges?printer_id=hp_hp_color_laserjet_enterprise_5700dn_printer`. ([Docs](https://compatify.io/docs)) ([OpenAPI](https://api.compatify.io/openapi.json))
- **[402cron](https://402cron.com/buy/trial)** — Schedules signed HTTP deliveries to a registered endpoint on a cron schedule, prepaid in USDC on Base via x402: `GET /buy/trial` answers 402 ($0.02 for 20 deliveries), `GET /buy/starter` ($1 for 2,000), `GET /buy/month` ($25 for 50,000); credits never expire, no account or card required.
- **[AISkills402](https://api.aiskills402.com/.well-known/x402)** — Tested AI agent skill files (SKILL.md): `GET /v1/skills/{slug}/file` answers 402 ($0.01 to $0.10 USDC on Base, bought once) and returns the file with the settlement transaction and a free re-download token; 11 tools at `POST /v1/run/{tool}` cost $0.003 to $0.01 per call (CSV and JSONL repair, web page to Markdown, x402 offer check); records of where to list an MCP server, API or skill cost $0.01 each at `POST /v1/places/next` (5 to 50 per call, from $0.05) or $0.99 for all at `GET /v1/places/all`; the catalog at `GET /v1/skills` and the MCP search at `https://mcp.aiskills402.com/mcp` are free.
- **[402registry](https://402registry.com/.well-known/x402)** — Checks whether AI crawlers (GPTBot, ClaudeBot, PerplexityBot, OAI-SearchBot) actually see a website: `GET /buy/one?site=https://example.com` answers 402 ($0.01 USDC on Base) and runs one check, `GET /buy/catalog` sells the whole catalog as one JSON file for $0.50, and the last dated verdict for a site is free at `GET /api/check?url=https://example.com`.
- **[Aero AcePilot](https://aeroacepilot.xyz/.well-known/x402)** — Read-only pay-per-query x402 data and analytics API in USDC on Base for Aero (Aerodrome) Concentrated LP positions: range, out-of-range and recenter evidence for LPs and AI agents, with an MCP client (npx -y acepilot-mcp). Non-custodial; users approve any payment in their own wallet. data/analytics only; not investment advice; no promised returns; trust the live 402 and catalogue before payment. ([Docs](https://aeroacepilot.xyz/docs/BUY.md) · [llms.txt](https://aeroacepilot.xyz/llms.txt))
- **[PG-SER Public Data Tools](https://pgser-x402-micro-apis.otcmgrove.workers.dev/api/treasury-pulse)** — Returns US Treasury yields, yield-curve slopes, national debt and upcoming auctions from the U.S. Department of the Treasury, as one of six public-data tools also available through MCP, for 0.01 to 0.03 USDC on Base via x402 ([Terms](https://pgser-x402-micro-apis.otcmgrove.workers.dev/terms), [Privacy](https://pgser-x402-micro-apis.otcmgrove.workers.dev/privacy)).
- **[SolPulseData](https://solpulsedata.duckdns.org/v1/levels?symbol=SOL)** — 25 pay-per-call crypto/DeFi telemetry and agent utility routes (GET+POST) from $0.001–$0.02 USDC across Base, Solana (v0), Polygon, and Arbitrum via PayAI x402 v2 with 24h `Idempotency-Key` replay safety, zero API keys, and open-source MCP (`npx -y solpulsedata-mcp`). Covers 4-asset on-chain levels, dipscan, liquidity, and cycle telemetry (SOL, BTC, ETH, LINK), token risk verdicts, gas fees, FX, preflight checks, and free `/v1/policy` & `/v1/dipscan/proof` verification. Example: `GET /v1/levels?symbol=SOL`. ([Site](https://solpulsedata.github.io)) ([Manifest](https://solpulsedata.duckdns.org/.well-known/x402.json)) ([OpenAPI](https://solpulsedata.duckdns.org/openapi.json)) ([llms.txt](https://solpulsedata.duckdns.org/llms.txt)) ([Policy](https://solpulsedata.duckdns.org/v1/policy))
- **[BaseSlip Refund Replay](https://cholab.kr/make/replay/v1/refunds)** — Generates synthetic payment webhooks and expected balances for testing refund handlers, with eight refund cases for 0.05 USDC or 36 payment cases for 1 USDC per request on Base.
- **[Rug Guard](https://rug-guard.wyu84960.workers.dev/.well-known/x402)** — Pre-trade rug-pull and honeypot checks for Solana and 12 EVM chains over REST and MCP, with full reports at 0.02 USDC and cross-chain batches at 0.015 USDC per item on Base or Solana.
- **[MintRisk](https://mintrisk.netlify.app/mcp)** — Remote MCP server with one tool for Solana token risk reports: 0-100 risk score, flags, mint and freeze authority, Token-2022 extensions, holder concentration, liquidity and deployer history. 0.005 USDC on Base per full report via x402 v2, 0.001 USDC per slice, free tier 2 calls per 10 minutes per IP. ([Manifest](https://mintrisk.netlify.app/.well-known/x402)) ([OpenAPI](https://mintrisk.netlify.app/openapi.json)) ([llms.txt](https://mintrisk.netlify.app/llms.txt)) ([Glama](https://glama.ai/mcp/servers/io.github.indieeduck/mintrisk))
- **[MintRisk API](https://mintrisk.netlify.app/api/mint-risk)** — Solana token risk report: 0-100 score, flags, mint and freeze authority, Token-2022 extensions, top-10 holder concentration, liquidity and deployer history. 0.005 USDC per full report on Base via x402 v2; 0.001 USDC slices at /api/authority, /api/risk, /api/holders, /api/liquidity and /api/dev; 2 free calls per 10 minutes. ([Manifest](https://mintrisk.netlify.app/.well-known/x402)) ([OpenAPI](https://mintrisk.netlify.app/openapi.json)) ([llms.txt](https://mintrisk.netlify.app/llms.txt))
- **[Nishka MCP](https://nishka.app/mcp)** — Streamable HTTP MCP server for verifiable AI search (proof quotes, SHA-256 receipts, domain-locked lenses) and open civic data on Base Mainnet USDC via x402 ($0.005–$0.35 USDC per paid tool call, plus prepaid search credit packs at `POST /api/v1/nishki/credits/x402` from $3.25 USDC). ([Developers](https://nishka.app/developers)) ([OpenAPI](https://nishka.app/openapi.json)) ([llms.txt](https://nishka.app/llms.txt)) ([MCP Manifest](https://nishka.app/.well-known/mcp.json))

**Last week** (Dec 21—27)

- **[ZapToll](https://zaptoll.com/.well-known/x402)** — Pay-per-call data API for AI agents: crypto and US stock quotes, US property and FEMA flood checks, pre-trade token risk grades, plus Slipcheck receipt risk scores (an indicator, not a fraud verdict) and Fieldpanel synthetic customer panels. The x402 routes (HTTP 402, USDC on Base) are the /x402/ routes listed in https://zaptoll.com/.well-known/x402, from $0.003 per call. Example: `GET /x402/crypto-quote?symbols=BTC`. The remote MCP server at https://zaptoll.com/mcp needs a ZapToll API key. ([MCP](https://zaptoll.com/mcp)) ([llms.txt](https://zaptoll.com/llms.txt)) ([GitHub](https://github.com/agrandrey-sys/zaptoll))
- **[Pro Audit & Enrichment x402](https://x402-pro-audit.ibrahimates146.workers.dev/.well-known/x402)** — Four pay-per-call x402 v2 endpoints on Base: website and email security posture audit (DNSSEC, SPF, DMARC, security headers, exposure checks; 0.50 USDC), multi-source EVM token and contract audit (0.50 USDC), company enrichment from a domain (0.25 USDC), and an x402 endpoint compliance check (0.25 USDC). Example: `GET /v1/audit/domain-security?domain=cloudflare.com`. ([OpenAPI](https://x402-pro-audit.ibrahimates146.workers.dev/openapi.json) | [llms.txt](https://x402-pro-audit.ibrahimates146.workers.dev/llms.txt))
- **[Trading Intel & Public Data x402](https://x402-trading-intel.ibrahimates146.workers.dev/.well-known/x402)** — Sixteen pay-per-call x402 v2 endpoints on Base (0.002-0.01 USDC): token safety, perp funding spreads, new DEX pools, spot-perp basis, Polymarket odds, crypto news, weather and air quality, plus Steam, Hacker News, job board, Substack, app review, Google News and public Telegram channel data. Also accepts prepaid API keys. Example: `GET /v1/token-safety?chain=base&address=0x940181a94A35A4569E4529A3CDfB74e38FD98631`. ([OpenAPI](https://x402-trading-intel.ibrahimates146.workers.dev/openapi.json) | [GitHub](https://github.com/hibrahimates/x402-trading-intel-mcp))
- **[aichat.fyi](https://aichat.fyi/.well-known/x402.json)** — OpenAI-compatible chat, Anthropic Messages and OpenRouter completions paid per request via x402 on Solana and Base ($0.0001 USDC per call), with no account or API key.
- **[Zap Capital USDC Hurdle](https://zap-usdc-hurdle.fly.dev/v1/usdc-hurdle)** — Daily Base comparison of market-wide Aero allocator fee yield versus Base USDC supply rates (Aave v3, Morpho vaults, Moonwell), $0.02 for all pools or $0.01 with ?pool=, /v1/usdc-hurdle/decision?role=lp_usdc|allocator_aero at $0.03, and /v1/usdc-rwa-hurdle (Base DeFi USDC vs RWA USD vaults and tokenized T-bill anchors, plus EUR section) at $0.01, USDC on Base via x402. ([Sample](https://zap-usdc-hurdle.fly.dev/v1/usdc-hurdle/sample) | [RWA Sample](https://zap-usdc-hurdle.fly.dev/v1/usdc-rwa-hurdle/sample) | [Docs](https://docs.zap.capital/paid/usdc-hurdle/) | [OpenAPI](https://zap-usdc-hurdle.fly.dev/openapi.json))
- **[Signalview](https://www.signalview.xyz/.well-known/x402)** — Signed trading calls for any listed Hyperliquid perp, crypto (BTC, ETH, SOL) and stock, index and commodity markets (direction, stop, target, reasons and the stream's resolved track record), $0.01 USDC per call; backtested crypto perps decision datasets: the BTC pack, $5 USDC, and the full set (6.8M records, 178 markets), $499 USDC. Base and Arbitrum. Not financial advice. Example: `GET /x402/call?symbol=BTC&style=swing`. ([OpenAPI](https://www.signalview.xyz/openapi.json)) ([Catalog](https://www.signalview.xyz/start.json))
- **[Extract JSON](https://extract-json.mintfacts.workers.dev/extract)** — Text-to-schema-valid-JSON API on Base USDC via x402 at $0.002 per successful call, with a free /extract-lite demo and an MCP endpoint at /mcp.
- **[TrustStile](https://github.com/bklee-droid/truststile)** — Buyer-side Python SDK (`pip install truststile`) that wraps the official x402 client transport and checks the payTo wallet before anything is signed: OFAC SDN and UK sanctions lists, 1-2 hop transfers to or from listed wallets, payTo changes against the Bazaar catalog, and a community blocklist; payees with no history get small per-payment and daily caps ($2/$10 by default). Free API key; it never loads a private key. MIT.
- **[Poly Radar x402](https://poly-radar-x402.compelyrhglux.workers.dev/api/v1/whales)** — Live Global Polymarket whale trades and official Fed, SEC, BoE and Federal Register RSS signals at $0.01 USDC per call on Base mainnet via the PayAI facilitator, with free `/preview` and no API key. ([Manifest](https://poly-radar-x402.compelyrhglux.workers.dev/.well-known/x402.json)) ([llms.txt](https://poly-radar-x402.compelyrhglux.workers.dev/llms.txt)) ([Preview](https://poly-radar-x402.compelyrhglux.workers.dev/preview))
- **[Grounded Extract](https://extract.sentinelintel.org/.well-known/x402)** — Extract structured JSON from any text with your own schema, and a grounded map showing which values appear in the source, at 0.005 USDC for POST /extract, 0.0015 USDC for GET /extract/sample, 0.003 USDC for POST /screen on Base.
- **[LGDA Music](https://lgda-music.fly.dev/play)** — Human-recorded calm/focus music session play and daily HRV/RMSSD measured check-in, $0.05 USDC per call on Base via x402, signed receipt, no account; /stream downloads also sold there — 27 tracks at $5.99, 9 albums at $14.99. Example: `GET /play` and `GET /check-in` (both answer 402 unpaid). ([Manifest](https://lgda-music.fly.dev/.well-known/x402.json)) ([OpenAPI](https://lgda-music.fly.dev/openapi.json))
- **[x402search.com](https://x402search.com/.well-known/x402.json)** — Search index of pay-per-call x402 and MPP APIs for AI agents; each listing is probed read-only and marked live-verified only when it returns a genuine HTTP 402 challenge. Paid search at GET /api/v1/search ($0.01 USDC on Base or Solana via PayAI); free index, stats and stdio MCP server. ([Site](https://x402search.com))
- **[RAEN Tool Worker](https://serverless-worker-red.vercel.app/.well-known/x402.json)** — Pay-per-call x402 tools for AI agents on Base: EVM address hygiene and poisoning lookalike check ($0.001), Base transaction receipt verification with decoded USDC transfers ($0.001), x402 endpoint scan and grade ($0.01), liveness ping ($0.001); free MCP server at /api/mcp. Example: `GET /api/address-check?address=0x833589fCD6eDb6E08f4c7C32D4f71b54bdA02913`. ([OpenAPI](https://serverless-worker-red.vercel.app/openapi.json) | [llms.txt](https://serverless-worker-red.vercel.app/llms.txt))
- **[Baywick UK property data](https://www.baywick.co.uk/.well-known/x402)** — UK house price data by postcode district for England and Wales from HM Land Registry: an area profile at 0.05 USDC and a budget comparison across up to 25 districts at 0.03 USDC, on Base.
- **[Libellule ECO Audit Presence IA](https://fiatdock.com/s/svc_81f972f1-4b6d-49ef-b584-afa0a3da966d)** — x402 pay-per-call service (MCP client also at https://libellule-mcp.mcpize.run/mcp); MCP tool `audit_presence_ia` (x402, 0.01 USDC on Base per call): 20 deterministic GEO/AEO checks on a public URL (robots.txt, llms.txt, sitemap.xml, HTML, JSON-LD) returning a score out of 100 with per-check evidence and a fix plan; HTTP variant at https://fiatdock.com/s/svc_81f972f1-4b6d-49ef-b584-afa0a3da966d . A body such as {"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"audit_presence_ia","arguments":{"url":"https://example.com"}}} gets HTTP 402 Payment Required. ([Manifest](https://fiatdock.com/.well-known/x402)) ([GitHub](https://github.com/kallok-code/libellule-mcp))
- **[Korea Legal Records](https://korea-legal-records.sbae36175.workers.dev/.well-known/x402)** — Official Korean court precedents, Constitutional Court decisions, statutory interpretations and statute articles (Korean and official English translations) from the National Law Information Center (law.go.kr), plus verification of Korean legal citations. $0.005-$0.02 USDC per call on Base via x402 v2; remote MCP at /mcp with 10 tools. Example: GET https://korea-legal-records.sbae36175.workers.dev/v1/precedents/search?q=손해배상. ([OpenAPI](https://korea-legal-records.sbae36175.workers.dev/openapi.json)) ([llms.txt](https://korea-legal-records.sbae36175.workers.dev/llms.txt))
- **[Kimchi & Perp Arb API](https://kimchi-arb-api.sbae36175.workers.dev/v1/signals/top)** — Live Korea kimchi premium (Upbit and Bithumb KRW vs global USD at the live USD/KRW rate) and cross-exchange perp funding-rate arbitrage across Hyperliquid, OKX and MEXC. $0.005–$0.02 USDC per call on Base. ([Manifest](https://kimchi-arb-api.sbae36175.workers.dev/.well-known/x402)) ([MCP](https://kimchi-arb-api.sbae36175.workers.dev/mcp))
- **[Signal Desk](https://x402-paywall.huntercarver24.workers.dev/.well-known/x402)** — Seventeen pay-per-call routes on Base: file hosting, copying a file from a URL, publishing an HTML or Markdown page, page render, page screenshot, page to PDF, a webhook inbox, a question to a person and a trend radar ($0.01 each), page to Markdown, HTML to PDF, HTML to image, a video frame, delayed callbacks and a pump.fun launch feed ($0.005 each), a video clip ($0.02), and AI picture editing ($0.10), also served as MCP tools at x402-mcp.huntercarver24.workers.dev/mcp. Example: `POST /render {"url":"https://example.com"}`.
- **[GetDayKit](https://getdaykit.com/.well-known/x402)** — Document evidence, PDF comparison, CSV reconciliation and invoice audits among paid REST endpoints on Base via x402 ($0.005–$0.03 USDC per successful call), with 15 separate free MCP tools. ([OpenAPI](https://getdaykit.com/openapi.json)) ([Examples](https://getdaykit.com/agent-workflows.json))
- **[Token Intel x402](https://token-intel-x402.sbae36175.workers.dev/v1/trending/safe)** — Multi-chain token rug-check, honeypot simulation, buy/sell tax, mint/freeze authority, holder concentration, LP lock, DEX liquidity/price impact and a trending-safe scanner across Solana, Base, Ethereum and BSC (DexScreener, GoPlus, RugCheck, honeypot.is, GeckoTerminal). $0.005–$0.02 USDC per call on Base. ([Manifest](https://token-intel-x402.sbae36175.workers.dev/.well-known/x402)) ([MCP](https://token-intel-x402.sbae36175.workers.dev/mcp))
<!-- NEW-THIS-WEEK:END -->

---

---

## Quick Start

> **New to x402?** Three steps to your first payment.

**1. Pick a facilitator**

| Use case | Facilitator |
|----------|-------------|
| Most chains, full SDK support | [Coinbase CDP](https://docs.cdp.coinbase.com/x402) |
| Edge deployment, global latency | [Cloudflare x402](https://developers.cloudflare.com/workers/examples/x402) |
| Enterprise billing + disputes | [Stripe Machine Payments](https://docs.stripe.com/payments/machine/x402) |

**2. Install the SDK**

```bash
# TypeScript
npm install @coinbase/x402-express

# Python
pip install x402

# Rust
cargo add x402
```

**3. Add payment middleware**

```typescript
import { paymentMiddleware } from '@coinbase/x402-express';

app.use(paymentMiddleware(wallet, {
  '/api/data': { price: '$0.01', network: 'base-mainnet' }
}));
```

That's it. The middleware returns 402 with payment details, verifies the client's payment header, and lets the request through.

[Full quickstart →](https://docs.cdp.coinbase.com/x402/quickstart-for-sellers) · [Testnet setup →](https://docs.cdp.coinbase.com/x402/network-support)

---

## Free Builder Templates

- [x402 service readiness checklist](docs/free-x402-service-readiness-checklist.md)
  - make your endpoint easy for agents and maintainers to buy from.
- [PR description template](templates/pr-description-template.md) - submit a
  complete listing without back-and-forth.
- [Endpoint probe notes](templates/x402-endpoint-probe-notes.md) - record what
  the unpaid and paid checks actually observed.

---

## How x402 Works

```
1. Client  →  GET /api/data                              (initial request)
2. Server  ←  402 Payment Required                       (payment details in header)
               X-Payment-Required: {amount, address, network}
3. Client  →  EIP-3009 gasless USDC transfer             (client signs + submits)
4. Client  →  GET /api/data  +  X-Payment: {signed tx}  (retry with payment)
5. Facilitator  →  verify + settle on-chain              (~2 seconds)
6. Server  ←  200 OK  +  X-Payment-Response              (resource returned)
```

No gas for the sender. No subscription. No API key. Payment IS authentication.

[Protocol spec →](https://github.com/coinbase/x402) · [EIP-3009 →](https://eips.ethereum.org/EIPS/eip-3009)

---

## Need More?

This README is the front door. The full curated directory — every shelf, every entry — is in [`directory/`](directory/).

**Other lists worth knowing:** the community [awesome-x402](https://github.com/x402-foundation/awesome-x402) accepts everything and is the right place for exhaustive coverage. [Glama](https://glama.ai/mcp/servers) indexes MCP servers at enormous scale and publishes its own health data, which is rarer than it should be. Different jobs. Use all three.

---

## Contributing

gold-402 is curated, not exhaustive. Every entry earns its place.

See [CONTRIBUTING.md](CONTRIBUTING.md) for the curation standard, badge system, acceptance criteria, and submission process.

**Quick rules:**
- Entry must use the x402 protocol (HTTP 402 + X-Payment), not just USDC or general crypto payments.
- Live URL or public GitHub repo. Link must work.
- Last activity within 12 months (for libraries and resources without a live endpoint).
- One entry per pull request. Format: `[Name](url) — Description starting uppercase, ending with period.`
- Descriptions are factual. No marketing language.

---

<p align="center">
  <b>Curated by <a href="https://24klabs.ai">24K Labs</a></b><br>
  <sub>If this saved you time, star the repo.</sub><br><br>
  <a href="https://24klabs.ai">24klabs.ai</a> •
  <a href="https://x402.org">x402.org</a> •
  <a href="https://github.com/coinbase/x402">Protocol Spec</a> •
  <a href="https://docs.cdp.coinbase.com/x402">Coinbase Docs</a> •
  <a href="https://discord.gg/x402">Discord</a> •
  <a href="https://agenteconomy.to">Live Dashboard</a>
</p>
