`Stablecoins()` provides Free stablecoin supply and chart data plus one Pro dominance operation. `Yields()` provides the typed Free pool feed and a larger Pro catalog for legacy yields, earn, borrow, loop, perp-funding, and liquid-staking-token data.[1]

## Stablecoins

### Free operations

| Method | Return type | Purpose |
|---|---|---|
| `GetStablecoins(ctx, opts)` | `[]Stablecoin` | Lists stablecoins and circulating amounts. |
| `GetStablecoinCharts(ctx, opts)` | `[]any` | Returns historical aggregate stablecoin market-cap data. |
| `GetStablecoinChartsByChain(ctx, chain, opts)` | `[]any` | Returns historical stablecoin market-cap data for a chain. |
| `GetStablecoin(ctx, asset)` | `map[string]any` | Returns historical market-cap and chain-distribution data for an asset ID. |
| `GetStablecoinChains(ctx)` | `[]any` | Returns the current aggregate stablecoin market cap by chain. |
| `GetStablecoinPrices(ctx)` | `[]any` | Returns stablecoin price-history data. |

`Stablecoin` includes `ID`, `Name`, `Symbol`, `PegType`, `PegMechanism`, `Circulating`, `Chains`, `Price`, and `Raw`. Request the optional `Price` field explicitly with `StablecoinsListOptions`.

```go
stablecoins, err := client.Stablecoins().GetStablecoins(ctx,
    &defillama.StablecoinsListOptions{
        IncludePrices: defillama.Ptr(true),
    },
)
if err != nil {
    return err
}

for i, coin := range stablecoins {
    if i == 3 {
        break
    }
    fmt.Printf("%s (%s): %d chains, price %.4f\n",
        coin.Name, coin.Symbol, len(coin.Chains), coin.Price)
}
```

The `StablecoinChartOptions` value accepts an optional `Stablecoin` asset ID. Pass `nil` when no filter is needed.

```go
chart, err := client.Stablecoins().GetStablecoinChartsByChain(ctx, "Ethereum",
    &defillama.StablecoinChartOptions{Stablecoin: defillama.Ptr(int64(1))},
)
```

### Pro dominance

`GetStablecoinDominance(ctx, chain, opts)` returns a `[]any` dominance series for a chain and requires a Pro key. It accepts the same `*StablecoinChartOptions` filter as the chart methods.[1]

## Free yield pools

Two yield methods work without a key.

| Method | Return type | Purpose |
|---|---|---|
| `GetPools(ctx)` | `[]YieldPool` | Retrieves the latest yield-pool data. |
| `GetPoolChart(ctx, pool)` | `map[string]any` | Retrieves historical APY and TVL data for a pool. |

`YieldPool` exposes `Pool`, `Chain`, `Project`, `Symbol`, `TVLUsd`, `APY`, `APYBase`, `APYReward`, `Stablecoin`, `IlRisk`, `Exposure`, `RewardTokens`, `Predictions`, and `Raw`.

```go
pools, err := client.Yields().GetPools(ctx)
if err != nil {
    return err
}
for _, pool := range pools {
    if pool.Chain == "Ethereum" && pool.Stablecoin && pool.TVLUsd >= 1_000_000 {
        fmt.Printf("%s / %s: %.2f%% APY\n", pool.Project, pool.Symbol, pool.APY)
    }
}
```

Pool-chart output is flexible and remains a `map[string]any`. Use the `Pool` identifier returned by `GetPools` when calling `GetPoolChart`.[2]

## Pro yield operations

All operations below require `WithAPIKey`.

| Area | Method | Return type |
|---|---|---|
| Legacy pools | `GetLegacyPools(ctx)` | `map[string]any` |
| Legacy pools | `GetLegacyPoolChart(ctx, pool)` | `map[string]any` |
| Legacy borrowing | `GetLegacyBorrowPools(ctx)` | `map[string]any` |
| Legacy lending/borrowing | `GetLegacyLendBorrowChart(ctx, pool)` | `map[string]any` |
| Earn | `GetEarnPools(ctx)` | `map[string]any` |
| Earn | `QueryEarnPools(ctx, query)` | `map[string]any` |
| Earn | `GetEarnPoolHistory(ctx, id, opts)` | `map[string]any` |
| Earn verified | `GetVerifiedEarnPools(ctx)` | `map[string]any` |
| Earn verified | `GetVerifiedEarnPool(ctx, id)` | `map[string]any` |
| Earn verified | `GetVerifiedEarnPoolHistory(ctx, id, opts)` | `map[string]any` |
| Borrow | `GetBorrowMarkets(ctx)` | `map[string]any` |
| Borrow | `GetBorrowMarketHistory(ctx, id, opts)` | `map[string]any` |
| Borrow | `GetBorrowRoutes(ctx)` | `map[string]any` |
| Loops | `GetLoopStrategies(ctx)` | `map[string]any` |
| Perps | `GetPerpFundingRates(ctx)` | `map[string]any` |
| Liquid staking | `GetLSTRates(ctx)` | `[]any` |

`EarnPoolsQuery` makes every filter optional. Its fields are `Chain`, `Protocol`, `Stablecoin`, `SingleAssetExposure`, `ImpermanentLossRisk`, `MinTVL`, `Page`, and `Limit`; nil pointer fields are not sent.

```go
result, err := client.Yields().QueryEarnPools(ctx, defillama.EarnPoolsQuery{
    Chain:      defillama.Ptr("Ethereum"),
    Stablecoin: defillama.Ptr(true),
    MinTVL:     defillama.Ptr(1_000_000.0),
    Page:       defillama.Ptr(int64(1)),
    Limit:      defillama.Ptr(int64(50)),
})
if err != nil {
    return err
}
_ = result
```

History methods take an optional `*HistoryRangeOptions`, whose `Range` must be one of `30d`, `90d`, or `max` when provided. The SDK rejects another declared value before a network call.[3]

## Response-shape guidance

The typed Free list methods are appropriate when the library provides a stable model. Many Pro yield endpoints return flexible payloads, so applications should inspect the response keys and types before converting records to a domain-specific struct. The official API reference remains authoritative for upstream data semantics.[1]

## References

[1]: https://api-docs.defillama.com/ "DefiLlama API reference"
[2]: https://github.com/tigusigalpa/defillama-go/blob/main/types.go "defillama-go stablecoin and yield models"
[3]: https://github.com/tigusigalpa/defillama-go/blob/main/options.go "defillama-go option definitions"
