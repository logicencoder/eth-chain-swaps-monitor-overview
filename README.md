# Ethereum Chain Swap Monitor

![Ethereum Chain Swap Monitor on a 1920 by 1080 desktop: header with pools, blocks checked, total swaps, current block, 24-hour volume, big-swap count and gas price, the live alert feed with an ONDO to WETH sell opened, and the PROMPT/USDC quote table with its liquidity breakdown and buy and sell prices from $100 to $1,000](assets/ethereum-chain-swap-monitor-desktop.png)

Live: [logicencoder.com/ethereum-chain-swap-monitor](https://logicencoder.com/ethereum-chain-swap-monitor/)

This was another test of working with a lot of data: following swaps on Ethereum as they happen means processing a large amount of it reliably in real time.

Ethereum Chain Swap Monitor reports every swap in 1,475 liquidity pools of 256 tokens as soon as it lands in a block. You see who buys and who sells a token, for how many dollars, and how deep its pools are. This is the Python side of it. A scanner reads new blocks from an Ethereum node, works out what each swap was and what it was worth in dollars, and keeps a table of buy and sell quotes for every pool. A live service stores the swaps and sends them to the page. The page itself is a WordPress plugin, described in [eth-swaps-monitor-plugin-overview](https://github.com/logicencoder/eth-swaps-monitor-plugin-overview).

## Tech stack

| Layer | Technologies |
|---|---|
| Scanner | Python, asyncio, web3.py, Ethereum node |
| Pool maths | eth_defi, Uniswap V3 quoter |
| ETH price | Binance public ticker |
| Storage | SQLite |
| Live delivery | FastAPI, JSON API and WebSocket |
| Page | WordPress plugin in PHP and JavaScript with Chart.js and three.js |

## Pools and swap detection

The watch list has 1,475 pools: 1,017 on Uniswap V3, 325 on Uniswap V2, 111 on SushiSwap, 21 on ShibaSwap and 1 on DODO V2. In each of them a token is traded against WETH, USDC, USDT, DAI or WBTC. The scanner listens for new blocks and for the swap events of these pools, and it understands the events of Uniswap V2, Uniswap V3, Curve and DODO.

Every kind of pool speaks its own language. When a new one is added, the scanner finds out by itself what kind it is and which exchange it belongs to, among them Uniswap, SushiSwap, PancakeSwap V3, KyberSwap Elastic and Maverick.

From each swap it then reads how much of the token changed hands, how much was paid and whether it was a buy or a sell, and adds the details of the transaction and the block. Every transaction is counted only once.

## Dollar value and swap detail

![A swap of ARB for WETH opened in the live alert feed with token amount, dollar value, price, trader address, transaction hash, pool liquidity, gas and fees, next to the saved quote table of the PAXG/WETH pool with its liquidity breakdown and buy and sell prices from $100 to $1,000](assets/eth-chain-swap-monitor-swap-detail-quote-table.png)

Raw numbers from the blockchain do not tell you much, dollars do. The value of a swap is counted from what was paid: WETH by the price of ETH, USDC, USDT and DAI as one dollar each, and WBTC by its price in ETH.

Open a swap and you see the rest: the token price, how much liquidity the pool has on each side and together, its fee tier and the fee paid to those who provide the liquidity, the gas used and its price, the priority fee, the type of the transaction, the network fee in dollars and the place of the transaction in its block.

## Quote tables

What would you really get if you traded now? After every swap in a Uniswap V2 or V3 pool the scanner works it out for that block, for $100, $150, $200, $250, $300, $400, $500, $750 and $1,000. For a buy you see the tokens you would receive, the real price and the slippage against the current one. For a sell you see the dollars and the price.

Each table also keeps the liquidity behind it: the value and the token balance of each side, the total and the ratio between them.

## Most active addresses

Who trades the most? For each address that sent a swap the scanner counts its buys, sells and total, and remembers when it traded last and in which direction. The 20 busiest are on the page.

## Live service

Finding the swaps is one job, delivering them to people is another. The live service does that and remembers the last month.

That history is where the figures on the page come from:

- volume over 24 hours, buys and sells and their ratio
- the biggest and the average swap, active pools, and the number of swaps of $5,000 or more
- the latest gas price
- volume by hour or by day for up to 30 days
- up to 50 top tokens by volume, and the 10 biggest swaps of a period

An open page gets every new swap at once, with fresh statistics and quote tables, and you can search in the alerts.

## Is it still alive?

A monitor that has quietly stopped is worse than none, because the page still looks fine. So the page always shows how old the newest data are and how long ago the last block came.

---

Private code: [eth-chain-swaps-monitor](https://github.com/logicencoder/eth-chain-swaps-monitor)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
