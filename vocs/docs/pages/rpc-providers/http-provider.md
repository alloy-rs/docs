---
description: Connect to Ethereum RPC endpoints using HTTP transport for synchronous and asynchronous operations
---

## HTTP Provider

The `Http` provider establishes an HTTP connection with a node, allowing you to send JSON-RPC requests to the node to fetch data, simulate calls, send transactions and much more.

### Initializing an Http Provider

The recommended way of initializing a `Http` provider is by using the [`connect_http`](https://docs.rs/alloy/latest/alloy/providers/struct.ProviderBuilder.html#method.connect_http) method on the [`ProviderBuilder`](https://docs.rs/alloy/latest/alloy/providers/struct.ProviderBuilder.html).

```rust
//! Example of creating an HTTP provider using the `connect_http` method on the `ProviderBuilder`.

use alloy::providers::{Provider, ProviderBuilder}; // [!code focus]
use std::error::Error;

#[tokio::main]
async fn main() -> Result<(), Box<dyn Error>> {
    // Set up the HTTP transport which is consumed by the RPC client.
    let rpc_url = std::env::var("RPC_URL")?.parse()?;

    // Create a provider with the HTTP transport using the `reqwest` crate.
    let provider = ProviderBuilder::new().connect_http(rpc_url); // [!code focus]

    Ok(())
}
```

### Check a balance at a historical block

An Ethereum node can retain block headers after pruning historical account state. To check whether the endpoint you pass to `connect_http` can serve an old balance, set `RPC_URL` to that endpoint and run this request with curl 7.76 or later.

This example queries Ethereum mainnet at block 16,000,000 (`0xf42400`). Replace the address and hexadecimal block number with the ones your application needs.

```sh
curl --fail-with-body --silent --show-error "$RPC_URL" \
  --header 'Content-Type: application/json' \
  --data '{"jsonrpc":"2.0","id":1,"method":"eth_getBalance","params":["0x000000000000000000000000000000000000dEaD","0xf42400"]}'
```

Look for a hexadecimal balance in the JSON-RPC `result`. If the endpoint reports unavailable state, check its historical coverage for that block and retry the same request against an endpoint with the required coverage.
