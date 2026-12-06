## HelpRent

HelpRent collects long-term rental listings in Vietnam into one searchable catalogue with an API. It runs today as [HelpRent Da Nang](https://helprentdanang.com): listings from public posts on Telegram, Facebook and Chợ Tốt and from hosts who post with us directly, each with its price, district and a link back to the source. The site is in English, Vietnamese and Russian.

From those listings we compute the market each night: [median rents](https://helprentdanang.com/danang/market/) by size and district, how many adverts allow pets, and the deposit and electricity rate adverts state. We also compare [the same flat](https://helprentdanang.com/danang/market/#same-flat) on English-language Facebook groups and on Chợ Tốt to see whether foreigners are asked more. [Nha Trang](https://helprentdanang.com/nha-trang/rent-prices/) and [Da Lat](https://helprentdanang.com/da-lat/rent-prices/) have price pages too; listings and the API cover Da Nang only for now.

### For AI agents

The Da Nang catalogue is one MCP endpoint and a read-only REST API, with no key and no account:

```
https://helprentdanang.com/mcp/
```

Claude Code: `claude mcp add --transport http helprent-danang https://helprentdanang.com/mcp/`. The six tools are `search_listings`, `get_listing`, `find_buildings` (apartment buildings with a manager to call), `market_stats`, and the `search` and `fetch` pair that ChatGPT connectors expect. The REST API is described at [`/api/v1/openapi.json`](https://helprentdanang.com/api/v1/openapi.json); setup for Claude, ChatGPT, Cursor and VS Code is on [helprentdanang.com/for-agents](https://helprentdanang.com/for-agents/). Contact details are never in the API: an agent sends the person to the listing page.

Each IP address gets 100 free calls a day, enough for a search and a few listings. Bulk reading is what we charge for: past the limit the API answers with an [x402](https://www.x402.org/) payment challenge, and the agent pays in USDC on Base, Solana, Arc (Circle's chain) or Stellar by itself. One payment of 0.01 USDC buys 5,000 calls.

### Code you can reuse

The payment code behind that challenge is open source under MIT, one module per chain. Each takes x402 payments from agents and has a QR checkout for people.

| Repository | Chain | How an agent pays |
|---|---|---|
| [x402-paid-endpoint](https://github.com/HelpRent/x402-paid-endpoint) | Base | EIP-3009 authorization; the facilitator submits it and pays gas |
| [solana-usdc-payments](https://github.com/HelpRent/solana-usdc-payments) | Solana | partially signed transaction; the facilitator pays the fee |
| [arc-usdc-payments](https://github.com/HelpRent/arc-usdc-payments) | Arc | Circle Gateway nanopayments, nothing on chain per call |

Stellar support and the catalogue itself (collection, deduplication, market figures) live in the platform, which is private.

### Contact

hello@helprentdanang.com
