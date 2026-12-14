# hyloSOL stake-pool price

## What happened

Dec 11, 2026. Slot 480366615, 22:16:29 UTC. Wallet `7FLVBYpdyw8oXjzRSjAGKwfzumE5GjY6y9WM5xqMFoXE`. The first transaction in the slot sends SOL to the hyloSOL stake pool reserve. The next one updates the stake pool, deposits SOL, and swaps hyloSOL for USDC. That swap burns hyUSD.

I counted those two transactions. I did not price them in dollars.

## The transactions

Both succeeded. They are transactions 53 and 54 in the slot.

`4dmEz8gnRSzfTBxCioZ7c1jwsA4jVkNqpgNGUPWJkQ2uxcpBhxTUtfmVg5a5dBg43xLJBhiLFCogD7XaeqRzzBtN`

The wallet transferred 192,485.975076213 SOL to `rz5G8P4tMbUS9NjwJbbbWMZqrCWEZGV3VmkNdNSn7s9`. That account is the reserve on the stake pool instruction in the next transaction. This transaction does not mint hyloSOL for that transfer.

The same transaction splits stake account `CyFfp1mRFSmxak9xnheNGCpVZG5964rCzN43ZtrvtYxi` three times under authority `2C9aTiNL6VyrPhFKspZC8BY9JeL3j4RtkPP2e4PrVAwP`, 64,097.845668283 SOL each. `3rBnnH9TTgd3xwu48rnzGsaQkSr1hR64nY71DrDt6VrQ` then sends the wallet 63,476.340563939, 62,959.336289589, and 62,443.498684052 SOL. Those three sum to 188,879.175537580 SOL. Another 1,707.182000534 SOL from that account goes to `EeQmNqm1RcQnee8LTyx6ccVG9FnR8TezQuw2JXq2LC1T`.

`2WqFMpXzFYpkFyEaimmNz9ZCEhwP5swWQWt63Zs3ftkbvud6BM8XQehZ3a6yVjTrXCD3Vhi4ipgR39QcQQmjtXsk`

The log starts with `UpdateStakePoolBalance` on program `SPMBzsVUuoHA4Jm6KunbsotaahvVikZs1JyTW6iJvbn`, then `DepositSol`. The wallet sends the same reserve 297,231 SOL. The stake pool mints 241,346.949821503 hyloSOL to `EgAhFJKWejwtCGkrGWT7F4w4FgsyNKnL1tbxR9TKarHv` and 120.733841832 hyloSOL to `9mh4Y84YRaaT3EWdoEpkjZ2EVGycYmxvjuJ9krvGzAQx`. The mint authority on both is `2C9aTiNL6VyrPhFKspZC8BY9JeL3j4RtkPP2e4PrVAwP`. The mint is `hy1oXYgrBW6PVcJ4s6s2FKavRdwgWTXdfE69AxT7kPT`.

241,346.949821503 plus 120.733841832 is 241,467.683663335 hyloSOL. 297,231 divided by that is 1.230934903961776928 SOL per hyloSOL, dropping the rest of the fraction. That is the rate this deposit paid. I did not read `total_lamports` or `pool_token_supply` from the stake pool account.

The next Hylo instruction in the log is `SwapLstToUsdc`, program `HYEXCHtHkBagdStcJCp3xbbb9B7sdMdWXFNj6mdsG4hn`. Its account list matches the published `swap_lst_to_usdc` order. Account 16 is the hyloSOL mint above. Account 18 is `5YMkXAYccHSGnHn9nob9xEvv6Pvka9DZWH7nTbotTu9E`. hylo-idl 2.7.7 derives that mint from the seed `hyUSD` on this program. I derived the same address.

Inside that instruction:

- 131,106 hyloSOL moves from `EgAhFJKWejwtCGkrGWT7F4w4FgsyNKnL1tbxR9TKarHv` to vault `7VNBQCDKt4cxLWW51suV8a6VAYC4R66CfyySiYJek7Rj`.
- 9,163,650.965420 USDC moves from `5ykRvDpEXwKEdoE6yfZ45zeuZ62CcRQRUoZoye4tTJd7` to `HTX6WVZ1eXMksT9ww3z2wTrnmaFRSP1giuR5ymdpaReL`. USDC is `EPjFWdd5AufqSSqeM2qN1xzybapC8G4wEGGkZwyTDt1v`.
- `AbsorbLoss` on `HysTabVUfmQBFcmzu1ctRd1Y1fxd66RBpboy1bmtDSQQ` burns 1,045,920.659716 hyUSD from `EqozKyMj7FVnLHc2cJj3VC25aBr4AhVh1cGM2WDajGe9`. The burn authority is `5YrRAQag9BbJkauDtJkd1vsTquXT6N46oU8rJ66GDxHd`. On the swap's account list that token account is the stablecoin pool, and that authority is the pool authority.

## The function

`SplStakePool::true_price` in hylo-core 2.7.7, published Dec 3, 2026:

```rust
pub fn true_price(&self) -> Result<LstSolPrice, CoreError> {
    let price = SplStakePool::true_price_inner(
        self.total_lamports,
        self.pool_token_supply,
    )
    .ok_or(CoreError::StakePoolDivByZero)?;
    Ok(LstSolPrice::new(price.into(), self.last_update_epoch))
}
```

`true_price_inner` returns `total_lamports.mul_div_floor(one, pool_token_supply)` when the supply is not zero. The price is tagged with `last_update_epoch` from the stake pool account.

The exchange program's program-data account was last deployed at slot 465473117, 22:41:34 UTC on Nov 4, 2026. That is before hylo-core 2.7.7. I did not diff the binary against the crate.

Accretion's July 2026 report A26HYL1 prints the call it says is in `swap_lst_usdc` at commit `4669205bc719e21b2126bfa553732ea1c68683ef`:

```rust
let stake_pool = SplStakePool::from_bytes(&pool_state.data.borrow())?;
let true_price = stake_pool.true_price()?;
let adjusted_lst_sol_price =
    true_price.adjust_price(lst_header.rebalance_fee()?)?;
```

The report shows that twice in the function. Finding ACC-M1 is marked acknowledged. I could not fetch the file at that commit.

The same report prints `update_price` at commit `6f53f619e61b009acbe3d631a7d463b0c5544e0f`. A newer epoch stores the new price. The same epoch returns the old one:

```rust
match this_epoch.cmp(&self.price_sol.epoch) {
    Ordering::Greater => {
        self.prev_price_sol = self.price_sol;
        self.price_sol = LstSolPrice::new(new_price.into(), this_epoch);
        Ok(*self)
    }
    Ordering::Equal => Ok(*self),
    Ordering::Less => Err(LstPriceEpochsInvalid.into()),
}
```

Finding ACC-I1 is marked acknowledged, with the note that the intra-epoch difference was treated as small. I could not fetch that file either, and I did not show these lines in the November binary.

## What I did not read

I did not read the stake pool account at slot 480366615, so I did not compute the rate from `total_lamports` and `pool_token_supply`. The 1.230934903961776928 figure is the deposit in the second transaction, which runs after `UpdateStakePoolBalance`. I did not read `LstHeader.price_sol` at that slot.

I did not read the handler that mints or redeems the levercoin, so I am not saying which price that path loads. The levercoin mint in this transaction is `4sWNB8zGWHkh6UnmwiEtzNxL4XrN7uK9tosbESbJFfVs`. Deriving seed `xSOL` on the exchange program does not give that address.

I did not follow the USDC that left the vault. I did not sum the other transactions in this slot, or the ones after it.

## Key addresses

| Role | Address |
|------|---------|
| Wallet | 7FLVBYpdyw8oXjzRSjAGKwfzumE5GjY6y9WM5xqMFoXE |
| Exchange | HYEXCHtHkBagdStcJCp3xbbb9B7sdMdWXFNj6mdsG4hn |
| Earn pool program | HysTabVUfmQBFcmzu1ctRd1Y1fxd66RBpboy1bmtDSQQ |
| Stake pool program | SPMBzsVUuoHA4Jm6KunbsotaahvVikZs1JyTW6iJvbn |
| Stake pool | hy1oDeVCVRDGkxS26qLVDvRhDpZGfWJ6w9AMvwMegwL |
| Reserve | rz5G8P4tMbUS9NjwJbbbWMZqrCWEZGV3VmkNdNSn7s9 |
| hyloSOL mint | hy1oXYgrBW6PVcJ4s6s2FKavRdwgWTXdfE69AxT7kPT |
| hyUSD mint | 5YMkXAYccHSGnHn9nob9xEvv6Pvka9DZWH7nTbotTu9E |
| hyloSOL vault | 7VNBQCDKt4cxLWW51suV8a6VAYC4R66CfyySiYJek7Rj |
| hyUSD pool | EqozKyMj7FVnLHc2cJj3VC25aBr4AhVh1cGM2WDajGe9 |
| First transaction | 4dmEz8gnRSzfTBxCioZ7c1jwsA4jVkNqpgNGUPWJkQ2uxcpBhxTUtfmVg5a5dBg43xLJBhiLFCogD7XaeqRzzBtN |
| Swap transaction | 2WqFMpXzFYpkFyEaimmNz9ZCEhwP5swWQWt63Zs3ftkbvud6BM8XQehZ3a6yVjTrXCD3Vhi4ipgR39QcQQmjtXsk |

## What I learned

`true_price` is the stake pool's lamports divided by its token supply, tagged with the pool's own last update epoch. `update_price`, in the audit excerpt, does not write `price_sol` again until the epoch changes. The swap instruction I read is the one the report says calls `true_price`. I have not shown that the deployed program still does.
