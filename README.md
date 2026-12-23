# Ethereum Chain Swap Monitor

![Ethereum Chain Swap Monitor on a 1920 by 1080 desktop: header with pools, blocks checked, total swaps, current block, 24-hour volume, big-swap count and gas price, the live alert feed with an ONDO to WETH sell opened, and the PROMPT/USDC quote table with its liquidity breakdown and buy and sell prices from $100 to $1,000](assets/ethereum-chain-swap-monitor-desktop.png)

[Ethereum Chain Swap Monitor](https://logicencoder.com/ethereum-chain-swap-monitor/) reports every swap in 1,475 Ethereum liquidity pools of 256 tokens as soon as it lands in a block, for traders and on-chain analysts who want to see who buys and sells a token, for how many dollars and how deep its pools are. This is the Python side: a scanner that reads new blocks and swap logs from an Ethereum node, decodes each swap, values it in dollars and keeps a buy and sell quote table per pool, and a live service that stores the swaps and streams them to the page. The page itself is a WordPress plugin, described in [eth-swaps-monitor-plugin-overview](https://github.com/logicencoder/eth-swaps-monitor-plugin-overview).

## Tech stack

| Layer | Technologies |
|---|---|
| Scanner | Python with asyncio and web3.py; WebSocket subscriptions to new block headers and to the swap logs of the watched pools on an Ethereum node |
| Pool maths | eth_defi for Uniswap V3 pool data and quoter simulation; reserve-based estimates for V2-style pools |
| ETH price | Binance public ETH/USDT ticker |
| Storage | SQLite for every detected swap and for a 31-day store of live alerts; quote tables as an append-only JSON Lines archive |
| Live delivery | FastAPI and uvicorn: a read-only JSON API and a push-only WebSocket that only logicencoder.com may call from a browser |
| Page | WordPress plugin in PHP and JavaScript with Chart.js and three.js |

## Pools and swap detection

The watch list holds 1,475 pools: 1,017 on Uniswap V3, 325 on Uniswap V2, 111 on SushiSwap, 21 on ShibaSwap and 1 on DODO V2. Each pool pairs a token with WETH, USDC, USDT, DAI or WBTC. The scanner subscribes to new block headers and to the swap events of these pools, recognising the Uniswap V2, Uniswap V3, Curve and DODO swap event signatures.

For a new pool the scanner finds out what kind of pool it is by probing the contract (reserves for V2, a fee tier for V3, `coins` for Curve, a base token for DODO, `tokenA` for Maverick) and names the exchange from the pool's factory address, which covers nine factories including Uniswap, SushiSwap, PancakeSwap V3, KyberSwap Elastic and Maverick. Each swap event is decoded by the parser for its pool type into the token amount, the quote amount and the direction (buy or sell of the token), then the transaction, receipt and block are read. A transaction hash is handled once, and every swap is written to the database.

## Dollar value and swap detail

![A swap of ARB for WETH opened in the live alert feed with token amount, dollar value, price, trader address, transaction hash, pool liquidity, gas and fees, next to the saved quote table of the PAXG/WETH pool with its liquidity breakdown and buy and sell prices from $100 to $1,000](assets/eth-chain-swap-monitor-swap-detail-quote-table.png)

A swap's dollar value is its quote amount: WETH times the ETH price, USDC, USDT and DAI at one dollar, and WBTC at a fixed 30 ETH per BTC. The ETH price is read from Binance's public ETH/USDT ticker when the scan loop starts. Each swap also carries the token price, the pool's liquidity on each side and in total, the pool fee tier and the LP fee it paid, gas used, gas price, priority fee, transaction type, the network fee in dollars and the transaction's position in its block.

## Quote tables

After a swap in a Uniswap V2 or V3 pool, the scanner calculates what buying and selling the token for $100, $150, $200, $250, $300, $400, $500, $750 and $1,000 would return at that block: tokens received, effective price and slippage against the current price for buys, and dollars received and price for sells. V3 pools are simulated through the Uniswap V3 quoter, V2 pools are estimated from the reserves. Every table stores the liquidity breakdown: the dollar value and token balance of each side, the total and the ratio between the sides. Tables go to an archive, the newest one per pool is kept in memory, and the latest set is reloaded when the scanner restarts.

## Most active addresses

For every address that sent a swap the scanner counts buys, sells and total swaps and remembers the side and time of its last swap. The 20 addresses with the most swaps are published with each stats update. These counts and the latest 250 swaps are saved every 60 seconds and on shutdown, and read back at the next start.

## Live service

A second process reads the scanner's newest swaps every 2 seconds and its statistics and quote tables every 5 seconds. A swap is stored once per transaction hash and kept for 31 days, and it is broadcast only after it has been stored. From this store the service calculates the 24-hour volume, buy and sell counts and their ratio, biggest and average swap, active pools, the number of swaps of $5,000 or more and the latest gas price, as well as hourly or daily volume over up to 30 days, the top tokens by volume (up to 50) and the 10 biggest swaps of a period.

Browsers receive one WebSocket frame per new swap and a statistics frame on every 5-second cycle that carries only the quote tables that changed. The JSON API answers GET requests only; an alert search takes up to 64 characters and returns up to 500 rows.

## Stall protection

When no new block arrives on the WebSocket for 120 seconds, the scanner reconnects. After 300 seconds without a block a watchdog saves the stack of every thread and restarts the scan loop, and if it is still stalled 120 seconds later the process exits so that the service manager starts a fresh one. The published statistics say whether the scanner is alive, how many seconds have passed since the last block, whether it is stalled and how often it has restarted, and the page shows the age of the newest data. After an outage the scan resumes at the current block; blocks missed during the outage are not read again.

---

Private code: [eth-chain-swaps-monitor](https://github.com/logicencoder/eth-chain-swaps-monitor)

See [REPOS.md](REPOS.md) for related repositories.

**[Logic Encoder](https://logicencoder.com)** · [GitHub](https://github.com/logicencoder) · [Contact](https://logicencoder.com/contact/)
