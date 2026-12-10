# DrawdownCap

DrawdownCap is a Uniswap v4 hook that sets a limit down on a pool: within each epoch the pool's price may not fall more than a fixed number of ticks below where the epoch opened, and the allowance resets when the epoch's clock runs out. It is unaudited.

- **Site:** https://drawdown-cap.pages.dev
- **Catalogue:** https://hookforge.pages.dev
- **Contract:** [`src/hooks/DrawdownCapHook.sol`](src/hooks/DrawdownCapHook.sol)
- **Licence:** Apache-2.0

## What it does

| | |
| --- | --- |
| Callbacks | `afterInitialize`, `beforeSwap`, `afterSwap` (3 of 14, address mask `0x10c0`) |
| Limit | The pool's tick may not go below `openTick - maxFallTicks`. A swap that ends below it reverts with `LimitDown(tick, limitTick)` |
| What falls | The tick is the price of currency0 in currency1, so selling currency0 (`zeroForOne`) is what the cap restricts. Swaps the other way are never restricted |
| Epoch | Opens at pool initialization at the pool's tick. The first swap after `epochSeconds` have passed since it opened starts a new epoch at the pool's current tick |
| Fee | Not touched. The pool keeps whatever fee its key sets, and the hook returns no fee override |
| Liquidity | Never blocked |
| Where value goes | Nowhere. The hook has no payable function and takes no balance delta, so it holds no funds |
| Pools served | Any number of pools, each with its own `maxFallTicks` and `epochSeconds` |
| Admin | None. No owner, no pause key, no upgrade path. Anyone may call `configure` for a pool that is not initialized yet |
| Constructor | `DrawdownCapHook(IPoolManager poolManager)` |

## How it works

`CircuitBreakerHook` in the same catalogue is symmetric and reactive: a violent move in either direction halts the pool, then the halt clears. This hook is the other shape, and it is the one commodity and equity venues actually use. It is asymmetric, because a collapse and a rally are not the same event for the people holding the asset. It is a hard cap rather than a trigger, so the fall is refused instead of being noticed after it happened. And it resets on a clock, so everyone can see in advance when selling reopens and at what level.

```
allowed while  openTick - tick <= maxFallTicks,  where openTick is the tick at the start of the epoch
```

Buying is never restricted. A pool at its limit can still be bid up, and doing so does not raise the limit for that epoch, because the reference is the epoch's opening price and not a running high. When the epoch rolls, the pool takes its current price as the new opening and gets a fresh allowance.

The cap is expressed as a price a router can trade into. `sqrtPriceLimitDownX96(id)` returns the value to pass as a swap's `sqrtPriceLimitX96`, so a seller fills as far as the cap allows and stops there. The `afterSwap` revert is the backstop for callers that pass no limit: their whole swap reverts. Liquidity operations are never blocked, so nobody is trapped by a limit-down epoch.

One tick is one basis point to within rounding (price changes by a factor of 1.0001 per tick), so `maxFallTicks = 1000` allows a fall of about 9.5% from the epoch's opening price.

Four things follow from the code and are worth knowing before you pick parameters:

- **Epochs start on swaps, not on a calendar.** An epoch lasts at least `epochSeconds` from when it opened. It rolls inside the first swap that arrives after that, so a pool nobody trades keeps its old epoch, and `headroom(id).resetsAt` can be in the past.
- **A new epoch opens wherever the pool is.** If the pool fell to its limit, the next epoch's limit is `maxFallTicks` below that lower price. The cap defers a decline, it does not stop one.
- **The cap is on currency0's price.** A fall in the tick is a fall in the price of currency0 measured in currency1. Which of your two tokens is currency0 is decided by address order.
- **The limit tick is allowed, one tick below it is not.** A swap that ends exactly on `openTick - maxFallTicks` succeeds. See the FAQ answer on sells that would cross the limit for the edge case where liquidity is initialized on that tick.

## Prior art

Trading halts and price bands are standard on regulated venues and absent on-chain, where the closest equivalents are governance pause switches and oracle-deviation guards. Hook implementations of trading hours exist. A scheduled, asymmetric, self-resetting limit down with no privileged role does not.

## Where it does not help

A limit down does not stop a decline, it defers one. If the market has genuinely repriced, the pool reopens each epoch and falls again, one limit at a time, and in the meantime the gap between the pool and the real price is an arbitrage that grows. It buys holders time to react, which is worth something, and it costs liquidity providers the trades they would rather have made, which is not free.

## Using it

Deploy the hook with the chain's v4 `PoolManager` as its only constructor argument (see [Deploy](#deploy); the address needs the `0x10c0` bits, so the deploy script mines a CREATE2 salt). Uniswap v4 removed `hookData` from `initialize`, so per-pool parameters arrive out of band: call `configure` for a pool key whose pool does not exist yet, then initialize. Once the pool exists its parameters can no longer change, and a pool initialized without a configuration reverts with `PoolNotConfigured`.

```solidity
hook.configure(
    key,
    DrawdownCapHook.Config({
        maxFallTicks: 1_000,    // about 9.5% below the epoch's opening price
        epochSeconds: 86_400    // a daily limit
    })
);

poolManager.initialize(key, startingSqrtPriceX96);
```

`configure` is not locked by the first call, only by initialization: until the pool exists, anyone can call it again and overwrite the terms. Configure and initialize in the same transaction, from a script or a multicall, so nobody can slip in between. It reverts with `InvalidConfig` if either value is zero.

Sellers should carry the cap as a price limit, or the swap that would cross it reverts instead of filling up to it:

```solidity
swapRouter.swap(
    key,
    SwapParams({
        zeroForOne: true,
        amountSpecified: -1e18,
        sqrtPriceLimitX96: hook.sqrtPriceLimitDownX96(poolId)
    }),
    settings,
    hookData
);
```

Read state with `limitTick(id)`, `headroom(id)` (ticks of fall left and the time the epoch's allowance is due to reset), `epochOf(id)` and `configOf(id)`. The hook emits `PoolConfigured` and `EpochOpened(id, openTick, limitTick)`.

### Parameters

| Parameter | Type | Units |
| --- | --- | --- |
| `maxFallTicks` | `uint24` | ticks below the epoch's opening tick, about one basis point each, non-zero |
| `epochSeconds` | `uint32` | seconds, non-zero |

## FAQ

### What is DrawdownCap?

A Uniswap v4 hook that gives a pool a limit down. In each epoch the price of currency0 may not fall more than `maxFallTicks` below where the epoch opened. A swap that would take it lower reverts, and the allowance resets when a new epoch starts.

### What happens to a sell that would cross the limit?

It reverts with `LimitDown(tick, limitTick)` unless the caller passed a price limit. With `sqrtPriceLimitDownX96(poolId)` as the swap's `sqrtPriceLimitX96`, the swap fills until the price reaches the cap and stops. One edge case: if liquidity is initialized exactly on the limit tick (an LP position whose range starts there), a swap carrying exactly that limit crosses the tick, ends one tick below it and still reverts. Pass `sqrtPriceLimitDownX96(poolId) + 1` in that case. A test pins both behaviours.

### Are buys or liquidity changes ever blocked?

No. The hook only compares the tick after a swap with the epoch's limit, and a swap that raises the price cannot end below it. It claims no liquidity callbacks, so adding and removing liquidity always work, including at the limit.

### When does the allowance reset?

Each epoch lasts `epochSeconds` from when it opened. The first swap after that opens a new epoch at the pool's current tick, in `beforeSwap`, before the swap is checked. Nothing else can roll it: the reset is not triggered by anyone's say-so, but it also does not happen until someone swaps.

### Does a rally raise the limit?

No. The reference is the epoch's opening tick, not a running high, so buying never moves the limit within an epoch.

### Which token does it protect?

It caps the fall of the tick, which is the price of currency0 in terms of currency1. Sells of currency0 are limited and sells of currency1 are not. Currency order follows token addresses, so check which side of your pair is currency0 before relying on the cap.

### Can the parameters be changed after launch?

No. Once the pool is initialized they are fixed. Before that, anyone can call `configure` for the pool key and the last call wins, so configure and initialize in one transaction.

### Does it stop a pool from losing value over several days?

No. Each new epoch opens at the pool's current price and grants a fresh `maxFallTicks`, so a real repricing proceeds one limit at a time. The hook buys time, and it can cost liquidity providers the trades they would have made.

### Which chains does it work on, and is it audited?

Any chain with a Uniswap v4 `PoolManager`. [`src/libraries/Chains.sol`](src/libraries/Chains.sol) lists the `PoolManager` for 18 chains and the deploy script picks it from `block.chainid`. The `deterministic` addresses in [`hook.json`](hook.json) are mined CREATE2 results with no code at them: nothing here is deployed. No third party has audited the contract. It is built on OpenZeppelin's `BaseHook` and tested against a real `PoolManager` with unit and fuzz tests, which is not an audit.

## What it reverts with

| Error | Meaning |
| --- | --- |
| `InvalidConfig()` | `maxFallTicks` or `epochSeconds` was zero. |
| `LimitDown(int24,int24)` | The swap would take the pool past this epoch's limit down. Pass `sqrtPriceLimitDownX96` as a price limit. |
| `PoolAlreadyInitialized()` | The pool already exists, so its configuration is final. |
| `PoolNotConfigured()` | The pool was initialized without a configuration for this hook. |

## The callbacks it claims

Uniswap v4 reads a hook's permissions from the low fourteen bits of its own address, which is why deploying one means mining a CREATE2 salt. This hook claims 3 of the fourteen:

- `afterInitialize`
- `beforeSwap`
- `afterSwap`

Mask: `0x10c0`, so every deployment of this hook has an address ending in those bits.

## It says what it is, on-chain

Every hook in this family implements `IHookMetadata`: four view functions that let an indexer, a wallet, a router or an agent identify a hook from its address alone, with no registry in the loop.

```bash
cast call $HOOK "hookName()(string)"    # DrawdownCap
cast call $HOOK "hookVersion()(string)" # 1.0.0
cast call $HOOK "specURI()(string)"     # the machine-readable manifest
cast call $HOOK "hookTags()(string[])"  # risk, circuit-breaker, oracle-free, no-admin
```

The manifest this repository ships as [`hook.json`](hook.json) is what `specURI()` points at.

## Build and test

```bash
git clone --recurse-submodules https://github.com/nirholas/drawdown-cap
cd drawdown-cap
forge build
forge test
```

Foundry 1.7 or newer, Solidity 0.8.26, EVM version `cancun` (Uniswap v4 requires transient storage).

## Deploy

```bash
# Dry run: mines the salt and prints the address without sending anything.
forge script script/Deploy.s.sol --rpc-url $RPC_URL

# For real.
forge script script/Deploy.s.sol --rpc-url $RPC_URL --broadcast --verify
```

Needs a funded deployer on the target chain: `PRIVATE_KEY` in the environment, or `--account` / `--ledger`. See [`docs/deploying.md`](docs/deploying.md).

## Status

**Unaudited.** Built on OpenZeppelin's hook bases and tested against a real `PoolManager`. No third party has reviewed this code. Read "where it does not help" above before putting money behind it.

Not affiliated with Uniswap Labs.

<!-- three.ws:growth -->
## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/drawdown-cap` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/drawdown-cap/issues) or [start a discussion](https://github.com/nirholas/drawdown-cap/discussions)

<!-- /three.ws:growth -->

<!-- nirholas:watermark -->

---

<p align="center">
  Built by <a href="https://github.com/nirholas"><b>nirholas</b></a> · <a href="https://x.com/nichxbt">@nichxbt</a> · <a href="https://github.com/nirholas">github.com/nirholas</a>
</p>

<!-- /nirholas:watermark -->
