# Smart Contract Security Audit Lab

Hands-on smart contract security auditing: vulnerable contracts are attacked,
documented, fixed and re-verified with a professional audit report.

## Contents

- `contracts/` - paired vulnerable / secure Solidity contracts
  - `BatchTokenTransfer` / `BatchTokenTransferSecure`
  - `EtherVault` / `EtherVaultSecure`
  - `LendingPoolOracle` / `LendingPoolSecure`
  - `MultiSigTreasury` / `MultiSigTreasurySecure`
  - `SignatureReplay` / `SignatureReplaySecure`
- `test/` - Foundry exploit & regression tests
- `AUDIT_REPORT.md` - full audit report (findings, severity, PoC, fixes)
- `server/` + `src/` - web UI for browsing the report

## Tooling

Foundry · Slither · Hardhat · Remix · OpenZeppelin · Chainlink Oracles ·
OWASP Smart Contract Top 10 · SWC Registry

## Methodology

1. Static analysis (Slither)
2. Manual review against OWASP SC Top 10 / SWC Registry
3. Exploit proof-of-concept on the vulnerable version (Foundry)
4. Fix + regression test on the secure version
5. Document findings with severity ratings in `AUDIT_REPORT.md`

```bash
forge build
forge test
```

## Findings covered

Reentrancy · access control · oracle manipulation · signature replay ·
multi-sig bypass · unsafe ERC20 handling

## Author

Yusuf Usmonov - [github.com/Yusuf2236](https://github.com/Yusuf2236)
