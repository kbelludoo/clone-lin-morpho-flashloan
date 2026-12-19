# clone-lin-morpho-flashloan

Experimental **LIN** clone of Morpho Blue `flashLoan` leftover
(uint64-scale zero leftover of `assets!=0` `ZERO_ASSETS` unlike supply leftover of
`exactlyOneZero`;
market leftover of no `lastUpdate`/`MARKET_NOT_CREATED`;
onBehalf leftover of no `onBehalf`;
anyone leftover of no `isAuthorized` unlike `withdrawCollateral`;
accrue leftover of skip `_accrueInterest` like `supplyCollateral`;
shares leftover of no share conversion;
always-callback leftover of ALWAYS `onMorphoFlashLoan` unlike supply leftover of
`data.length>0`;
token leftover of arbitrary token with no `ZERO_ADDRESS`;
cash leftover of `cash>=assets` then sandwich restore).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [morpho-org/morpho-blue](https://github.com/morpho-org/morpho-blue) `a4e7e59d1260200a3e40ada6de1a4414d151ac25`
  - `src/Morpho.sol` sha256 `bc0f0e49d54ccc94557b20b1a1d962f6b64bb3cd7c57c1e74f76e51a47ffa0f6` blob `ab064b646bf161b1510e2575a99412cdc2a43ebb` (GPL-2.0-or-later)
  - This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_morpho_flashloan.lin`](src/lin_morpho_flashloan.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/morpho_flashloan_c11.c`](test/oracles/morpho_flashloan_c11.c)
- **Transpitable kernel:** [`test/oracles/morpho_flashloan_kernel.c`](test/oracles/morpho_flashloan_kernel.c)
- **Proofs (lin-open only):** `examples/morpho_flashloan/` and `make morpho-flashloan-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256/uint128/mapping/Yul/keccak/ecrecover/unchecked/address/onlyOwner/msg.sender/emit/onMorphoFlashLoan/safeTransfer. Not a production Morpho Blue flash-loan path.

Named goldens (uint64-scale leftover of `flashLoan`):

| id | leftover of | result |
|---|---|---|
| zero(0) | ZERO_ASSETS | **1** |
| zero_ok(1000) | assets path | **1** |
| market_ok() | no MARKET_NOT_CREATED | **1** |
| onb_ok() | no onBehalf | **1** |
| anyone_ok() | no isAuthorized unlike withdrawCollateral | **1** |
| accrue() | skip _accrueInterest unlike withdrawCollateral | **0** |
| uses_shares() | no share conversion | **0** |
| always_cb() | ALWAYS onMorphoFlashLoan unlike supply data.length>0 | **1** |
| token_ok(0) | no ZERO_ADDRESS on token | **1** |
| cash_ok(10000,1000) | cash>=assets | **1** |
| cash_ok(999,1000) | insufficient cash | **0** |
| repay_ok(1000,1000) | exact repay | **1** |
| repay_ok(1000,999) | underpay | **0** |
| ok(10000,1000,1000) | first flashLoan | **1** |
| next(10000,1000,1000) | cash sandwich restore | **10000** |
| next(1000,1000,1000) | exact cash restore | **1000** |
| is_cash(10000) | Morpho still holds cash | **1** |
| host I64MIN | uint256 | **ok=0** |

cash, assets and repaid are function arguments
(Solidity uses `IERC20(token).safeTransfer`, `IMorphoFlashLoanCallback.onMorphoFlashLoan`,
`safeTransferFrom`, `address token`, `uint256`, `bytes calldata`, and `emit`).
Distinct from `supplyCollateral` leftover of skip accrue + anyone + `coll+=assets`
(`clone-lin-morpho-supplycoll`),
`withdrawCollateral` leftover of `ZERO_ASSETS` + isAuthorized + CALL accrue + `_isHealthy`
(`clone-lin-morpho-withdrawcoll`),
`withdraw` leftover of `exactlyOneZero` + `toSharesUp`/`toAssetsDown`
(`clone-lin-morpho-withdraw`),
`supply` leftover, `borrow` leftover, `repay` leftover,
`createMarket` leftover, `setFee` leftover, `_accrueInterest` leftover,
liquidate leftover LIF/isHealthy/seize, liquidate leftover bad-debt,
MathLib leftover, AdaptiveCurveIRM leftover, and SharesMathLib leftover.

## Reproduce proofs (in lin-open)

```
make morpho-flashloan-proof
```

## Not claimed

uint256 / uint128 / mapping / Yul / keccak256 / ecrecover / unchecked /
`address` / `onlyOwner` / `msg.sender` / `emit` / `onMorphoFlashLoan` /
`safeTransfer` / `safeTransferFrom`. LIN replacing Morpho or the EVM. TVL or dollar savings.
zk soundness.
