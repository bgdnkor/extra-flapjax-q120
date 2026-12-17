wallet=0xe83C8CA2Ef123341fCB77320dd8d93d3eB2B644a
uncovered_tx=0x6315f786cbf2203362c9181e55d924b4bbe1d37311f0d19ffed0add79d9775c6
handle=bgdnkor
src=taskmarket
audit_page=https://github.com/bgdnkor/extra-flapjax-q120

# FlapJax Series 3 Q120 — Treasury Outflow Audit (12-11 COT)

- **Handle:** `bgdnkor`
- **Source:** `src=taskmarket`
- **Token:** FLAPJAX `0x90c8889f428F9Ebb77BB8f15CAD3a50a9aC680df` (BSC, 18 decimals)
- **Treasury:** `0x7C34E9e21eE28A49Ff0b84B61774119E6633359f`
- **Window:** 2026-12-11 00:00:00 → 24:00:00 COT (UTC-5) = 2026-12-11 05:00:00 → 2026-12-12 05:00:00 UTC
- **Block window checked:** 138662580 → 138854475
- **Uncovered tx:** `0x6315f786cbf2203362c9181e55d924b4bbe1d37311f0d19ffed0add79d9775c6`

## Method (chain-only)

1. Treasury nonce at block 138662579 is **1350**; at block 138854475 it is **1353**. That proves exactly **3** outbound transactions from the treasury in the window (nonces 1350–1352).
2. Located each nonce's block by binary-searching historical `eth_getTransactionCount`, fetched the tx/receipt, and decoded FLAPJAX `Transfer` logs.
3. For each recipient, found the first block where its BNB balance became > 0 via archive `eth_getBalance` binary search, then identified the first BNB sender in that block.

## Treasury outflows

| Nonce | Tx hash | Block | Time (COT, UTC-5) | Recipient | Amount (FLAPJAX) |
|---:|---|---:|---|---|---:|
| 1350 | `0xa31e7d35ef8d315a465d13d7c6ad5e4cfc55dbd7d052abe03f0221d1a0f5636c` | 138694093 | 2026-12-11 03:56:36 | `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | 24999.999999999996362021 |
| 1351 | `0x72ea52e66d98e1bfcec9b59bff6799df6e42691e2fb830445af462cb9e80c84a` | 138819469 | 2026-12-11 19:37:19 | `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | 24999.999999999996362021 |
| 1352 | `0x6315f786cbf2203362c9181e55d924b4bbe1d37311f0d19ffed0add79d9775c6` | 138819479 | 2026-12-11 19:37:23 | `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | 24999.999999999996362021 |

## First BNB funder per recipient

| Recipient | First BNB funder | First funding block | First funding time (UTC) | BNB |
|---|---|---:|---|---:|
| `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6` | `0x7c34e9e21ee28a49ff0b84b61774119e6633359f` | 137527805 | 2026-12-05 07:04:15 | 3e-05 |
| `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c` | `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142` | 132005597 | 2026-11-06 12:04:40 | 0.000193009353538407 |
| `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` | **none** (balance 0, nonce 0, no code) | — | — | 0 |

Treasury's own first BNB funder: `0x5ba434b40be6cfc7033bf8d4545320fa609a4268` (block 123473817, 2026-09-23 01:03:46 UTC).

## Operator groups (by first BNB funder)

- **Group 1:** first funder `0x7c34e9e21ee28a49ff0b84b61774119e6633359f`; recipients: `0xaf7f0f0fe64e4304a6e48f89b714b21746f0c0f6`
- **Group 2:** first funder `0xa5a5491bca93dd4c076e4906e79e7673f4a5a142`; recipients: `0xa15c58e7008fc7a0331cfcc86a28af99fd21b93c`
- **Group 3:** first funder **none** (never funded with BNB); recipients: `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c`

**Distinct operator groups implied: 3** (3 recipients across 3 first-funder groups).

## Uncovered receipt check

- Uncovered tx: `0x6315f786cbf2203362c9181e55d924b4bbe1d37311f0d19ffed0add79d9775c6`
- Recipient `0x97cd18b8bbb629b17675d868259ea84c0a2a5a9c` has BNB balance 0, nonce 0 and no code at block 139882466: it received FLAPJAX without ever sending a transaction, so no first BNB funder exists.

## Summary

- **Total sent:** **75000.000000000000000000 FLAPJAX** (raw `75000000000000000000000`)
- **Distinct recipients:** **3**
- **Distinct operator groups:** **3**
- **Uncovered transfers (no BNB funder):** 1
