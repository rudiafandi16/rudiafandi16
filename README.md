# Rudi Afandi

I’m an onchain data analyst. I study liquidity on Base and build tools to answer questions about DeFi markets with data anyone can check.

## How much can a trade move the price?

For [INFI/USDC on Aerodrome](https://github.com/rudiafandi16/infi-usdc-depth), I used Base swap and liquidity events to estimate the price impact of a hypothetical 10,000 USDC trade. The Go pipeline groups estimates into 15-minute intervals and exports the results to Dune.

In **568 of 1,197 intervals with swaps (47.5%)**, the 90th percentile of estimated price impact was at least 10%. The [November 17–30, 2026 sample](https://github.com/rudiafandi16/infi-usdc-depth/blob/0949bc7c96f3078816c6ec75f2d2c388704fe3da/depth_infi_usdc_15m.csv) starts at 15:15 UTC on launch day to exclude test trades. These are model estimates, not the slippage traders actually paid.

I also track [RSGP](https://github.com/rudiafandi16/rsgp-usdc-depth) and [ALIGN](https://github.com/rudiafandi16/aerodrome-pool-depth-align) against USDC. For [XDP](https://github.com/rudiafandi16/xdp-usdc-depth) and [LAPTOP](https://github.com/rudiafandi16/laptop-usdc-depth), I kept the old and new pools separate so a contract migration wouldn’t look like a sudden loss of liquidity.

## Other tools

- **[sAERO position tracker](https://github.com/rudiafandi16/aero-position-skill)** · A read-only Rust CLI that shows how much voting power a wallet has, which pools it voted for, and when it can change its allocation on each chain.
- **[CoinGecko to Dune](https://github.com/rudiafandi16/tvl-coingecko-for-coinbase-dash)** · Python scripts that collect token TVL across five chains. Each manual run saves a CSV in Git and uploads the same snapshot to Dune.
- **[Onchain research notes](https://github.com/rudiafandi16/onchain-skills)** · Workflows for mapping protocol contracts, writing Trino SQL on Dune, and checking DEX volume for wash trading.
