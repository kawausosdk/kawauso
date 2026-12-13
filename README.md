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

  [![Mainnet](https://img.shields.io/badge/kawauso.app-Mainnet-0F172A?style=flat&logo=globe&logoColor=white)](https://kawauso.app)
  [![Tor Mirror](https://img.shields.io/badge/Tor%20Mirror-.onion-7D4698?style=flat&logo=torproject&logoColor=white)](http://uq46u6dttfg7lkqu4ok6ksvkd2sifss6qzmkz3cndnhzkb3dujvbwnad.onion)
  [![Docs](https://img.shields.io/badge/Docs-Read%20Now-16A34A?style=flat&logo=readthedocs&logoColor=white)](https://kawauso.app/docs/)
  [![Telegram](https://img.shields.io/badge/Telegram-@kawausoapp-26A5E4?style=flat&logo=telegram&logoColor=white)](https://t.me/kawausoapp)
  [![License](https://img.shields.io/badge/License-MIT%20%2F%20BSL--1.1-blue?style=flat)](https://kawauso.app/docs/architecture/overview/)
  <br>
  <sub>Tor v3 Mirror: <code>http://uq46u6dttfg7lkqu4ok6ksvkd2sifss6qzmkz3cndnhzkb3dujvbwnad.onion</code></sub>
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

See the [Quickstart Guide](https://kawauso.app/docs/guides/non-custodial-storefront/) for detailed instructions, or drop in the **[Kawauso MCP Server](https://kawauso.app/docs/integrations/mcp-and-agents/)** (`npx -y @kawausosdk/mcp`) to let Claude, Cursor, or any AI coding agent integrate Kawauso for you in one prompt.

<h1 align="center">How Payments Work</h1>

<p align="center">
  <img src="https://raw.githubusercontent.com/kawausosdk/kawauso/main/assets/checkout-25.png" width="840" alt="Kawauso $25 Private Checkout" />
</p>


<div align="center">

Signed client-side with destination wallets encrypted in the URL `#fragment` (zero custody, zero accounts). Accept **174+ coins** on hosted links or **1,000+ assets across 79+ chains** via the API and SDKs, settling directly into **XMR**, **ZEC**, or **Shielded USDC**.

**Stream (*Nagare*)** – instant private settlement with zero-latency amount randomization, route rotation, and ephemeral destination subaddresses.

**Deep Pool (*Fuchi*)** – Tor-only staggered multi-tranche routing with shield-first privacy proofs and zero clearnet fallback.

**[Stream vs Deep Pool →](https://kawauso.app/docs/architecture/stream-vs-deep-pool/)**

</div>

<h1 align="center">Community Nodes</h1>

<div align="center">
  <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/node-tui-glass.png?raw=true" alt="Kawauso Community Node TUI" width="100%" />
</div>

<br>

<div align="center">

Run a lightweight, RAM-only Tor relay node on a laptop or VPS with **zero gas float** and **zero custody**. Nodes run in a strict Landlock V5 + seccomp sandbox and automatically earn **private Monero (`XMR`)** for every blind quote, Tor relay, and ZK exit job they serve (15% of Stream fees and 17.5% of Deep Pool fees).

**[Run a Node & Earn XMR →](https://kawauso.app/docs/nodes/self-hosting/)**

</div>

<h1 align="center">Merchant Dashboard</h1>

<div align="center">
  <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/dashboard.png?raw=true" alt="Kawauso Merchant Dashboard" width="100%" />
</div>

<h1 align="center">Repositories</h1>

<div align="center">

**[verify](https://github.com/kawausosdk/kawauso-verify)** – post-quantum crypto, sandbox, and XMR watcher (`MIT`).

**[node](https://github.com/kawausosdk/kawauso-node)** – Tor community relay swarm node (`BSL-1.1`).

**[js](https://github.com/kawausosdk/kawauso-js)** – TypeScript SDK, Telegram/Discord bots, and MCP server (`MIT`).

**[python](https://github.com/kawausosdk/kawauso-python)** · **[go](https://github.com/kawausosdk/kawauso-go)** · **[rust](https://github.com/kawausosdk/kawauso-rust)** · **[php](https://github.com/kawausosdk/kawauso-php)** – official server SDKs (`MIT`).

**[plugins](https://github.com/kawausosdk/kawauso-plugins)** – WooCommerce, WHMCS, FOSSBilling, and Paymenter (`MIT`).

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

![Alt](https://repobeats.axiom.co/api/embed/6c06821c55795e4fe5946d411221c68ce708891f.svg "Repobeats analytics image")

</div>
