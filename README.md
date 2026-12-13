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
  <a href="https://kawauso.app/docs/getting-started/quickstart/"><b>Quickstart</b></a>
  &nbsp;&#183;&nbsp;
  <a href="https://kawauso.app/docs/sdks/overview/"><b>SDKs</b></a>
  &nbsp;&#183;&nbsp;
  <a href="https://kawauso.app/docs/node-network/run-a-node/"><b>Run a Node</b></a>
</h3>

<div align="center">
  <strong>Accept any coin. Leave zero trace.</strong>
  <br><br>

  [![Website](https://img.shields.io/badge/kawauso.app-0F172A?style=flat&logo=torproject&logoColor=white)](https://kawauso.app)
  [![Docs](https://img.shields.io/badge/Docs-Read%20Now-16A34A?style=flat&logo=readthedocs&logoColor=white)](https://kawauso.app/docs/)
  [![Telegram](https://img.shields.io/badge/Telegram-@kawausoapp-26A5E4?style=flat&logo=telegram&logoColor=white)](https://t.me/kawausoapp)
  [![License](https://img.shields.io/badge/License-MIT%20%2F%20BSL--1.1-blue?style=flat)](https://kawauso.app/docs/architecture/open-source/)
</div>

<br>

<div align="center">
  <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/hero.png?raw=true" alt="Kawauso Hero" width="100%" />
</div>

```bash
pnpm add @kawauso/sdk
```

```ts
import { Kawauso } from "@kawauso/sdk";

const kawauso = new Kawauso({ merchantKey: process.env.KAWAUSO_KEY! });
const link = await kawauso.createPaymentLink({
  amountUsd: 100,
  settlementAsset: "XMR",
  destination: process.env.XMR_SUBADDRESS!,
});
```

See the [Quickstart Guide](https://kawauso.app/docs/getting-started/quickstart/) for detailed instructions.

<h1 align="center">How Payments Work</h1>

<div align="center">
  <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/payment-card.png?raw=true" alt="Kawauso Blind Payment Card" width="82%" />
</div>

<br>

<div align="center">
  Merchants sign stateless payment links locally with their hybrid post-quantum key. Destination wallets stay encrypted inside the URL <code>#fragment</code> (never sent to any server). Payers pay in any of <strong>174+ cryptocurrencies across 79+ networks</strong>, and funds settle directly to your private <strong>XMR</strong>, <strong>ZEC</strong>, or <strong>Shielded USDC</strong> address with zero custody and zero accounts.
</div>

<h1 align="center">Merchant Dashboard</h1>

<div align="center">
  <img src="https://github.com/kawausosdk/kawauso/blob/main/assets/dashboard.png?raw=true" alt="Kawauso Merchant Dashboard" width="100%" />
</div>

<h1 align="center">Repositories</h1>

<div align="center">

**[verify](./verify)** – auditable post-quantum cryptography, Landlock V5 + seccomp sandbox, PQ TLS, and view-only XMR watcher (`MIT`).

**[node](./node)** – Tor-first community relay swarm node, realm-bound gossip, and pay-per-work XMR rewards (`BSL-1.1`).

**[js](./js)** – official TypeScript/JavaScript SDK, Telegram bot, Discord bot, and MCP server (`MIT`).

**[python](./python)** · **[go](./go)** · **[rust](./rust)** · **[php](./php)** – official server SDKs with universal checkout theming (`MIT`).

**[plugins](./plugins)** – drop-in payment plugins for WooCommerce, WHMCS, FOSSBilling, and Paymenter (`MIT`).

</div>

<h1 align="center">Documentation</h1>

<div align="center">

**[Quickstart](https://kawauso.app/docs/getting-started/quickstart/)** – create a key and accept your first private payment in minutes.

**[Payment Links & Checkout](https://kawauso.app/docs/payments/payment-links/)** – blind `#fragment` checkout, themes, and multi-tranche Deep Pool.

**[SDKs & Plugins](https://kawauso.app/docs/sdks/overview/)** – TypeScript, Python, Go, Rust, PHP, and e-commerce integrations.

**[API Reference](https://kawauso.app/docs/api/reference/)** – stateless REST endpoints, webhooks, and supported assets.

**[Security & Architecture](https://kawauso.app/docs/architecture/security-model/)** – zero-custody invariants, post-quantum auth, and Tor isolation.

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
