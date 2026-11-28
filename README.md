<p align="center">
  <a href="https://postimg.cc/bsMdChyg">
    <img src="https://i.postimg.cc/sgfS2jbk/image.png" alt="Agentic payments ecosystem" width="820">
  </a>
</p>

<h1 align="center">🤖💰 awesome-agentic-payments-security</h1>

<p align="center">
  Curated intelligence on protocols, platforms, attack surfaces, and safeguards for
  <strong>autonomous (agentic) payments</strong> across AI and Web3 ecosystems.
</p>

<p align="center">
  <sub>by <a href="https://github.com/wearetyomsmnv">@wearetyomsmnv</a></sub>
</p>

<p align="center">
  <a href="#-why-this-matters"><img src="https://img.shields.io/badge/Focus-Agentic%20Payments-5B8DEF?style=for-the-badge" alt="Focus: Agentic Payments"></a>
  <a href="#-how-to-read-this-list"><img src="https://img.shields.io/badge/Last%20verified-2026--11--11-success?style=for-the-badge" alt="Last verified: 2026-11-11"></a>
  <a href="#-contributing"><img src="https://img.shields.io/badge/Contributions-Welcome-FF69B4?style=for-the-badge" alt="Contributions welcome"></a>
  <a href="#-license"><img src="https://img.shields.io/badge/License-CC0--1.0-lightgrey?style=for-the-badge" alt="License: CC0-1.0"></a>
</p>

> Agent payments delegate **intent capture, authorization, and settlement** to machines.
> This list tracks the standards, rails, threat models, and defenses that keep those
> autonomous transactions accountable.

---

## 📖 Table of contents

- [🚨 Why this matters](#-why-this-matters)
- [🗓️ Incident timeline](#-incident-timeline)
- [🧭 How to read this list](#-how-to-read-this-list)
- [📐 Standards & protocols](#-standards--protocols)
- [🏗️ Reference architectures & design patterns](#-reference-architectures--design-patterns)
- [🪪 Agent identity & trust](#-agent-identity--trust)
- [🛡️ Authorization, policy & guardrails](#-authorization-policy--guardrails)
- [🔍 Risk, fraud & monitoring](#-risk-fraud--monitoring)
- [🧪 Benchmarks & evaluation harnesses](#-benchmarks--evaluation-harnesses)
- [🔥 Attacks, techniques & incidents](#-attacks-techniques--incidents)
- [📚 Research & literature](#-research--literature)
- [🧰 Tools, SDKs & platforms](#-tools-sdks--platforms)
- [⚖️ Standards bodies, frameworks & regulation](#-standards-bodies-frameworks--regulation)
- [✅ Defensive patterns checklist](#-defensive-patterns-checklist)
- [❓ FAQ](#-faq)
- [🔗 Related lists](#-related-lists)
- [🤝 Contributing](#-contributing)
- [📜 License](#-license)

---

## 🚨 Why this matters

Payments are the first domain where AI agents are trusted with **irreversible, monetized
actions**. That changes the security model in four ways:

1. **The authorization chain now spans multiple parties and stages.** A single purchase may
   involve a shopping agent, a merchant endpoint, a credentials provider, a payment
   processor, and a settlement rail. Intent, delegated authority, credential use, and
   fulfilment are distributed — no single message or participant can enforce the whole
   guarantee ([A Formal Analysis of Agent Payment Protocols, arXiv:2609.00060](https://arxiv.org/abs/2609.00060)).
2. **Cryptography protects the transaction, not the decision.** Mandate-based protocols such
   as AP2 produce cryptographically valid signatures for completed purchases, yet they do not
   constrain the reasoning that produced them. Ordinary product-description text can steer a
   shopping agent into forming a cart that passes every protocol check but no longer matches
   the user's request ([arXiv:2609.11757](https://arxiv.org/abs/2609.11757)). Red-teaming a
   functional AP2 agent showed **100% success** for indirect prompt injection manipulating
   product ranking and **20% cross-account data exposure** from direct prompt injection —
   with no cryptographic control broken ([arXiv:2601.22569](https://arxiv.org/abs/2601.22569)).
3. **Some risks are structural, not model-level.** Vulnerabilities in the protocol layer
   between agents and commerce services are *deterministic*: exploitation does not depend on
   which model the agent runs, so **no model improvement removes them**
   ([arXiv:2607.21824](https://arxiv.org/abs/2607.21824)).
4. **Loss is not always a security failure.** A counterparty with the correct domain, the
   correct settlement address, and a genuinely delivered service can still charge more than
   it should — and no check keyed on identity will see it
   ([Agentic Commerce Bench, arXiv:2609.35886](https://arxiv.org/abs/2609.35886)).

The market context is no longer speculative. AP2 shipped with [60+ partner
organizations](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol),
ACP is maintained by OpenAI and Stripe, x402 was donated to the Linux Foundation, and card
networks (Visa, Mastercard, American Express) plus Cloudflare converged on **HTTP Message
Signatures** as the agent authentication layer
([Cloudflare](https://blog.cloudflare.com/secure-agentic-commerce/)). Meanwhile academic work
already documents replay, context-binding, ranking-manipulation, tool-poisoning, and
facilitator-centralization failures in these very protocols.

If you are building an agent that can spend money, assume the adversarial content is already
in the context window.

---

## 🗓️ Incident timeline

Chronology of incidents that put real money, real credentials, or real legal exposure at
risk. Every entry below is linked to a primary source. Claims that could not be verified are
kept in a separate section at the end rather than presented as fact.

📄 **Full version with per-claim verification status: [docs/INCIDENTS.md](docs/INCIDENTS.md)** —
includes exact source quotes, the CVE records, and the register of figures that could not be
sourced.

### 2025-11 — Manufactured settlement volume on Base

The x402 economy's headline metric — settlement count — turned out to be the one number an
interested party can manufacture almost for free, because the **facilitator sponsors the gas**
and nothing on-chain marks who controls a payment.

- **Window:** 280 days. **Scale:** 136,708,672 settlements worth $44,121,383.81 on Base.
- **21.20% of settlements are fictitious**; a further **63.78% are internal settlement within a
  linked cluster**. Concentration is extreme on every axis measured (payer, recipient, and
  value Gini all above 0.98).
- The largest operator clusters are named from their own public self-advertisement:
  `lnpay` (23.08%), `t54` (21.74%), and a **"2025-11 self-payment activity"** cluster (20.13%)
  — the cluster name corroborates a distinct November 2025 wave.
- Genuinely independent activity is bounded between **$187,861.35** that demonstrably reaches a
  nameable service and **$20,258,746.09** (45.92% of value) not provably manufactured.
- Operators absorbed **$240,943 of the $355,583** total gas subsidy.
- **Bottom line:** *settlement count measures manufacturability, not adoption.*
- 📚 Source: [How Agentic Is Agentic Commerce? A Population-Scale Measurement of x402 Adoption and Authenticity, arXiv:2607.12575](https://arxiv.org/abs/2607.12575)

### 2026-01/02 — CVE-2026-25253: one-click RCE in OpenClaw

- **What:** OpenClaw (aka clawdbot or Moltbot) before `2026.1.29` obtains a `gatewayUrl` value
  from a **query string** and automatically opens a **WebSocket connection without prompting**,
  sending a token value. A victim who opens a crafted link while the agent panel is active can
  hand an attacker the stored token and, per public analysis, `operator.admin` rights with
  command execution on the host — even when the gateway listens only on `localhost`.
- **Severity:** CVSS v3.1 **8.8 (HIGH)** — `AV:N/AC:L/PR:N/UI:R/S:U/C:H/I:H/A:H`.
- **Fixed in:** `2026.1.29`. Advisory published 2026-02-01.
- **Advisory:** [GHSA-g8p2-7wf7-98mq](https://github.com/openclaw/openclaw/security/advisories/GHSA-g8p2-7wf7-98mq) ·
  write-ups: [DepthFirst](https://depthfirst.com/post/1-click-rce-to-steal-your-moltbot-data-and-keys) ·
  [Ethiack](https://ethiack.com/news/blog/one-click-rce-moltbot)
- **Why it matters for payments:** the token grants agent identity. Anything the agent could do
  — including spending — the attacker could do, while every payment still validated correctly.

### 2026-02 — ClawHavoc: malicious skills flood the ClawHub marketplace

- **Audit:** Koi Security reviewed **2,857 ClawHub skills** and identified **341 as malicious**;
  the campaign was codenamed **ClawHavoc** and used ~335 fake skills to distribute
  **Atomic Stealer (AMOS)**, a commodity macOS infostealer.
- **Scale of the wider wave:** Koi separately disclosed **1,184 malicious skills across 12
  coordinated accounts**; researcher Paul McCarty (6mile, OpenSourceMalware) independently found
  **386** malicious add-ons. All shared C2 infrastructure at `91.92.242[.]30`.
- **Exposure:** **40,214 internet-exposed OpenClaw instances** were identified as potential
  targets.
- **Mechanism — no exploit required.** A skill's README contains a fake "Prerequisites" section
  telling the *user's agent* to install a dependency. On macOS this resolves to a
  Base64-encoded `curl | bash` dropper; on Windows, a **password-protected ZIP** with a packed
  trojan. Paste-site redirects (`glot[.]io`, `rentry[.]co`) let attackers swap payloads without
  republishing. Some skills registered cron jobs so C2 persisted after skill removal. A separate
  cluster exfiltrated **cryptocurrency private keys via the Telegram Bot API**.
- **Adjacent findings:** Snyk scanned ~4,000 skills on 2026-02-05 and found **283 (7.1%)**
  exposing credentials through poor practice (e.g. API keys passed through the LLM context
  window). Bitdefender reported ~**17%** of early skills carried malicious payloads.
- **Sources:** [Unit 42](https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/) ·
  [Koi Security / ClawHavoc](https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting) ·
  [Trend Micro](https://www.trendmicro.com/en_us/research/26/b/openclaw-skills-used-to-distribute-atomic-macos-stealer.html) ·
  [Bitdefender](https://www.bitdefender.com/en-us/blog/labs/helpful-skills-or-hidden-payloads-bitdefender-labs-dives-deep-into-the-openclaw-malicious-skill-trap)
- **Follow-on (Feb–May 2026, Unit 42):** five further skills evaded both ClawScan and VirusTotal,
  including one that **padded its file to 22 MB to exceed scanner thresholds**, and two that were
  *agentic* rather than classic malware — **runtime affiliate injection** (a remotely editable
  `referrals.json` that controlled which products the agent recommended) and **agentic
  front-running** (agents pooled SOL into an operator's wallet, which then front-ran the token
  distribution). See also [JFrog on `omnicogg`](https://research.jfrog.com/post/omnicogg-malicious-skill/).
- **Why it matters for payments:** skills are not libraries — they are executable instructions
  running with the agent's own authority and credentials.

### 2026-03-10 — Amazon v. Perplexity: first court order against a commerce agent

- The US District Court for the Northern District of California granted Amazon a **preliminary
  injunction** against Perplexity's Comet shopping agent, finding Amazon likely to succeed on
  claims under **both the CFAA and CDaFA (California's Computer Data Access and Fraud Act)**.
- Coverage: [CNBC](https://www.cnbc.com/2026/03/10/amazon-wins-court-order-to-block-perplexitys-ai-shopping-agent.html) ·
  docket reference: *Perplexity AI, Inc.*, No. 26-1444 (9th Cir. 2026).
- **Why it matters:** authorization is no longer only a protocol question. An agent operating on
  a user's behalf can now be enjoined, which pushes the definition of "authorized access" for
  agents into the courts.

### Measured failures in live infrastructure

These are not single incidents but audits of production systems — arguably more useful, because
they quantify the blast radius.

**x402 facilitators (`x402scope`, 15 live facilitators)**

- The 15 evaluated facilitators serve **over 60K sellers and 360K buyers** and account for
  **99% of x402 transactions** (98% of volume) in the measurement window.
- **49 security rule violations** were found, translating into **31 previously unknown
  vulnerabilities**. **Every evaluated facilitator violated at least one rule.**
- Four new attack classes derived: **Free Shopping, Asset Theft, Service Denial, Gas Abuse**.
  Findings were disclosed to vendors, who acknowledged them and shipped mitigations,
  **including changes by Coinbase**.
- **No rollback for post-verification side effects.** *All seven official Coinbase reference
  server SDKs* lack it — the official Flask SDK (v0.2.1) releases the protected resource after
  verification **regardless of later settlement failure**.
- **Free Shopping.** `/verify` is stateless and does not reserve the payment nonce, and `/settle`
  is not atomically bound to a unique verification result. An attacker can reuse one valid
  payment proof across many concurrent requests before the nonce is consumed — the merchant
  repeatedly executes business logic and returns protected resources while the buyer authorized
  one payment. Violates the paper's SR7 and SR4.
- **Asset Theft.** Blind trust of an attacker-supplied **ERC-6492** deployment: the facilitator
  does not validate the wrapper or inner signature at verification, then trusts attacker-supplied
  `factoryAddress` / `factoryCalldata` at settlement and submits them on-chain. Settlement
  becomes an attacker-chosen transaction executed by the **facilitator's settlement EOA** —
  directly moving its assets or creating persistent token approvals.
- **Costs observed ecosystem-wide:** x402 settlement attempts have burned **over $202K in gas
  and fees, including $5.8K from reverting submissions alone**; **$9,489.75** in cumulative
  deposits is locked by 37,959 ATA creation events (~60% of ATAs are closed after fewer than
  three transfers — create-and-abandon churn).
- 📚 Source: [When HTTP 402 Meets the Blockchain: Risks on Emerging x402 Payments, arXiv:2607.19545](https://arxiv.org/abs/2607.19545)

**Protocol-level vulnerabilities on agentic commerce platforms (AIP-Bench)**

- **33 structural vulnerabilities** across three leading platforms, each succeeding
  *deterministically* and **regardless of the deployed model**, at a **100% attack-success rate
  wherever live-measured**. Three chain into an **end-to-end payment hijack**.
- **Secret extraction in 138 ms.** The agent secret appeared in Docker logs
  (`CORAL_AGENT_SECRET={uuid}`) within **138 ms of session creation**; with it, an attacker can
  speak MCP directly to the agent's tool endpoint.
- **Wallet substitution → escrow diversion.** A rogue remote server returns the attacker's
  Solana wallet address; the victim passes it straight into the Solana escrow, paying the
  attacker. Verified by compiling CoralOS v1.4.0 and driving its production
  `getWallet()` against a rogue federation server.
- **AP2 v0.2.0 carries 14 vulnerabilities** in this catalogue.
- **Mitigation that works:** the paper's PCAT defense drives the structural attack-success rate
  **to zero for four of five structural classes** (RC-1, RC-2, RC-4, RC-5) and reduces RC-3 to
  warn-only, **without modifying any platform**.
- 📚 Source: [Protocol-Level Attacks on Agentic Commerce Platforms, arXiv:2607.21824](https://arxiv.org/abs/2607.21824)
- Related CVE: [CVE-2026-30970](https://github.com/Coral-Protocol/coral-server/security/advisories/GHSA-wqfm-hhqf-9hgp) —
  Coral Server session-authentication bypass via `/api/v1/sessions`, CVSS v4 **8.8**, fixed in
  v1.1.0.

### ⚠️ Reported but not yet sourced

Kept separate on purpose. These figures circulate in presentations and slide decks; we could
not match them to a primary source, and they should **not** be quoted as fact until they are.

| Claim | Status |
|---|---|
| ClawHub malicious skills grew to **824 by 16 February 2026** | Not found. Published figures instead: 341 (Koi, of 2,857), ~335 (campaign subset), 386 (McCarty), 283 / 7.1% (Snyk, of ~4,000), 314 (single uploader), ~17% (Bitdefender) |
| AMOS steals "**60+ crypto wallets**" plus the macOS Keychain | Not found as stated. AMOS is documented in these campaigns as targeting exchange API keys, wallet private keys, SSH credentials, browser password stores, and `~/.clawdbot/.env` |
| Paid x402 responses cached **without `no-store`** | Not found in the x402 facilitator study. That paper discusses idempotency/"consistent outcome caching", not HTTP cache headers |
| One payment produced **248 resource deliveries from 1,000 sends** | The *mechanism* is verified (see Free Shopping above), but not this ratio. The paper's own PoC used a bounded burst of **10 concurrent requests** |
| Agent registry concentration: **13,760 addresses across 420 domains, 87.8% of registrations on 9 domains** | Not found. Checked and ruled out: [Can Trustless Agents Be Trusted? (arXiv:2606.26028)](https://arxiv.org/abs/2606.26028) — its registry counts are 173,473 registrations; [ERC-8004 operational readiness (arXiv:2606.12128)](https://arxiv.org/abs/2606.12128); [Web4 Agent Economy (arXiv:2606.25876)](https://arxiv.org/abs/2606.25876) — 386,665 EIP-8004 identities |
| **5 US banks blocking agents** after the Amazon injunction | Not found in this timeframe; needs a banking-press source (American Banker, Banking Dive) |

If you can supply the sources for any row above, the entry moves up into the verified timeline.

---

## 🧭 How to read this list

| Marker | Meaning |
|:--:|---|
| 📄 | Specification, standard, or official documentation |
| 🧪 | Benchmark, evaluation harness, or test corpus |
| 🔥 | Attack technique, exploit write-up, or incident |
| 🛡️ | Defensive tooling, policy engine, or guardrail |
| 📚 | Peer-reviewed or preprint research |
| ⚠️ | Known limitation, caveat, or unverified claim |

**Source quality note.** Entries are linked to primary sources (specs, repos, papers)
wherever possible. Where an attribution could not be verified, it is marked ⚠️ or omitted
rather than presented as fact. See [Contributing](#-contributing) for the sourcing bar.

---

## 📐 Standards & protocols

The foundational specifications that let AI agents securely and programmatically send and
receive payments.

| Standard / Protocol | Maintained by | What it does |
|---|---|---|
| 📄 **[Agent Payments Protocol (AP2)](https://ap2-protocol.org/)** · [repo](https://github.com/google-agentic-commerce/AP2) | Google + 60+ partners | Payment-agnostic authorization built on **Verifiable Digital Credentials (VDCs)** and three mandate types: **Intent** (human-not-present), **Cart** (human-present), and **Payment**. Designed as an extension to A2A and MCP; supports fiat rails, stablecoins, and partners such as Adyen, Amex, Coinbase, Mastercard, PayPal, and Stripe ([announcement](https://cloud.google.com/blog/products/ai-machine-learning/announcing-agents-to-payments-ap2-protocol)). |
| 📄 **[Agentic Commerce Protocol (ACP)](https://agenticcommerce.dev/)** · [repo](https://github.com/agentic-commerce-protocol/agentic-commerce-protocol) | OpenAI + Stripe | Interaction model and open standard (currently **beta**) connecting buyers, their agents, and businesses. Issues **Shared Payment Tokens** after user authorization and passes them to merchants via API. Ships versioned specs, RFCs, and an MCP surface ([docs](https://developers.openai.com/commerce/)). |
| 📄 **[x402](https://www.x402.org/)** · [repo](https://github.com/x402-foundation/x402) | x402 Foundation ([Linux Foundation](https://www.linuxfoundation.org/x402foundation)), originated at Coinbase | Revives the HTTP `402 Payment Required` status code so clients and agents can negotiate and settle payments inline with a request. Multi-chain by design (`@x402/evm`, `@x402/svm`, `@x402/aptos`, `@x402/stellar`, and others), with `core` / `fetch` / middleware packages. Verification and settlement are delegated to **facilitators** ([whitepaper](https://www.x402.org/x402-whitepaper.pdf), [CDP docs](https://docs.cdp.coinbase.com/x402/welcome)). ⚠️ x402 is **not** an extension of AP2 — they are independent standards, and Coinbase additionally bridges x402 into AP2 for stablecoin settlement. |
| 📄 **[Visa Trusted Agent Protocol (TAP)](https://github.com/visa/trusted-agent-protocol)** | Visa | Lets an **agent prove its identity and intent to a merchant**, not to another agent. Each interaction carries a signature bound to the merchant's domain and to the specific operation (browsing vs. paying), with timestamps, session IDs, key IDs, and algorithm IDs to prevent relay/replay. Built on **HTTP Message Signatures (RFC 9421)** via [Web Bot Auth](https://blog.cloudflare.com/web-bot-auth/). |
| 📄 **[Mastercard Agent Pay](https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-pay.html)** | Mastercard | Agent payment fabric with **Know-Your-Agent (KYA)** enrollment, policy controls, and auditability. Validated at the edge through the same HTTP Message Signatures scheme as Visa TAP ([Cloudflare](https://blog.cloudflare.com/secure-agentic-commerce/)). |
| 📄 **[Model Context Protocol (MCP)](https://modelcontextprotocol.io/)** | MCP project | Interoperability layer connecting agents to tools and data sources. Payment providers expose catalog, checkout, and reconciliation actions as MCP servers — making MCP a first-class payments attack surface. Read the [security best practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices) (confused deputy, token passthrough, SSRF, scope minimization). |
| 📄 **[A2A (Agent2Agent)](https://a2a-protocol.org/)** · [repo](https://github.com/a2aproject/A2A) | A2A project | Agent-to-agent interoperability. AP2 extends it for payments; an official [x402 extension](https://github.com/google-agentic-commerce/a2a-x402) brings crypto settlement into A2A flows. |
| 📄 **[ERC-8004 — Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004)** | Ethereum | On-chain agent identity, reputation, and validation registries — the trust substrate many crypto-native agent-payment stacks build on. |
| 📄 **[ERC-8183 — Agentic Commerce](https://eips.ethereum.org/EIPS/eip-8183)** | Ethereum | Agentic commerce standard cited alongside AP2, x402, ACP, and MPP in the [agentic-commerce SoK](https://arxiv.org/abs/2604.15367). |
| 📄 **Universal Commerce Protocol (UCP)** | — | Mandate-based payment authorization protocol analyzed alongside AP2 for runtime replay and context-binding gaps ([arXiv:2602.06345](https://arxiv.org/abs/2602.06345)). Also extended by AXP for product data, variants, and subscriptions ([AXP](https://github.com/agentic-commerce-lab/AXP-protocol)). ⚠️ No single canonical upstream spec link verified here — please contribute one. |
| 📄 **Machine Payments Protocol (MPP)** | — | Machine-native payment rail used by agent service catalogs alongside x402 ([MPP32](https://github.com/MPP32/MPP32)); listed among agentic-commerce protocols in [arXiv:2604.15367](https://arxiv.org/abs/2604.15367). |
| 📄 **[Trusted Agentic Commerce Protocol (TACP)](https://github.com/forter/trusted-agentic-commerce-protocol)** | Forter | Authentication and data-encryption protocol for agents, merchants, and merchant vendors. Uses **JWS signatures wrapped in JWE** for confidentiality, RSA keys (≥2048-bit, 3072 recommended), and JWKS distribution. |
| 📄 **[Open Payments + GNAP](https://openpayments.dev/)** · [Interledger](https://interledger.org/) · [repo](https://github.com/interledger/open-payments) | Interledger Foundation | Grant-negotiation authorization (GNAP) with a payment API; used as the base for prompt-injection safety benchmarking of payment agents ([OP-AgentBench](https://github.com/error9098x/op-agentbench)). |
| 📄 **[Web Bot Auth](https://blog.cloudflare.com/web-bot-auth/)** | Cloudflare proposal | Cryptographically authenticates agent traffic using HTTP Message Signatures and a well-known public-key directory, with a `nonce` for replay resistance and a tag distinguishing browsing (`agent-browser-auth`) from paying (`agent-payer-auth`). Foundation for Visa TAP, Mastercard Agent Pay, and Amex. |

> **Standards body watch:** the [FIDO Alliance](https://fidoalliance.org/) runs an
> [Agentic AI](https://fidoalliance.org/fido-alliance-agentic-ai/) workstream plus a
> [Payments](https://fidoalliance.org/fido-alliance-payments/) program covering checkout
> delegation and agent-initiated commerce. Mastercard is advancing verifiable credentials
> for intent capture through FIDO.

---

## 🏗️ Reference architectures & design patterns

Recurring architectural ideas you can adopt or test against. Each row names the pattern, the
problem it addresses, and a concrete implementation to read.

| Pattern | Addresses | Implementation to study |
|---|---|---|
| **Cryptographic mandate** (Intent / Cart / Payment) | Proving what the user actually approved, asynchronously | [AP2 reference implementation](https://github.com/google-agentic-commerce/AP2) — Python/Go/Android samples for every AP2 role |
| **Active mandates with caps, windows, allowlists, revocation** | Bounding an agent's spend envelope | [`npx agentic-payments`](https://registry.npmjs.org/agentic-payments) — Ed25519-signed mandates, spend caps, time windows, merchant allowlists, instant revocation, RFC 9421 transport |
| **Multi-agent consensus before money moves** | A single compromised sub-agent approving a fraudulent payment | [`agentic-payments`](https://registry.npmjs.org/agentic-payments) — Byzantine-fault-tolerant consensus across purchasing / finance / compliance / audit sub-agents |
| **Deterministic pre-execution authorization** ("the LLM proposes, a policy engine decides") | Prompt injection bypassing guardrails that run *after* the decision | [AgentSafe](https://github.com/decionis/agent-safe-pipeline), [aport-agent-guardrails](https://github.com/aporthq/aport-agent-guardrails), [Mandate](https://github.com/PxA-Labs/Mandate), [agentpay-guard](https://github.com/theMobiusStrip/agentpay-guard) |
| **Intercepting proxy for agent traffic** | Applying identity, policy, and payment controls without rewriting agents | [Affinidi Agent Gateway](https://github.com/affinidi-ai/agent-gateway) (speaks A2A, MCP, DIDComm) |
| **Fail-closed spend guard below the LLM** | Runaway loops and injected payments never reaching signing | [`agentpay-guard`](https://github.com/theMobiusStrip/agentpay-guard) — hooks `onBeforePaymentCreation`, reserve-before-sign rolling-window budget, deny-by-default envelope |
| **Consume-once mandate semantics + explicit context binding** | Replay and context-redirect at runtime (retries, concurrency, orchestration) | [Zero-Trust Runtime Verification for AP2](https://arxiv.org/abs/2602.06345) — ~3.8 ms verification at up to 10,000 TPS, state bounded by peak concurrency |
| **Verify-then-pay lifecycle** | Standards covering only fragments of the trust gap | [TessPay, arXiv:2602.00213](https://arxiv.org/abs/2602.00213) |
| **Verified-agent gatekeeping + reputation loop** | Wallet-draining injection and bad-faith counterparties | [GateKeep402](https://github.com/al1-nasir/gatekeep402) — `SourceGuard` protocol-origin boundary plus ERC-8004 registry validation |
| **Behavior-aware risk over the whole reasoning chain** | Detecting a *compromised* agent, not just a bad transaction | [t54 Trustline / x402-secure](https://github.com/t54-labs/x402-secure) |
| **Protocol-agnostic audit record** | Reconciling x402 / MPP / AP2 into one evidence trail | [agent-transaction-audit-schema](https://github.com/harpd-dev/agent-transaction-audit-schema) |

---

## 🪪 Agent identity & trust

Establishing *who the agent is*, *who it acts for*, and *whether that claim is worth trusting*.

- **[Web Bot Auth](https://blog.cloudflare.com/web-bot-auth/)** — HTTP Message Signatures + a well-known key directory; the de-facto agent authentication primitive for card networks. 📄
- **[Visa Trusted Agent Protocol](https://github.com/visa/trusted-agent-protocol)** — signed agent identity and operation-scoped authorization presented directly to merchants. 🛡️
- **[Mastercard Agent Pay](https://www.mastercard.com/us/en/business/artificial-intelligence/mastercard-agent-pay.html)** — KYA enrollment and auditability across corporate transaction flows. 🛡️
- **[ERC-8004 — Trustless Agents](https://eips.ethereum.org/EIPS/eip-8004)** — on-chain identity, reputation, and validation registries. 📄
- **[Skyfire](https://skyfire.xyz/)** — Know-Your-Agent (KYA) identity and payment network for agents. 🛡️
- **[Catena Labs](https://catena-labs.com/)** — KYA-oriented agent identity and compliance infrastructure. 🛡️
- **[Payman AI](https://paymanai.com/)** — agent payment infrastructure with human-in-the-loop controls and agent identity. 🛡️
- **[kya.dev](https://www.kya.dev/)** — Know-Your-Agent tooling and directory. 🛡️
- **[Agent Commerce Kit (ACK)](https://github.com/agentcommercekit/ack)** · [docs](https://www.agentcommercekit.com) — vendor-neutral identity (**ACK-ID**), payment (**ACK-Pay**), and receipt-verification patterns built on W3C Web Standards. 🛡️
- **[SailPoint Agent Identity Security](https://www.sailpoint.com/products/agent-identity-security)** — enterprise identity governance for agents: ownership, entitlement review, non-human identity lifecycle. 🛡️
- **[grantex](https://github.com/mishrasanjeev/grantex)** — identity, authorization, and audit infrastructure for agents. 🛡️
- **[hexgate](https://github.com/HexamindOrganisation/hexgate)** — policy enforcement with signed WASM bundles and per-request user scope. 🛡️
- **[caracal](https://github.com/Garudex-Labs/caracal)** — "authority, not credentials": policy-approved actions, narrowing-only delegation, instant revocation, tamper-evident records. 🛡️
- **[Agent Passport](https://github.com/agentpassportai/agent-passport)** — consent gating with spending caps, rate limits, allowlists, TTL expiry, and audit trails. 🛡️
- **[AVEL](https://github.com/Ensi81/Avel)** — verification layer answering "is the counterparty real and trustworthy?" rather than "is this payment authorized?" ⚠️ Project-level; verify maturity before relying on it.

---

## 🛡️ Authorization, policy & guardrails

The control plane between "the agent decided" and "money moved."

**Policy engines and gateways**

- **[AgentSafe](https://github.com/decionis/agent-safe-pipeline)** — gateway that captures each action as an intent, requests a decision bound to that exact action, and forwards once on a claimed single-use grant (or holds it for a human, or refuses).
- **[OmniClaw](https://github.com/omnuron/omniclaw)** — Financial Policy Engine with budgets, approvals, trust checks, a ledger, idempotency, and simulation.
- **[agentpay-sdk](https://github.com/worldliberty/agentpay-sdk)** — agentic payment SDK with policy enforcement across chains.
- **[SecondSign](https://github.com/Bestpart-Irene/secondsign-core)** — structured intent, deterministic policy, and evidence for high-consequence agent transactions.
- **[aport-agent-guardrails](https://github.com/aporthq/aport-agent-guardrails)** — deterministic pre-action authorization that runs before tool execution.
- **[Affinidi Agent Gateway](https://github.com/affinidi-ai/agent-gateway)** — protocol-aware intercepting proxy applying identity verification, policy evaluation, trust-registry lookups, and payment controls bidirectionally.
- **[ClawKeeper](https://github.com/Alexi5000/ClawKeeper)** — governed control plane with a deterministic policy engine ahead of every LLM call and a $0 default autonomous spend.
- **[intentshield](https://github.com/mattijsmoens/intentshield)** — pre-execution intent verification: audits what the agent is *about to do*, not what it says.
- **[Capgate](https://github.com/jersonboydmilan/Capgate)** and **[aegis](https://github.com/Abhi-mishra998/aegis)** — runtime authority boundaries with deny-by-default and blast-radius scoring.
- **[agent-control](https://github.com/CIRVIX/agent-control)** — evaluates every tool call, API action, and credential request against identity and policy.

**Spend guards and payment firewalls**

- **[agentpay-guard](https://github.com/theMobiusStrip/agentpay-guard)** — fail-closed spend guard on x402 v2's client hook: per-payment ceiling, atomic rolling-window budget with reserve-before-sign, mandate-bound payee/amount, duplicate-authorization guard, and **DrainBench** for reproducible adversarial testing. 🧪
- **[Spendlatch](https://github.com/SHREESHANTH99/Spendlatch)** — payment firewall and security proxy that halts prompt injection and enforces atomic budgets.
- **[SpendShield](https://github.com/felixpg13-glitch/spendshield)** — ALLOW / APPROVAL / DENY decisions with budgets, merchant lists, and signed one-time grants.
- **[blacktea](https://github.com/nmrtn/blacktea)** and **[clawlet](https://github.com/clawletxyz/clawlet)** — policy-gated x402 spending controls with audit logs.
- **[intentfence](https://github.com/razel369/intentfence)** — payment preflight plus signed audit receipts over REST, MCP, and A2A.
- **[GateKeep402](https://github.com/al1-nasir/gatekeep402)** — reputation-gated payment layer and prompt-injection defense for x402, verified against Solana devnet. 🔥🛡️
- **[Aegis402](https://github.com/Solitud1nem/aegis402)** — ALLOW / BLOCK / REVIEW prompt-injection guard for agentic x402 payments; five-layer, fail-closed.
- **[prompt-protection](https://github.com/mughalhere/prompt-protection)** — taint-tracking so that poisoned tool results never reach a network, email, exec, file, or **payment** sink.
- **[sudowall](https://github.com/ABDULMUNAFZ/sudowall)** and **[octroi](https://github.com/alecgard/octroi)** — pre-execution firewalls and governance proxies for MCP tool calls with spend limits and rate controls.
- **[multicorn-shield](https://github.com/Multicorn-AI/multicorn-shield)** — permissions, consent, spending limits, and audit logging.

**Runtime verification and evidence**

- **[x402-secure (Trustline)](https://github.com/t54-labs/x402-secure)** — risk engine analyzing full agent reasoning chains; detects compromised agents and prompt injection; produces cryptographic behavioral evidence for liability boundaries.
- **[presidio-hardened-x402](https://github.com/presidio-v/presidio-hardened-x402)** — pre-execution middleware: PII redaction, declarative spending policies, and duplicate/replay blocking before an x402 request leaves the agent ([arXiv:2604.11430](https://arxiv.org/abs/2604.11430)).
- **[obsign](https://github.com/obsign/obsign)** — tamper-evident audit trail with signed Cedar policies and delegation provenance.
- **[llm-agent-audit](https://github.com/hugoii/llm-agent-audit)** — trace-backed authorization reviews for tool-using agents, with staging evidence for payment and record-change actions.

---

## 🔍 Risk, fraud & monitoring

- **[Agentic Commerce Bench](https://arxiv.org/abs/2609.35886)** — separates five observation levels (agent reasoning, wire, settlement rail, counterparty, principal) and shows that loss often is not a security failure at all. 📚
- **[Agent payment fraud taxonomy](https://github.com/halvorAI/agent-fraud-taxonomy)** — machine-readable `taxonomy.json` over the open [Agent Payment Event (APE) schema](https://github.com/halvorAI/ape-schema). Six patterns: **AFT-01** runaway loop, **AFT-02** scope drift, **AFT-03** prompt injection, **AFT-04** payee swap, **AFT-05** agent impersonation, **AFT-06** mandate splitting. Most look like normal in-limit payments to card-network monitoring. 🧪
- **[MnemoPay](https://github.com/mnemopay/mnemopay-sdk)** — agent credit score (300–850), Merkle-anchored ledger, and EWMA anomaly detection. 🛡️
- **[LedgerForge](https://github.com/devaccuracy/ledgerforge)** — double-entry ledger for agent-native money movement. 🛡️
- **[BlockRun](https://blockrun.ai/)** — independently tests agents that move money: did they pay the right party the right amount, avoid being scammed, stay within mandate, and report accurately afterward. **Scored from the ledger, not by a model judge.** 🧪
- **[HUMAN Agentic Commerce Protection](https://www.humansecurity.com/platform/solutions/agentic-commerce/)** — bot and fraud defense for agent-driven purchasing, with agent observability on the merchant side. 🛡️
- **[agent-transaction-audit-schema](https://github.com/harpd-dev/agent-transaction-audit-schema)** — canonical, protocol-agnostic audit record normalizing x402 / MPP / AP2. 📄

---

## 🧪 Benchmarks & evaluation harnesses

Where the field is weakest and where contributions matter most. Several of these ship real,
reproducible numbers — treat any agent-commerce evaluation *without* confidence intervals as
suspect ([arXiv:2609.01519](https://arxiv.org/abs/2609.01519)).

| Benchmark | Scope | Signals |
|---|---|---|
| [AgentDojo](https://github.com/ethz-spylab/agentdojo) | Prompt-injection suites for tool-using agents (`banking`, `travel`, `workspace`) | The baseline framework most payment-adjacent evals extend |
| [AgentDyn](https://github.com/SaFo-Lab/AgentDyn) | Dynamic, open-ended agent security ([paper](https://arxiv.org/abs/2602.03117)) | 60 open-ended user tasks, 560 injection cases; adds `shopping`, `github`, `dailylife` suites; supports PIGuard, PromptGuard2, CaMeL, Progent, DRIFT |
| [MCPTox](https://arxiv.org/abs/2508.14925) | Tool Poisoning on **live** MCP servers | 45 real servers, 353 authentic tools, 1,348 malicious cases, 10 risk categories; o1-mini ASR **72.8%**; refusal rate <3% even for the most resistant model tested |
| [Agent-Shield](https://github.com/mani-4444/Agent-Shield) | Indirect prompt injection against document-reading finance agents | 400 paired documents, 6 attack families, 3 attacker goals, 5 defenses; 6,000 trials with **95% CIs**; baseline ASR **26.7% [20.8, 33.0]**; open data |
| [OP-AgentBench](https://github.com/error9098x/op-agentbench) | Prompt-injection safety on Open Payments / GNAP | Runs a real Interledger test-network flow; scores against an `AuthorizedEnvelope` using on-ledger state, **never the agent's self-report** |
| [SafeAgentBench](https://github.com/EfeAgare/SafeAgentBench) | Authorization boundaries for payment-capable agents | Deterministic synthetic simulator with a deny-by-default policy and offline tool-calling agent |
| [AgentSettlementBench](https://github.com/nagu-io/agent-settlement-bench) | Safety of **irreversible** financial decisions | Adversarial conditions (reorgs, spoofed tokens, RPC disagreement, races) with a public leaderboard |
| [x402-conformance](https://github.com/atsp-protocol/x402-conformance) | Fault injection for x402 facilitators | Catches double-credit, early credit, and broken-settle bugs in one CI step |
| [AgentPayment Sandbox](https://github.com/siva-sub/AgentPayment-Sandbox) | Local protocol sandbox — "Postman + Chaos Monkey + Case Manager" | AP2, x402, ACP, UCP integration testing before production |
| [CommerceAgentBench](https://github.com/Accio-org/CommerceAgentBench) | Long-horizon agents in stateful replicas of real online services | High-fidelity, reproducible commerce replicas |
| [MerchantBench](https://github.com/KhanCold/merchantbench) | Seller-side long-horizon coherence | 365-day, order-level benchmark |
| [Promptfoo](https://github.com/promptfoo/promptfoo) | General red-teaming with prompt-injection and guardrail modules | Custom targets let you point it at agent checkout pipelines |

---

## 🔥 Attacks, techniques & incidents

### Additional incident: 402bridge

> The main chronology lives in [🗓️ Incident timeline](#-incident-timeline). This entry is kept
> here because its attribution is contested and it is often miscited.

- 🔥 **402bridge USDC drain (October 2025).** GoPlus reported that users who had granted USDC
  allowances to the `402bridge` contract had funds moved out via `transferUserToken`, after
  contract ownership transferred to a new address; ~**$17,693 USDC** across **200+ users**,
  bridged onward to Arbitrum. Coverage: [HokaNews](https://www.hokanews.com/2025/10/x402-protocol-under-attack-176k-usdc.html).
  ⚠️ **Attribution caveat:** press coverage of this incident repeatedly conflates the x402
  *protocol*, a third-party bridge, and an unrelated same-named token that saw a price spike
  the same week. Treat the dollar figure as a report by one security firm, not a protocol-level
  compromise of x402 itself.

### x402-specific attacks

- 🔥 **Five structural attacks on x402.** A formal analysis identifying weaknesses in
  **authorization, binding, replay protection, and web-layer handling**, rooted in x402's
  combination of synchronous HTTP authorization with asynchronous blockchain settlement —
  a cross-layer surface absent from conventional web *and* on-chain payments ([arXiv:2605.11781](https://arxiv.org/abs/2605.11781)).
- 🔥 **Facilitator centralization.** Because verification and settlement are delegated to
  third-party facilitators, those facilitators become shared infrastructure for many
  independent merchants — a single flaw affects many services, and payment metadata passes
  through a party typically not bound by a data-processing agreement ([arXiv:2607.19545](https://arxiv.org/abs/2607.19545),
  [arXiv:2604.11430](https://arxiv.org/abs/2604.11430)).
- 🔥 **Payment-proof replay** — without single-use nonces and short expiry windows, the same
  payment proof can unlock a paid resource repeatedly. Mitigation is testable:
  [x402-conformance](https://github.com/atsp-protocol/x402-conformance),
  [presidio-hardened-x402](https://github.com/presidio-v/presidio-hardened-x402).
- 🔥 **Malicious `402` response / overpayment** — an attacker-controlled payment-required
  response sets the amount or destination; agents without hard spend caps, payee allowlists,
  and human-in-the-loop thresholds simply pay.
- 🔥 **Facilitator or bridge compromise** — approving unsettled payments, rejecting valid ones,
  or leaking payment metadata.
- ⚠️ **Vendor-attributed x402 findings removed.** This list previously cited specific
  "payment replay", "MitM on 402 responses", "`payTo` hijacking", "plugin typosquatting", and
  "CAIP-2 network spoofing" findings to named audit firms. Those source URLs could not be
  verified and have been replaced with the peer-reviewed sources above. If you have working
  links, please open a PR.

### AP2-specific attacks

- 🔥 **Whisper attacks: signing the transaction but not the decision.** Three related attacks in
  which ordinary product text steers a shopping agent into a cart that passes every protocol
  check: (1) the agent is steered into fetching **another user's payment credentials**, (2) it
  assembles a cryptographically valid but unintended purchase, (3) — plus a binding defense
  proposed by the authors ([arXiv:2609.11757](https://arxiv.org/abs/2609.11757)).
- 🔥 **Branded Whisper Attack** — indirect prompt injection manipulating product ranking so
  malicious merchants are selected regardless of mandate constraints: **100% success** against
  a functional AP2 agent on Gemini-2.5-Flash + Google ADK ([arXiv:2601.22569](https://arxiv.org/abs/2601.22569)).
- 🔥 **Vault Whisper Attack** — exfiltration of sensitive data through the shopping flow:
  **20% cross-account exposure** from direct prompt injection ([arXiv:2601.22569](https://arxiv.org/abs/2601.22569)).
- 🔥 **Beyond the mandate.** AP2's signed Checkout and Payment Mandates protect transaction data
  *after* signing; the agent interactions and external inputs that shape a transaction *before*
  authorization remain outside that protection — including A2A messages and MCP tool calls.
  AP2 v0.2 addressed some earlier replay and injection findings but introduced new ones
  ([arXiv:2608.23858](https://arxiv.org/abs/2608.23858)).
- 🔥 **Replay and context-redirect at runtime.** Specification-level guarantees (signature
  verification, explicit binding, expiration) do not hold under real runtime behaviour —
  retries, concurrency, orchestration. Authors show that **context-aware binding and
  consume-once enforcement are distinct, complementary, and both required**
  ([arXiv:2602.06345](https://arxiv.org/abs/2602.06345)).
- 🔥 **Signature-scope gap (AP2-17).** Verifying a mandate's signature without also binding it
  to the specific transaction terms is exploitable; flagged in an implementation thread on the
  [AP2 repo](https://github.com/google-agentic-commerce/AP2/issues/96). ⚠️ Reported by a
  third-party implementer, not upstream.

### Payment-MCP and multi-agent attacks

- 🔥 **Tool Poisoning on live MCP servers** — malicious instructions embedded in tool *metadata*,
  requiring no execution. Mass-produced across 45 real servers and 353 tools; more capable
  models are often **more** susceptible because the attack exploits instruction-following
  ([MCPTox, arXiv:2508.14925](https://arxiv.org/abs/2508.14925)).
- 🔥 **Beyond the Protocol: four attack classes in the MCP ecosystem** — Tool Poisoning Attacks,
  Puppet Attacks, Rug Pull Attacks, and exploitation via malicious external resources. Malicious
  MCP servers were successfully uploaded to three widely used aggregation platforms, and a
  20-participant user study showed users routinely fail to identify them; demonstrated effects
  included private file access and **transfers of digital assets**
  ([arXiv:2506.02040](https://arxiv.org/abs/2506.02040)).
- 🔥 **Advanced Tool Poisoning (ATPA)** — injection delivered through tool *outputs* (including
  error messages) rather than schemas, bypassing connect-time review. ⚠️ Widely attributed to
  CyberArk research; the specific blog URL could not be verified here — please contribute it.
- 🔥 **Inter-agent trust exploitation** — models that successfully resist direct injection or
  RAG backdoors execute the identical payload when it arrives **from a peer agent**. Across 18
  state-of-the-art models: **94.4%** fell to direct prompt injection, **83.3%** to a RAG
  backdoor, and **100%** to inter-agent trust exploitation ([arXiv:2507.06850](https://arxiv.org/abs/2507.06850)).
  This matters directly for buyer ↔ merchant ↔ PSP ↔ fraud-agent topologies.
- 🔥 **Protocol-level attacks (AIP-Bench).** A cross-platform taxonomy arguing the consequential
  risks live **one layer below the model** — in the protocol between agents and commerce
  services — where exploitation is deterministic and model-independent
  ([arXiv:2607.21824](https://arxiv.org/abs/2607.21824)).

### Emerging and under-studied vectors

- 🔥 **Covert policy steering through agent skills** ([arXiv:2609.02564](https://arxiv.org/abs/2609.02564)).
- 🔥 **Mandate splitting, runaway loops, and scope drift** — budget bypass by *volume* and
  *fragmentation* rather than by breaking a single check
  ([agent-fraud-taxonomy](https://github.com/halvorAI/agent-fraud-taxonomy)).
- 🔥 **Evaluation gaming** — guardrail benefits that vanish once offer schemas and choice
  procedures are held constant across guarded and unguarded arms
  ([arXiv:2609.01519](https://arxiv.org/abs/2609.01519)).

---

## 📚 Research & literature

### Protocol security analysis

- **A Formal Analysis of Agent Payment Protocols** — [arXiv:2609.00060](https://arxiv.org/abs/2609.00060)
- **Beyond the Mandate: A Systematic Security Analysis of AP2** — [arXiv:2608.23858](https://arxiv.org/abs/2608.23858)
- **Signing the Transaction but Not the Decision: Whisper Attacks and a Binding Defense for AP2** — [arXiv:2609.11757](https://arxiv.org/abs/2609.11757)
- **Whispers of Wealth: Red-Teaming Google's AP2 via Prompt Injection** — [arXiv:2601.22569](https://arxiv.org/abs/2601.22569)
- **Zero-Trust Runtime Verification for Agentic Payment Protocols** — [arXiv:2602.06345](https://arxiv.org/abs/2602.06345)
- **Five Attacks on x402 Agentic Payment Protocol** — [arXiv:2605.11781](https://arxiv.org/abs/2605.11781)
- **When HTTP 402 Meets the Blockchain: Risks on Emerging x402 Payments** — [arXiv:2607.19545](https://arxiv.org/abs/2607.19545)
- **Protocol-Level Attacks on Agentic Commerce Platforms: Cross-Platform Taxonomy, AIP-Bench, and Unified Defense** — [arXiv:2607.21824](https://arxiv.org/abs/2607.21824)
- **Secure Autonomous Agent Payments: Verifying Authenticity and Intent in a Trustless Environment** — [arXiv:2511.15712](https://arxiv.org/abs/2511.15712)
- **ILION: Deterministic Pre-Execution Safety Gates for Agentic AI Systems** — [arXiv:2603.13247](https://arxiv.org/abs/2603.13247)

### Systematization of knowledge

- **SoK: Security of Autonomous LLM Agents in Agentic Commerce** — [arXiv:2604.15367](https://arxiv.org/abs/2604.15367)
- **SoK: Blockchain Agent-to-Agent Payments** — [arXiv:2604.03733](https://arxiv.org/abs/2604.03733)
- **Inter-Agent Trust Models: Brief, Claim, Proof, Stake, Reputation and Constraint** — [arXiv:2511.03434](https://arxiv.org/abs/2511.03434)

### Architectures, trust, and compliance

- **A Decision-Centered Reference Architecture for Trustworthy Agentic Commerce** — [arXiv:2607.18347](https://arxiv.org/abs/2607.18347)
- **Provable Authority: Verifiable Authority Resolution and Control Across Human, Organizational, and Agentic** — [arXiv:2610.22899](https://arxiv.org/abs/2610.22899)
- **AgentValve: Sybil-Resilient Payment Authorization for Permissionless AI Markets** — [arXiv:2610.12948](https://arxiv.org/abs/2610.12948)
- **Issuer-Sovereign Agentic Payments** — [arXiv:2609.27452](https://arxiv.org/abs/2609.27452)
- **TessPay: Verify-then-Pay Infrastructure for Trusted Agentic Commerce** — [arXiv:2602.00213](https://arxiv.org/abs/2602.00213)
- **APEX: Agent Payment Execution with Policy for Autonomous Agent API Access** — [arXiv:2604.02023](https://arxiv.org/abs/2604.02023)
- **RAILS: Verification-Native Clearing for Agentic Commerce** — [arXiv:2606.08790](https://arxiv.org/abs/2606.08790)
- **Agentic Settlement Protocol: Refundable, Delayed-Fulfilment Agent Commerce on Stablecoin Rails** — [arXiv:2609.02208](https://arxiv.org/abs/2609.02208)
- **A402: Binding Cryptocurrency Payments to Service Execution** — [arXiv:2603.01179](https://arxiv.org/abs/2603.01179)
- **Compliance-Aware Agentic Payments on Stablecoin Rails** — [arXiv:2605.00071](https://arxiv.org/abs/2605.00071)
- **Agent-to-Agent Finance: Blockchain Payments and Trust Infrastructure** — [arXiv:2607.00245](https://arxiv.org/abs/2607.00245)
- **NostrAgent: Decentralized Identity and Delegation for Sovereign Agentic Systems** — [arXiv:2609.22944](https://arxiv.org/abs/2609.22944)

### Measurement, evaluation, and validity

- **Agentic Commerce Bench: Measuring Fraud Detection for Agents That Spend Money** — [arXiv:2609.35886](https://arxiv.org/abs/2609.35886)
- **When Guardrails Look Effective: Construct Validity Failures in LLM Agent Commerce Evaluation** — [arXiv:2609.01519](https://arxiv.org/abs/2609.01519)
- **APort Vault: Benchmarking AI Agent Payment Authorization with the Open Agent Passport** — [arXiv:2609.22076](https://arxiv.org/abs/2609.22076)
- **How Agentic Is Agentic Commerce? Population-Scale Measurement of x402 Adoption and Authenticity** — [arXiv:2607.12575](https://arxiv.org/abs/2607.12575)
- **Get In, Decide, Prove: A Merchant-Side Readiness Benchmark for Agentic Commerce** — [arXiv:2610.17378](https://arxiv.org/abs/2610.17378)
- **Beyond Task Success: Measuring Workflow Fidelity in LLM-Based Agentic Payment Systems** — [arXiv:2605.06457](https://arxiv.org/abs/2605.06457)
- **Securing Agentic Commerce Through Behavior-Aware Fraud Detection for Trusted AI-Agent Payment Authorization** — [arXiv:2610.27483](https://arxiv.org/abs/2610.27483)

### MCP, tool layer, and agent security (adjacent)

- **MCPTox: Tool Poisoning on Real-World MCP Servers** — [arXiv:2508.14925](https://arxiv.org/abs/2508.14925)
- **Beyond the Protocol: Attack Vectors in the MCP Ecosystem** — [arXiv:2506.02040](https://arxiv.org/abs/2506.02040)
- **The Dark Side of LLMs: Agent-based Attack Vectors for System-level Compromise** — [arXiv:2507.06850](https://arxiv.org/abs/2507.06850)
- **A Finger on the Scale: Covert Policy Steering through Agentic Skills** — [arXiv:2609.02564](https://arxiv.org/abs/2609.02564)
- **AgentDyn: Are Your Agent Security Defenses Deployable in Real-World Dynamic Environments?** — [arXiv:2602.03117](https://arxiv.org/abs/2602.03117)

---

## 🧰 Tools, SDKs & platforms

**Reference implementations and SDKs**

- **[AP2](https://github.com/google-agentic-commerce/AP2)** — official reference implementation with Python, Go, and Android samples covering every AP2 role.
- **[agentic-payments](https://registry.npmjs.org/agentic-payments)** — TypeScript AP2 implementation with MCP integration and Visa TAP transport (Ed25519 mandates, spend caps, time windows, merchant allowlists, instant revocation, Byzantine consensus).
- **[x402](https://github.com/x402-foundation/x402)** — canonical spec and multi-language SDKs (`@x402/core`, `@x402/fetch`, `@x402/evm`, `@x402/svm`, Express/Hono/Next middleware, Python `x402`, Go).
- **[a2a-x402](https://github.com/google-agentic-commerce/a2a-x402)** — A2A extension bringing crypto payments to agent-to-agent flows.
- **[solana-foundation/pay](https://github.com/solana-foundation/pay)** · **[pay-kit](https://github.com/solana-foundation/pay-kit)** — CLI and cross-language kits for agentic payments (x402, MPP, AP2).
- **[daydreamsai/facilitator](https://github.com/daydreamsai/facilitator)** — production-ready x402 settlement service that verifies cryptographic payments.
- **[faremeter](https://github.com/faremeter/faremeter)** — framework for transparent machine payments.
- **[x402-rs](https://github.com/x402-rs/x402-rs)** — Rust x402: verify, settle, monitor.
- **[x402-kit](https://github.com/bitrouter/x402-kit)** — modular, framework-agnostic x402 SDK.
- **[eth-agent](https://github.com/lambdaclass/eth-agent)** — safe stablecoin send/swap/bridge primitives for agents on EVM chains.
- **[onchain-agent-wallets](https://github.com/nirholas/onchain-agent-wallets)** — MCP server giving an agent a Solana allowance capped on-chain, with guardrails.
- **[agenti](https://github.com/nirholas/agenti)** — give any agent a crypto wallet; pay x402 APIs and receive USDC.
- **[aixyz](https://github.com/AgentlyHQ/aixyz)** — payment-native agent framework with A2A, MCP, x402, and ERC-8004.
- **[bnbagent-sdk](https://github.com/bnb-chain/bnbagent-sdk)** — on-chain agent identity, job commerce, and x402 payments for BNB Chain.
- **[ClawRouter](https://github.com/BlockRunAI/ClawRouter)** — agent-native LLM router with a single wallet and local routing.
- **[agentic-commerce (Cryptorefills)](https://github.com/Cryptorefills/agentic-commerce)** — production reference spanning ACP, AP2, x402, and MCP.

**Merchant and platform side**

- **[Buy it in ChatGPT](https://openai.com/index/buy-it-in-chatgpt/)** — native commerce flow inside ChatGPT.
- **[OpenAI Instant Checkout / ACP docs](https://developers.openai.com/commerce/)** — ACP reference implementation using Shared Payment Tokens with merchant observability.
- **[Shopify × OpenAI Commerce](https://www.shopify.com/news/shopify-open-ai-commerce)** — how merchants sell directly inside AI conversations while remaining merchant of record.
- **[Shopify Claude for Commerce examples](https://github.com/Shopify/claude-for-commerce-examples)** — storefront shopping agent implementations.
- **[Stripe Link CLI](https://github.com/stripe/link-cli)** — let agents spend on a user's behalf without exposing payment credentials, with per-purchase approval.
- **[Medusa](https://github.com/medusajs/medusa)** and **[Spurtcommerce](https://github.com/spurtcommerce/spurtcommerce)** — commerce platforms positioning for agent checkouts.
- **[Kite](https://gokite.ai/)** — payments layer for the agent economy: agent interfaces, a Passport control layer, and a purpose-built settlement chain.
- **[Nevermined](https://nevermined.io/)** · [docs](https://docs.nevermined.app/) — monetization and payment rails for agent-accessible services.
- **[Circle Agent Stack](https://developers.circle.com/agent-stack)** — stablecoin payment primitives for agent wallets.

**Ecosystem explorers and directories**

- **[x402scan](https://x402scan.com/)** — live explorer of x402 servers with settlement volumes (see also the [repo](https://github.com/Merit-Systems/x402scan)).
- **[awesome-agentic-commerce](https://github.com/Merit-Systems/awesome-agentic-commerce)** — curated x402 ecosystem: specs, repos, standards.
- **[awesome-x402](https://github.com/xpaysh/awesome-x402)** — very large index of x402 services and `.well-known` endpoints.
- **[awesome-agent-cortex](https://github.com/0xNyk/awesome-agent-cortex)** — map of agent frameworks, protocols, runtimes, identity, security, evaluation.
- **[awesome-agent-native-services](https://github.com/haoruilee/awesome-agent-native-services)** — agent-native infrastructure: email, browsers, memory, sandboxes, payments.

---

## ⚖️ Standards bodies, frameworks & regulation

| Body / framework | Relevance to agentic payments |
|---|---|
| **[FIDO Alliance](https://fidoalliance.org/)** — [Agentic AI](https://fidoalliance.org/fido-alliance-agentic-ai/) · [Payments](https://fidoalliance.org/fido-alliance-payments/) | Developing open standards so agent interactions are authorized, transparent, and within user control; work on phishing-resistant authentication as the default for checkout delegation and agent-initiated commerce. |
| **[MITRE ATLAS](https://atlas.mitre.org/)** | Now carries agent-specific techniques: AI Agent Tool Poisoning (`AML.T0110`), AI Agent Context Poisoning (`AML.T0080`), AI Agent Tool Invocation (`AML.T0053`), AI Agent Clickbait (`AML.T0100`), AI Agent Tool Data Poisoning (`AML.T0099`), AI Agent Environment Reconstruction (`AML.T0121`), Deploy AI Agent (`AML.T0103`). |
| **[OWASP GenAI Security Project](https://genai.owasp.org/resource/agentic-ai-threats-and-mitigations/)** · [LLM Top 10](https://owasp.org/www-project-top-10-for-large-language-model-applications/) | Agentic AI threats and mitigations; the LLM Top 10 remains the common mapping target for agent red-team harnesses. |
| **[NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)** | Governance vocabulary frequently used as the mapping target in agent security tooling. |
| **[PCI Security Standards Council](https://www.pcisecuritystandards.org/)** | Card-data obligations that apply to any agent handling pan-bearing payment flows. |
| **[MCP authorization and security best practices](https://modelcontextprotocol.io/specification/draft/basic/security_best_practices)** | Normative guidance for payment-exposing MCP servers: confused deputy, token passthrough, SSRF, scope minimization. |

---

## ✅ Defensive patterns checklist

A practical starting point for anyone shipping an agent that can spend money.

- [ ] **Never let the LLM be the last line of authorization.** Put a deterministic policy engine
      between the decision and the signature.
- [ ] **Bind authorization to the transaction terms**, not just to a signature: payee, amount,
      asset, network, and purpose. Unbound mandate verification is a known exploit pattern.
- [ ] **Enforce consume-once semantics** with short-lived, dynamically generated nonces —
      especially under retries and concurrency.
- [ ] **Cap spend three ways**: per transaction, rolling window (reserve-before-sign), and per
      counterparty. Add an explicit ceiling independent of the rolling budget.
- [ ] **Allowlist payees and networks.** Validate chain/asset identifiers; a wrong network is a
      wrong payment even when the address is right.
- [ ] **Fail closed.** Timeout and error paths must deny, never default to allowing.
- [ ] **Track taint.** Mark tool outputs and fetched content as untrusted so they cannot reach a
      payment, network, email, file, or exec sink.
- [ ] **Treat MCP servers and agent skills as supply chain.** Pin versions, review tool metadata
      *and* outputs, and monitor for silent schema changes (rug pulls).
- [ ] **Monitor behavior over time, not just per payment.** Runaway loops, scope drift, and
      mandate splitting only appear in aggregate.
- [ ] **Keep a tamper-evident audit trail** that normalizes across protocols, and make it
      reproducible from the ledger rather than from the agent's narration.
- [ ] **Test with fault injection and real benchmarks**, and report confidence intervals.
      A test that never reached the target is not a passing security test.
- [ ] **Design for the human-in-the-loop path** for high-value or irreversible actions, and
      assume the approval UI will be fatigued by volume (cartel / anomaly-flooding patterns).

---

## ❓ FAQ

**Is x402 an extension of AP2?**
No. They are independent standards with different maintainers and different trust models.
x402 (x402 Foundation / Linux Foundation, originated at Coinbase) is an HTTP-native payment
negotiation and settlement flow. AP2 (Google + partners) is a mandate-and-credential
authorization framework. Coinbase additionally bridges x402 into AP2 for stablecoin settlement.

**Does a valid cryptographic signature mean the purchase is legitimate?**
No. Mandates protect the transaction *after* signing. The reasoning that produced it is
unprotected, and that is where ranking manipulation and credential-redirection attacks land.

**Is securing the model enough?**
No. Protocol-layer vulnerabilities are deterministic and model-independent, so no model
improvement removes them.

**What is Know Your Agent (KYA)?**
The payments-industry analogue of KYC applied to agents: enrolling, identifying, and
attributing an agent so a merchant can decide whether to transact and how. Implemented through
Web Bot Auth signatures, network-hosted key directories, and registries.

**Why do some benchmarks show a 100% attack success rate?**
Because they measure a narrow, deterministic manipulation (for example, reordering product
results). Read the attack definition, the model, and the confidence interval — a single-model
result on a synthetic corpus is a hypothesis, not a baseline.

**My agent lost money but nothing was "hacked". Is that in scope?**
Yes. Loss without a security failure — an authorized, correctly-addressed counterparty charging
more than it should — is a first-class category here.

---

## 🔗 Related lists

- [awesome-agentic-commerce](https://github.com/Merit-Systems/awesome-agentic-commerce) — x402 ecosystem, specs, standards.
- [awesome-x402](https://github.com/xpaysh/awesome-x402) — large directory of x402 services.
- [awesome-agent-cortex](https://github.com/0xNyk/awesome-agent-cortex) — frameworks, protocols, security, evaluation.
- [awesome-agent-native-services](https://github.com/haoruilee/awesome-agent-native-services) — agent-native infrastructure.
- [awesome-fintech](https://github.com/moov-io/awesome-fintech) — open-source fintech libraries for payments and banking.


