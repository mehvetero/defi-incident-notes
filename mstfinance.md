# MSTFinance recycle

## What happened

Dec 7, 2026. One BNB Chain transaction pulled MST out of its Pancake pair and then called `sync`. The pair's USDT reserve did not move in that step. A later swap in the same transaction sold MST into the pair and took USDT out.

I counted the transfers. I did not price them in dollars.

## The transaction

Tx `0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea`, block 137969028, 14:14:49 UTC. Status 1. From `0x49161494f91837a5c5F90eCBFB7Cc2009900a26f` to `0x6F3eb9447E45C5Cd510C50bA22891E3A44fa16d2`. Value 0.

The contract that moved the tokens is `0x71B3989Ba97b6539AB2a81482B9a47E61186b68C`. MST is `0x9734885b8C150aDA3a76eFcdB75c5C5e2A7f4Caf`. USDT is `0x55d398326f99059fF775485246999027B3197955`. The pair is `0xa6EFB371BC1411AA791DC66E45a68AD27c6BC7FA`. `token0` is USDT and `token1` is MST. Finance is `0x46d44150161fAB20e93DAeF3CdfBa3296e562CFA`.

Amounts below are the token's own 18-decimal units.

USDT and WBNB came in and the same amounts went back:

- 1,483,832.693165412411274995 USDT from `0x8F73b65B4caAf64FBA2aF91cC5D4a2A1318E5D8C` and back to it. That proxy's implementation today is Moolah.
- 43,903.623141222814786140 WBNB, same address, same round trip.
- 13,552,857.578377477607895399 USDT from Venus USDT `0xfD5840Cd36d94D7229439859C0112a4185BC0255` and back to it.

The pair, in log order:

- The worker sent the pair 14,358,286.469067761725975690 USDT. The pair sent 630,176,519.221804604654301267 MST to `0x21e71E23560Bf1A99a6B6e607B0672BC1679CeF9`. I did not follow that address.
- 678,203.802475128293194704 USDT reached finance through `0x5Ce690da1283A171d61510729bF8619df98F610F`.
- Finance sent the worker 14,888,510.605425371304095616 MST.
- The pair sent finance 68,487,148.784956707998839119 MST. `FinanceRecycled` in the same transaction records that amount twice, requested and transferred. Topic `0xdc3f580e85f20f40b4a3890031fafcd81a4d3df545c018ecda6ad9dba79b6127`.
- The `Sync` before that transfer: USDT reserve 16,410,221.592238092031844355, MST reserve 68,637,562.989209576535381173.
- The next `Sync`: USDT reserve still 16,410,221.592238092031844355, MST reserve 150,414.204252868536542054. The MST reserve fell by 68,487,148.784956707998839119. That is the recycled amount.
- The worker then sent the pair 13,000,536.230182602263006236 MST. The pair sent the worker 16,222,064.409575012116257247 USDT. The following `Sync` shows the USDT reserve down by that same amount, to 188,157.182663079915587108.

USDT transfers into the pair sum to 14,850,328.047383219789859131. USDT transfers out of the pair sum to 16,222,064.409575012116257247. Net out of the pair: 1,371,736.362191792326398116 USDT.

After the loans were paid back, the worker sent 1,185,474.138032122097086853 USDT to `0x1F4D51aA1ed35510e9a35AA7199c1D37fC56907F`. I stopped there.

## The function

MST's current implementation is `0x336687B90A60612f2928ba16fC8C7e22bC3215f7`. Sourcify has an exact runtime match, verified Dec 1, 2026. Finance's current implementation is `0xbDD8e0d92119B3c629a0Af11fAc5E8b446a14eD6`, same date, same kind of match. I could not read either proxy's implementation slot at block 137969028. The public nodes I used do not serve that state. What follows is the source that matches the bytecode the proxies point at now.

`officialPair()` on the MST proxy returns the pair above. `finance()` returns the finance contract above. `recycle` reverts unless `msg.sender` is `finance`.

```solidity
function recycle(uint256 requested) external onlyFinance returns (uint256 actual) {
    uint256 poolM = balanceOf(officialPair);
    if (requested == 0 || requested >= poolM) return 0;
    actual = requested;
    PoolRead memory before = _checkpointSettled(poolM);
    super._update(officialPair, finance, actual);
    principalUSDT[finance] += _spot(actual, before.bookedU, before.bookedM);
    observedPair.sync();
    _checkpointSettled(balanceOf(officialPair));
    emit FinanceRecycled(requested, actual);
}
```

`observedPair` is set from `officialPair`, and only if that pair's `token0` is USDT and `token1` is this token. `sync` is the pair's `sync`. It writes the pair's current balances into the reserves. The MST has already been transferred out, and no USDT moved in that step, so the USDT reserve stays and the MST reserve drops.

The finance payout path calls it with the MST it just accounted as consumed:

```solidity
uint256 consumed = payout.sold + payout.tokens;
if (consumed != 0 && mst.recycle(consumed) != consumed) revert FinanceRefillShortfall();
```

`recycle` returns 0 when `requested` is the whole pool balance or more. The caller then reverts. A successful call has to leave some MST in the pair. This one left 150,414.204252868536542054. That check does not require the USDT reserve to change.

## What I did not read

I did not reconstruct the quote that turned the USDT reaching finance into the MST finance paid the worker. After a swap in the same block, `prices()` does not take the new spot unless the pair's last update is already five minutes old. The stored observations are what I would need, and I did not read them at this block.

I did not follow `0x21e71E23560Bf1A99a6B6e607B0672BC1679CeF9` or `0x1F4D51aA1ed35510e9a35AA7199c1D37fC56907F`. I did not read any later transaction. I did not check when `buyOpen` and `sellOpen` changed. Both read false when I called them.

## Key addresses

| Role | Address |
|------|---------|
| Transaction sender | 0x49161494f91837a5c5F90eCBFB7Cc2009900a26f |
| Contract called | 0x6F3eb9447E45C5Cd510C50bA22891E3A44fa16d2 |
| Worker | 0x71B3989Ba97b6539AB2a81482B9a47E61186b68C |
| MST | 0x9734885b8C150aDA3a76eFcdB75c5C5e2A7f4Caf |
| MST implementation read | 0x336687B90A60612f2928ba16fC8C7e22bC3215f7 |
| USDT | 0x55d398326f99059fF775485246999027B3197955 |
| Pair | 0xa6EFB371BC1411AA791DC66E45a68AD27c6BC7FA |
| Finance | 0x46d44150161fAB20e93DAeF3CdfBa3296e562CFA |
| Finance implementation read | 0xbDD8e0d92119B3c629a0Af11fAc5E8b446a14eD6 |
| USDT and WBNB source | 0x8F73b65B4caAf64FBA2aF91cC5D4a2A1318E5D8C |
| Venus USDT | 0xfD5840Cd36d94D7229439859C0112a4185BC0255 |
| Bought MST recipient | 0x21e71E23560Bf1A99a6B6e607B0672BC1679CeF9 |
| USDT recipient after repayment | 0x1F4D51aA1ed35510e9a35AA7199c1D37fC56907F |
| Transaction | 0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea |

## What I learned

`sync` does not care why the balance changed. `recycle` is allowed to take the pair's MST, any amount below the full balance, and then tell the pair to treat the new balances as reserves. The USDT stays where it was. The next swap is against that reserve.
