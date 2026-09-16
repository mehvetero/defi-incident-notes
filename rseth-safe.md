# rsETH Safe Module Exploit

## What happened

Sep 15, 2026. A Gnosis Safe wallet holding ~2,900 aEthrsETH (~$7.73M) on Ethereum was drained through an authorization bypass in two custom modules attached to the Safe.

The attacker built the exploit and submitted it to the public mempool. An MEV bot called Yoink saw the pending transaction, copied the calldata, and front-ran it in the same block. The attacker showed up an hour later and scraped about 174 aEthrsETH in leftovers.

Kelp DAO (the rsETH issuer) froze the Yoink recipient address within hours. rsETH backing and Kelp's own contracts were not affected — the vulnerability was in the user's Safe modules, not in Kelp.

## Root cause

The Safe had two custom modules enabled:
- `0xDcDc4ef8C992E75bb0F300536CD93E601c8882AB` (7 ExecutionFromModuleSuccess events in the exploit TX)
- `0xeA18B13d11f705a68F0954f637949e1eaA7AC4ca` (1 event)

Safe modules can execute transactions on a Safe without requiring owner signatures — that's their intended purpose. The bug was in the modules' own authorization logic. SlowMist identified a multicall function where calling with `target = address(this)` caused the inner `_isAuthorized` check to pass because `msg.sender` became the module itself.

The Safe was configured as 1-of-3 (one signature out of three owners required). Module source code is not published on Etherscan.

## Timeline

- 04:38:47 UTC — Yoink TX lands in block 25980525. 2,900 aEthrsETH leaves the Safe.
- 05:43–05:58 UTC — Attacker (0x2f7e14...) deploys 4 contracts, scrapes ~174 aEthrsETH in small amounts.
- 05:51 UTC — Attacker sends 10 ETH to Tornado Cash.
- Post-exploit — Safe owners remove both modules. Kelp freezes Yoink recipient (0xC70f00...).

## Money flow

aEthrsETH left the Safe → entered Uni V4 via Permit2 → helper contract (0x10605e...) unwrapped aToken through Aave → 2,900 rsETH → Yoink executor → 2,882.37 rsETH to Yoink wallet, 17.63 rsETH to Uni V4 as fee.

## Key addresses

| Role | Address |
|------|---------|
| Victim Safe | 0x40E93a52F6Af9fCD3b476aeDADD7FeABD9f7AbA8 |
| Module (primary) | 0xDcDc4ef8C992E75bb0F300536CD93E601c8882AB |
| Module (secondary) | 0xeA18B13d11f705a68F0954f637949e1eaA7AC4ca |
| Attacker | 0x2f7e143e27f2fa26ef3b8ac72698f1d321422f67 |
| Yoink MEV bot | 0xFDe0d1575Ed8E06FBf36256bcdfA1F359281455A |
| Yoink recipient | 0xC70f00CD7E461686b04B0E912E309becA8b80ea0 |
| Exploit TX | 0x0e7680b06cb8a6f86c149d9ba90d98e3d334e7b072dde03909d43fcfd98a8705 |

## What I learned

The interesting part isn't the multicall trick — it's the setup. $7.73M behind a 1-of-3 Safe with custom modules whose source isn't even published. The modules had full execution rights. One bug in authorization logic and everything drains in a single transaction.

Safe modules are powerful by design. That power is the risk. If you attach a module to a Safe holding real money, the module's security is the Safe's security. Unverified source on a module holding millions is asking for exactly this.

The MEV angle is a footnote that became the headline. The attacker lost everything to a bot that copied their homework. The actual vulnerability — module authorization bypass — would have worked the same way whether Yoink existed or not.
