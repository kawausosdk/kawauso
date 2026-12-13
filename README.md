<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/kawausosdk/kawauso/blob/main/assets/logo.svg?raw=true" width="200">
    <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/logo.svg?raw=true" width="200" alt="Kawauso Logo" />
  </picture>
</div>

<h1 align="center">Kawauso (カワウソ)</h1>

<h3 align="center">
  <a href="https://kawauso.app/docs/"><b>Docs</b></a>
  &nbsp;&#183;&nbsp;
  <a href="https://kawauso.app/docs/guides/non-custodial-storefront/"><b>Quickstart</b></a>
  &nbsp;&#183;&nbsp;
  <a href="https://kawauso.app/docs/sdk/overview/"><b>SDKs</b></a>
  &nbsp;&#183;&nbsp;
  <a href="https://kawauso.app/docs/nodes/self-hosting/"><b>Run a Node</b></a>
</h3>

<div align="center">
  <strong>Accept any coin. Leave zero trace.</strong>
  <br><br>

  [![Website](https://img.shields.io/badge/kawauso.app-0F172A?style=flat&logo=torproject&logoColor=white)](https://kawauso.app)
  [![Docs](https://img.shields.io/badge/Docs-Read%20Now-16A34A?style=flat&logo=readthedocs&logoColor=white)](https://kawauso.app/docs/)
  [![Telegram](https://img.shields.io/badge/Telegram-@kawausoapp-26A5E4?style=flat&logo=telegram&logoColor=white)](https://t.me/kawausoapp)
  [![License](https://img.shields.io/badge/License-MIT%20%2F%20BSL--1.1-blue?style=flat)](https://kawauso.app/docs/architecture/overview/)
</div>

<br>

<div align="center">
  <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/hero.png?raw=true" alt="Kawauso Hero" width="100%" />
</div>

```bash
pnpm add @kawausosdk/sdk
```

```ts
import { Kawauso } from "@kawausosdk/sdk";

const kawauso = new Kawauso({ merchantKey: process.env.KAWAUSO_KEY! });
const link = await kawauso.createPaymentLink({
  amountUsd: 100,
  settlementAsset: "XMR",
  destination: process.env.XMR_SUBADDRESS!,
});
```

See the [Quickstart Guide](https://kawauso.app/docs/guides/non-custodial-storefront/) for detailed instructions.

<h1 align="center">How Payments Work</h1>

<div align="center">

Merchants sign stateless payment links locally with their hybrid post-quantum key. Destination wallets stay encrypted inside the URL `#fragment` (never sent to any server). Hosted payment links support **174+ curated coins** out of the box, while the REST API and SDKs unlock **1,000+ assets across 79+ blockchains** (including any ERC-20 contract or Solana SPL mint), settling directly into **XMR**, **ZEC**, or **Shielded USDC** with zero custody and zero accounts.

**Stream (*Nagare*)** – instant private settlement with built-in amount randomization, stochastic route rotation, ephemeral destination subaddresses, and cross-chain privacy breaks at zero extra latency.

**Deep Pool (*Fuchi*)** – Tor-only multi-tranche staggered execution over time with shield-first privacy pool proofs and zero clearnet fallback for large or high-sensitivity transfers.

See **[Stream vs Deep Pool](https://kawauso.app/docs/architecture/stream-vs-deep-pool/)** for the full privacy breakdown.

</div>

<h1 align="center">Merchant Dashboard</h1>

<div align="center">
  <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/dashboard.png?raw=true" alt="Kawauso Merchant Dashboard" width="100%" />
</div>

<h1 align="center">Repositories</h1>

<div align="center">

**[verify](./verify)** – post-quantum crypto, sandbox, and XMR watcher (`MIT`).

**[node](./node)** – Tor community relay swarm node (`BSL-1.1`).

**[js](./js)** – TypeScript SDK, Telegram/Discord bots, and MCP server (`MIT`).

**[python](./python)** · **[go](./go)** · **[rust](./rust)** · **[php](./php)** – official server SDKs (`MIT`).

**[plugins](./plugins)** – WooCommerce, WHMCS, FOSSBilling, and Paymenter (`MIT`).

</div>

<h1 align="center">Documentation</h1>

<div align="center">

**[Quickstart](https://kawauso.app/docs/guides/non-custodial-storefront/)** – accept your first private payment in minutes.

**[SDKs & Plugins](https://kawauso.app/docs/sdk/overview/)** – TypeScript, Python, Go, Rust, PHP, and e-commerce integrations.

**[API Reference](https://kawauso.app/docs/api/endpoints/)** – stateless REST endpoints, webhooks, and supported assets.

**[Run a Node](https://kawauso.app/docs/nodes/self-hosting/)** – self-host a Tor-first community relay worker.

**[Security & Architecture](https://kawauso.app/docs/architecture/overview/)** – zero-custody invariants, post-quantum auth, and open-source repos.

</div>

<h1 align="center">Contributing and License</h1>

> [!IMPORTANT]
> Kawauso is actively developed and open for community verification and contributions. **Pull requests, security reviews, and community relay nodes are always welcome.**

Verification crates, SDKs, bots, and plugins are released under the **MIT License**. Community relay node crates are released under **BSL-1.1** (converting to Apache-2.0 on 2030-12-12).

<h1 align="center">Contributors</h1>

<div align="center">

<a href="https://github.com/kawausosdk/kawauso/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=kawausosdk/kawauso" />
</a>

Thank you so much to all our contributors! ❤️

![Alt](https://repobeats.axiom.co/api/embed/6c06821c55795e4fe5946d411221c68ce708891f.svg "Repobeats analytics image")

</div>
