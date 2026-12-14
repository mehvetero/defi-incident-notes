# DeFi Incident Notes

Personal notes from studying DeFi security incidents. Each file covers one incident with what happened, root cause, and what I learned.

## Index

| Incident | Date | Loss | Root Cause | File |
|----------|------|------|------------|------|
| Euler Finance | Mar 2023 | $197M | Donate + self-liquidation | [euler.md](euler.md) |
| Curve Pool Reentrancy | Jul 2023 | ~$70M | Vyper compiler bug | [curve-reentrancy.md](curve-reentrancy.md) |
| Radiant Capital | Oct 2024 | $50M | Developer device compromise | [radiant.md](radiant.md) |
| Bybit | Feb 2025 | $1.5B | Safe frontend supply chain | [bybit.md](bybit.md) |
| Cetus Protocol | May 2025 | $260M | Math overflow in concentrated liquidity | [cetus.md](cetus.md) |
| Typus Finance | Oct 2025 | $3.44M | Oracle `update_v2` missing assert on auth check | [typus.md](typus.md) |
| Aftermath Finance | Apr 2026 | $1.14M | Negative integrator fee — signed integer boundary | [aftermath.md](aftermath.md) |
| Drift Protocol | Apr 2026 | $285M | 6-month social engineering + durable nonces | [drift.md](drift.md) |
| Scallop sSUI Spool | Apr 2026 | $142K | Uninitialized `last_index` in deprecated V2 spool — 17-month-old callable package | [scallop.md](scallop.md) |
| BlueMove DEX | Jul 2026 | ~$528K | Cross-version reserve desync — V1/V-latest write different values to shared `reserve_x` | [bluemove.md](bluemove.md) |
| Term Finance | Aug 2026 | $8.5M | Governance takeover — $951 bought 90.66% voting power, drained vaults through legitimate proposals | [term-finance.md](term-finance.md) |
| rsETH Safe | Sep 2026 | $7.73M | Custom Safe module authorization bypass — MEV bot front-ran attacker | [rseth-safe.md](rseth-safe.md) |
| ApeChain | Dec 2026 | 138M APE | Native yield doubled via CREATE2/SELFDESTRUCT; adapter paid the message | [apechain.md](apechain.md) |
| MSTFinance | Dec 2026 | 1,371,736.362191792326398116 USDT | `recycle` pulls MST from the pair, then `sync` | [mstfinance.md](mstfinance.md) |
| Hylo | Dec 2026 | 1,045,920.659716 hyUSD, one swap | `true_price` is stake-pool lamports over supply | [hylo.md](hylo.md) |

## Observations

After covering incidents from 2023 to 2026, the pattern is clear:

**Smart contract logic bugs are declining. Operational security failures are the primary attack surface for >$50M exploits.**

Every single >$100M exploit since mid-2024 involved either:
1. Key compromise (social engineering → developer device → signing key)
2. Vendor supply chain (compromised frontend, compromised dependency)
3. Operational trust (fake business relationships, insider threats)

The smart contract itself was fine in Radiant, Bybit, and Drift. The attack bypassed the contract entirely.

For Cetus ($260M), it was a genuine math bug — but notably the first major one on Sui, a chain whose marketing emphasized "safety by construction." Typus ($3.44M) and Aftermath ($1.14M) followed on Sui — both smart contract bugs, both in modules excluded from or added after the audit.

Scallop ($142K) and BlueMove ($528K) form a pair: both exploited deprecated package versions that remained callable on Sui. Scallop's was an uninitialized variable in a 17-month-old spool contract. BlueMove's was a storage relocation that left two versions writing different values to the same accounting field. Different bugs, same root cause: old code sharing mutable state with new code.

The pattern within Sui specifically: the audited core is solid; the unaudited periphery (oracles, integrator configs, late-added modules, **deprecated packages**) is where the money leaves. Five Sui incidents, and the last two share a vulnerability class that is unique to Sui's upgrade model — deprecated-but-callable code.

I am spending more time on upgrade-safety patterns now. The deprecated-package class is becoming the Sui-specific analog of the proxy-storage-collision class on EVM.

Term Finance ($8.5M, Aug 2026) is the first non-Sui, non-smart-contract-bug entry here. It earns its place because the attack class — governance takeover via thin token markets — is not chain-specific. Any protocol that gates vault control behind a governance vote with low participation is carrying the same risk. The code was clean; the electorate was empty. $951 bought the country.

rsETH Safe ($7.73M, Sep 2026) is the second EVM entry here and the first where the attacker lost to an MEV bot. The vulnerability — a Safe module authorization bypass — is straightforward. The setup is what matters: $7.73M behind a 1-of-3 Safe with custom modules whose source code was never published. The module had full execution rights on the Safe. One authorization bug and the entire balance drains atomically. Safe modules are as powerful as the Safe itself, and unverified modules holding millions are a class of operational risk that doesn't get enough attention.

ApeChain (Dec 2026) is the next EVM entry. 138,000,000 APE left ApeCoinStaking through ApeOFTAdapter. The adapter was not the bug. The balance behind the message was native, and the call trace steps it from 1 to 2^27 with CREATE2 and SELFDESTRUCT. Quit says the bug is ApeChain's native yield. The chain source is not public, so that part stays his account. The Ethereum release is what I checked. I did not total the ETH from the sales.

MSTFinance (Dec 7, 2026) is one BNB Chain transaction, `0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea`. `recycle` moves MST from the official pair to finance and calls `sync`. The next `Sync` keeps the USDT reserve and drops the MST reserve by the recycled amount, 68,487,148.784956707998839119. USDT transfers out of the pair net to 1,371,736.362191792326398116. I did not price that in dollars, and I did not read the oracle observations that sized the MST payout.

Hylo (Dec 11, 2026) is two Solana transactions in slot 480366615. The first sends 192,485.975076213 SOL to the hyloSOL reserve. The second calls `UpdateStakePoolBalance`, deposits 297,231 SOL, and `SwapLstToUsdc` takes 131,106 hyloSOL for 9,163,650.965420 USDC. `AbsorbLoss` in that swap burns 1,045,920.659716 hyUSD. `true_price` in hylo-core 2.7.7 divides the stake pool's lamports by its token supply. The July audit quotes that call in `swap_lst_usdc` and quotes `update_price` leaving the stored price in place for the rest of the epoch. The exchange program was last deployed Nov 4, 2026. I did not match the binary to either source, I did not read `price_sol` at the slot, and I did not sum the later transactions.

A side note from running a linter against three published MoveBit audit reports (Bucket, Scallop, NAVI — 42 findings total): roughly 79% of what the auditors flagged was business logic, design flaws, and state-ordering bugs that no syntax-level tool can reach. The remaining 21% — mostly access control and arithmetic checks — overlaps with what a machine catches. The interesting column is the reverse: the tool surfaced arithmetic sites (unchecked multiplication, missing zero-guards, unsafe downcasts) the reports did not mention. On Move, these are availability risks rather than fund-loss risks, because the VM aborts on overflow instead of wrapping. Different severity class from the same pattern on EVM, but still worth finding before someone hits them in production.











