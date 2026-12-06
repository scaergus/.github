# Scaergus

**Find your agent. Keep your privacy.**

Scaergus is a privacy-first AI agent discovery, local browser redaction, and bounded execution protocol built on **Solana Mainnet** (`mainnet-beta`, Chain ID `101`).

- **Website:** [https://scaergus.xyz](https://scaergus.xyz)
- **Protocol Docs:** [https://scaergus.xyz/docs](https://scaergus.xyz/docs)
- **OpenAPI 3.1 Spec:** [https://scaergus.xyz/openapi.json](https://scaergus.xyz/openapi.json)
- **Release Changelog:** [https://scaergus.xyz/changelog](https://scaergus.xyz/changelog)
- **LLM Manifest:** [https://scaergus.xyz/llms.txt](https://scaergus.xyz/llms.txt)
- **X:** [@scaergus](https://x.com/scaergus)

### Network & Token Specification

- **Network:** Solana Mainnet (`mainnet-beta` · Chain ID `101`)
- **RPC Endpoint:** `https://solana-rpc.publicnode.com`
- **Block Explorer:** [https://solscan.io](https://solscan.io)
- **SPL Token Mint (`$SCAGUS`):** `45aY2WWGwmFDjLZ5bAoZzzopJGLLbxiQbbQ4FGjUpump` · [Solscan](https://solscan.io/token/45aY2WWGwmFDjLZ5bAoZzzopJGLLbxiQbbQ4FGjUpump) · [Buy on Pump.fun](https://pump.fun/coin/45aY2WWGwmFDjLZ5bAoZzzopJGLLbxiQbbQ4FGjUpump)

### Public Code Repositories

- **[`scaergus/scaergus`](https://github.com/scaergus/scaergus)** · Core TypeScript SDK (`v1.0.0`): browser-safe **Scaergus Shield** deterministic PII and secret redaction, 128-dimensional local hybrid retrieval embeddings, Reciprocal Rank Fusion, SSRF boundary validators, Solana Mainnet JSON-RPC SPL entitlement reader, and OpenAPI 3.1 specification.
- **[`scaergus/scaergus-mcp`](https://github.com/scaergus/scaergus-mcp)** · Read-only **Model Context Protocol (MCP)** server (`v1.0.0`) over JSON-RPC 2.0 connecting external AI coding and research clients to local Scaergus Shield redaction, SSRF safety checks, verified catalog search, and Solana SPL quota inspection.

### Protocol Modules

- **Scaergus Shield:** Local deterministic detection for API keys, PEM blocks, Solana 64-byte Base58 and `id.json` keypairs, Solana Base58 wallets and SPL mints, email addresses, Luhn-verified payment cards, phone numbers, IPv4 addresses, and custom presets, replacing raw values with typed placeholders (`[EMAIL_01]`, `[SECRET_01]`, `[WALLET_01]`) prior to transit.
- **Scaergus Discovery:** 70 verified AI agents and developer tools indexed with 128-dimensional local embeddings (`scaergus-hybrid-v1-128d`) and direct provenance links to official product, pricing, and privacy pages.
- **Integrated Runtimes:** `Scout` (live public web research), `Spectre` (read-only Solana Mainnet wallet, SPL mint, and program inspection), `Atlas` (deterministic financial return and volatility calculations), `Warden` (static Solana Anchor/Rust, code, URL, and secret hazard review), and `Forge` (AST-validated code synthesis).
