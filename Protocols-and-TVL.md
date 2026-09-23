The `TVL()` service contains the core protocol and chain total-value-locked (TVL) operations. Six methods are available without a key. The same service also contains seven Pro-only methods for token usage, inflows, and v2 TVL metrics and charts.[1]

## Free operations

| Method | Return type | Purpose |
|---|---|---|
| `GetProtocols(ctx)` | `[]Protocol` | Lists protocols and their current TVL. |
| `GetProtocol(ctx, protocol)` | `*ProtocolDetails` | Returns a protocol's historical TVL and available breakdowns. |
| `GetHistoricalChainTVL(ctx)` | `[]any` | Returns historical DeFi TVL across all chains. |
| `GetHistoricalChainTVLByChain(ctx, chain)` | `[]any` | Returns historical DeFi TVL for one chain. |
| `GetTVL(ctx, protocol)` | `float64` | Returns the current TVL for one protocol. |
| `GetChains(ctx)` | `[]Chain` | Lists chains and their current TVL. |

`protocol` is a DefiLlama protocol slug, such as `aave`. `chain` is the DefiLlama chain name, such as `Ethereum`. The library validates that required path values are present and non-empty before sending the request.[1]

## List protocols and chains

`Protocol` provides convenient fields for common use cases: `ID`, `Name`, `Symbol`, `Category`, `Chains`, `TVL`, `ChainTVLs`, `Change1d`, and `Change7d`. `Chain` similarly includes `Name`, `TVL`, `GeckoID`, `TokenSymbol`, `CmcID`, and `ChainID`.

```go
protocols, err := client.TVL().GetProtocols(ctx)
if err != nil {
    return err
}
for _, p := range protocols {
    if p.TVL >= 1_000_000_000 {
        fmt.Printf("%s (%s): $%.0f\n", p.Name, p.Category, p.TVL)
    }
}

chains, err := client.TVL().GetChains(ctx)
if err != nil {
    return err
}
for _, chain := range chains {
    fmt.Printf("%s: $%.0f\n", chain.Name, chain.TVL)
}
```

The numeric fields are `float64` transport values. Convert them to an application-selected decimal representation before calculations for which rounding or exact representation matters.[2]

## Inspect a protocol response

The protocol detail response evolves more often than the basic list. `ProtocolDetails` therefore exposes the full response as `Raw map[string]any`, with accessors for the stable values `Name()`, `Slug()`, `TVLHistory()`, and `ChainTVLs()`.

```go
protocol, err := client.TVL().GetProtocol(ctx, "aave")
if err != nil {
    return err
}

fmt.Printf("%s (%s): %d history points\n",
    protocol.Name(), protocol.Slug(), len(protocol.TVLHistory()))

if ethereum, ok := protocol.ChainTVLs()["Ethereum"]; ok {
    fmt.Printf("Ethereum breakdown: %v\n", ethereum)
}
if description, ok := protocol.Raw["description"].(string); ok {
    fmt.Println(description)
}
```

A value in `Raw` has the shape supplied by DefiLlama. Check its dynamic type before using it in an application calculation. In particular, `ChainTVLs()` intentionally returns raw per-chain values because the structure is not assumed to be identical for every chain.[2]

## Read historical chain TVL

```go
allChains, err := client.TVL().GetHistoricalChainTVL(ctx)
if err != nil {
    return err
}

ethereumHistory, err := client.TVL().GetHistoricalChainTVLByChain(ctx, "Ethereum")
if err != nil {
    return err
}
fmt.Printf("all-chain samples: %d; Ethereum samples: %d\n",
    len(allChains), len(ethereumHistory))
```

These endpoints return flexible time-series records as `[]any`. The official DefiLlama reference is the authoritative source for their field-level shape.[1]

## Pro TVL operations

The following calls require a client constructed with `WithAPIKey`.

| Method | Return type | Purpose |
|---|---|---|
| `GetTokenProtocols(ctx, symbol)` | `[]any` | Lists the amount of a token across protocols. |
| `GetInflows(ctx, protocol, timestamp)` | `map[string]any` | Returns inflow and outflow data for a protocol at a Unix timestamp. |
| `GetChainAssets(ctx)` | `map[string]any` | Returns assets across chains. |
| `GetProtocolTVLMetrics(ctx, protocol)` | `map[string]any` | Returns aggregate protocol TVL metrics. |
| `GetProtocolTVLChart(ctx, protocol, opts)` | `[]any` | Returns a protocol TVL time series. |
| `GetProtocolTVLChartChainBreakdown(ctx, protocol, opts)` | `[]any` | Returns TVL history by chain. |
| `GetProtocolTVLChartTokenBreakdown(ctx, protocol, opts)` | `[]any` | Returns TVL history by token. |

TVL chart methods accept `*TVLChartOptions`. Set `Key` to one of `all`, `staking`, `borrowed`, `vesting`, or `pool2`; set `Currency` to `usd`, `token`, or `raw`. Invalid declared values are rejected before a request.

```go
chart, err := client.TVL().GetProtocolTVLChart(ctx, "aave", &defillama.TVLChartOptions{
    Key:      defillama.Ptr("all"),
    Currency: defillama.Ptr("usd"),
})
if err != nil {
    return err
}
fmt.Println("chart points:", len(chart))
```

For authentication, retry behavior, and a complete Pro service catalog, see [Authentication and Configuration](Authentication-and-Configuration) and [Pro API](Pro-API).

## References

[1]: https://api-docs.defillama.com/#tag/tvl "DefiLlama TVL API reference"
[2]: https://github.com/tigusigalpa/defillama-go/blob/main/types.go "defillama-go typed response models"
