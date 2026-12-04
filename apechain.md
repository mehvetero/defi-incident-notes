# ApeChain Native Yield

## What happened

Dec 2, 2026. One ApeChain transaction turned 1 native APE into a balance large enough to bridge 138,000,000 APE to Ethereum. The Ethereum release is real APE. It left ApeCoinStaking, passed through ApeOFTAdapter, and landed on the attacker.

Quit (Yuga) said the bug is in ApeChain's native yield, not in the APE token and not in the bridge. The chain source is not public. I traced the transaction. I have not read the yield code.

## What the trace shows

ApeChain tx `0xee4ab556e8073393ee779d7381fed7528e520bf47f3e4145d56f643ac6cde949`, block 56533726, 18:03:34 UTC. Status 1. From `0x484651FFAcF3f43fC4861b4190b880a4e15f3DB7` to `0x6c2e749eab6930450397b886d0a3347b98ebc60c`. Value sent with the call: 1 APE (`0xde0b6b3a7640000`).

Call trace, `callTracer`:

- Native values step through the powers of two from 1 to 134,217,728 (2^0 through 2^27). That is 28 values.
- 56 `CREATE2`, 56 `SELFDESTRUCT`, 28 reverts with reason `scoped`.
- Each step I looked at is a pair. One call reverts `scoped`, then a `CREATE2` whose `SELFDESTRUCT` pays `0x6c2e749e...` a value twice the previous step.
- Later in the same trace the values 138,000,037 and 130,435,418 appear. They add to 268,435,455, which is 2^28 - 1. I did not see 268,435,456 as a single value.

Same transaction, token `0xe4103e80c967f58591a1d7ca443ed7e392fed862`:

- Mint 138,000,000 from `0x0` to `0x6c2e749e...`
- Burn 138,000,000 from `0x6c2e749e...` to `0x0`

When I read ApeChain after the fact, `0x484651FF...` held 130,438,140 native and 0 of that token. `0x6c2e749e...` held 0 native and 0 of that token. The 2,722 between 130,435,418 and 130,438,140 is not reconciled.

## Ethereum release

Tx `0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6`, block 26544111, 18:04:59 UTC. Status 1. 85 seconds after the ApeChain tx.

APE (`0x4d224452801ACEd8B2F0aebE155379bb5D594381`) transfers inside it:

- 138,000,000 from ApeCoinStaking `0x5954aB967Bc958940b7EB73ee84797Dc8a2AFbb9` to ApeOFTAdapter `0x5182feDE730b31a9CF7f49C5781214B4a99F2370`
- 138,000,000 from ApeOFTAdapter to `0x484651FFAcF3f43fC4861b4190b880a4e15f3DB7`

Both contracts are verified on Ethereum. The adapter's name is ApeOFTAdapter. The staking contract's name is ApeCoinStaking.

From that block through 26547000, APE `Transfer` logs out of the attacker sum to 138,004,209. The wallet had received 6,945 APE earlier the same day (4,627 and 2,318). The extra 4,209 in the outflow is that leftover, not part of the 138,000,000. The attacker's APE balance now is 0.

I did not sum the ETH, WETH, or stablecoins received for those sales. WETH in and out of the attacker over the same block range is 0. Native ETH balance is 0. Nonce is 169.

## The offer

Ethereum tx `0x855562165483cc02efd4e7ff7132947e7a53cc3bcf70725abb115a2be2e842f2`, 19:25:23 UTC, from `0xe2d8761a2a87b06413e39D08C31b683cDD4dF4a4`. The calldata is a message to the attacker. It says Yuga Labs (`0xa858DDc0445d8131daC4d1DE01f834ffcbA52Ef1`) sent it. It names both exploit transactions above.

Terms in that message: return the remaining APE and the sale proceeds to the Yuga safe before 18:00 UTC on Dec 4, 2026. Bounty is 10% in USDC. Returned APE is priced at $0.07171. Cap is 989,598 USDC. 138,000,000 × 0.07171 = 9,895,980, and 10% of that is 989,598. The message's own arithmetic holds. I am not using that price as a market print I checked.

## Key addresses

| Role | Address |
|------|---------|
| Attacker | 0x484651FFAcF3f43fC4861b4190b880a4e15f3DB7 |
| ApeChain contract called | 0x6c2e749eab6930450397b886d0a3347b98ebc60c |
| ApeChain token minted and burned | 0xe4103e80c967f58591a1d7ca443ed7e392fed862 |
| APE | 0x4d224452801ACEd8B2F0aebE155379bb5D594381 |
| ApeCoinStaking | 0x5954aB967Bc958940b7EB73ee84797Dc8a2AFbb9 |
| ApeOFTAdapter | 0x5182feDE730b31a9CF7f49C5781214B4a99F2370 |
| Yuga safe named in the message | 0xa858DDc0445d8131daC4d1DE01f834ffcbA52Ef1 |
| ApeChain tx | 0xee4ab556e8073393ee779d7381fed7528e520bf47f3e4145d56f643ac6cde949 |
| Ethereum release | 0xc3b927a9aa06fb89b865edc21848f3bc9bab878a416326bb7d7c91dcec8de5f6 |
| Bounty message | 0x855562165483cc02efd4e7ff7132947e7a53cc3bcf70725abb115a2be2e842f2 |

## What I learned

The adapter did the boring thing. A message said 138,000,000 had left the other side, and the staking contract paid it. Nothing in that Ethereum transaction checks that ApeChain's native balance was real.

The interesting part is where the balance lived. It was not an ERC-20 balance until the mint-and-burn at the end. It was native, and it doubled inside one transaction by creating an account and destroying it. After EIP-6780 that destroy only sticks if the account was created in the same transaction. This trace is that case, 28 times.

I still don't have the yield source. The `scoped` revert is in the trace and I am not going to guess what it gates. The 2,722 native gap is open. The ETH proceeds are not totaled.
