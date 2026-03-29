# iuniswap

Verbatim copies of the Uniswap V2 Router Solidity interfaces, republished
under their original GPL-3.0 license for use as a Foundry dependency.

## Source

Copied from [Uniswap/v2-periphery](https://github.com/Uniswap/v2-periphery/tree/master/contracts/interfaces):

- `IUniswapV2Router01.sol`
- `IUniswapV2Router02.sol`

## Why V2?

Uniswap V2 is a constant-product AMM (`x · y = k`). This is the same
invariant used by Solid, so arbitrage math between the two pools is
straightforward — no tick ranges, concentrated liquidity, or sqrtPriceX96
to deal with.

The deployed V2 Router on Ethereum mainnet is
[0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D](https://etherscan.io/address/0x7a250d5630B4cF539739dF2C5dAcb4c659F2488D).

## Usage

In `remappings.txt`:

```
iuniswap/=lib/iuniswap/
```

In Solidity:

```solidity
import {IUniswapV2Router02} from "iuniswap/IUniswapV2Router02.sol";
```

## License

The interface files are licensed under GPL-3.0 by Uniswap Labs.
This repository's wrapper (LICENSE) is MIT.
