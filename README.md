# ETH ⇄ QL1 Bridge — Hyperlane (signer-based)

**Status (2026-12-07): contracts deployed and verified on both chains on
2026-12-03. NOT in public operation.** This bridge is in a private trial
run with the operator's own funds only. The validator agent and relayer
are not running yet, the reserves are essentially empty, and no transfer
has been delivered. **Do not send funds to these contracts expecting a
bridge transfer.**

A two-way bridge between Ethereum and QL1 for the 9 tokens the old bridge
carried — USDT, USDC, DAI, WETH, CAW, OSAK, DOGS, SLACK, xFUND — using the
same token on both sides. The design is lock-and-release: tokens locked on
one chain release the same token on the other. There is no wrapped or
successor token, and the bridge does not mint.

Cross-chain messages use Hyperlane. Delivery is verified by a
MessageIdMultisig ISM — **signer-based**: named signers attest to
messages. This form has approvers by design; it is distributed operation,
not an approver-less system. The approver-less ZK light-client design is
a separate project with its own status
([eth-ql1-bridge](https://github.com/QL1-Infinite42-Guppy-Histoire/eth-ql1-bridge)).

Funds never pass through an operator wallet: deposits go straight into
the vault, and payouts go from the vault directly to the recipient.

## Contracts

| | Ethereum (domain 1) | QL1 (domain 766) |
|---|---|---|
| Vault | `0xF993dBA1D451716E5620a445c766d515EeEcAC3a` | same |
| IGP | `0x3f6325b29c44bC3bbbf6D003E08c20fcF503AE25` | same |
| ISM | `0x0f23D32c4fD753CB652e5564051fbe94C434725b` | `0x893200fb3FF336F483712d96753d79d4886Ff50E` |
| Gas oracle | `0x4EB9317652d7F6199b4662B0436d6Cc788F65942` | same |
| Helper | `0x11Fa403AAd50f96354032c60341E14cb2f3425B1` | same |

The QL1 side uses the existing permissionless Hyperlane mailbox already
deployed on QL1 (not deployed by this project). Accepted dependency: that
mailbox's operator can change its hook settings, which affects
QL1-outbound fees and routing only — not recipient verification.

## Configuration (verified by read-back after deployment)

- **ISM: 1-of-1** — one signer, threshold 1. The signer set can only be
  changed by the current signers themselves (threshold approval); there
  is no external admin key. Any expansion of the signer set is a future
  decision and has not been made.
- **Governance** of the vaults and IGP is the deployer. **Not renounced.**
  Renouncement is the planned final step and has not happened.
- 9 pairs enabled in both directions. No per-transaction cap and no
  daily cap. Minimum deposit is the smallest unit (xFUND: 0.0000001).
  The effective payout limit is the destination vault's reserve.
- **Fees:** no bridge fee. The sender pays only the Hyperlane IGP relay
  gas for delivery.
- **No refunds.** If a payout cannot be made (for example because the
  reserve is short), the amount stays recorded as unpaid and can be
  delivered later once the reserve refills; it is not sent back.

## Deployment and verification

- Deployed on 2026-12-03 in 56 transactions, all signed by the deployer.
- Post-deployment read-back verification: **87/87 checks passed, zero
  mismatches** — contract code, ISM signer and threshold, all 9 pair
  settings in both directions, mutual remote-vault references, and IGP
  configuration.
- Two self-audits were run before deployment. All High-severity findings
  were fixed, and the test suites were re-run green and the bytecode
  re-verified after each fix. Scope note: the Hyperlane core contracts,
  the QL1 mailbox, and the token contracts were outside the audit scope,
  and no statement is made about their soundness. An external
  professional audit is a precondition for any public operation and has
  not been done.

## What is still missing

- **Validator agent + relayer:** a run package is prepared (signer agents
  for both chains plus one relayer), but they are **not running yet**.
  Until they run, deposits are recorded on-chain and nothing is
  delivered.
- **Reserves:** essentially zero. Checked on 2026-12-07: the Ethereum
  vault is empty; the QL1 vault holds a single test deposit of 2 qUSDT
  (made 2026-12-04, undelivered). Reserve seeding is planned gradually,
  in small amounts.
- **First real round-trip test** with own funds: not done yet.
- **Frontend:** exists and is wired to the real contracts, but is not
  public during the trial.
- **Renouncement:** not done (final step).

## Known issue

- The ETH-side IGP quote overestimates the true relay cost (measured at
  roughly 53× at deployment-time prices, because the gas oracle's token
  exchange rate is floored at 1). The excess accrues to the IGP
  beneficiary — during the trial, the deployer. A corrected oracle gas
  price has been prepared. The QL1-side quote is essentially exact; its
  stored gas price must be re-synced if QL1's feemarket settings change.

## Trial scope

Private trial, own funds only: no public operation, no custody for
others, no promotion. Developed by the community; not an official
service of any chain.

---

## 日本語サマリー

**現状（2026-12-07）：コントラクトは 2026-12-03 に両チェーンへ配備され、
検証済み。ただし公開運用はしていません。** 運営者自身の資金だけの
試運転段階です。バリデータエージェントとリレイヤーは未稼働、
準備金はほぼゼロ、実際の受け渡しはまだ一度も行われていません。
**送金できる前提で資金を送らないでください。**

- 形式：Hyperlane を使う**署名者型**（ISM の署名者がメッセージを承認する
  形。承認者が存在するので、承認者なしの完全分散形ではありません。
  ZK ライトクライアント形は別プロジェクトです）
- 対象：旧ブリッジと同じ9トークン（USDT / USDC / DAI / WETH / CAW /
  OSAK / DOGS / SLACK / xFUND）、同一トークンのロック＆リリース
- ISM は現在 1-of-1（署名者1名・しきい値1）。署名者の変更は現在の
  署名者自身の承認でのみ可能で、外部の管理者鍵はありません
- ガバナンスは配備者のままで、**権限放棄（renounce）は未実施**
  （最終段階の別途の判断）
- 手数料：ブリッジ手数料なし。送信者が払うのは Hyperlane の
  リレー用ガス（IGP）のみ。返金はなく、準備金不足分は「未払い」と
  して記録され、後から受け取り可能です
- 配備後検証は 87/87 項目すべて合格。配備前に自己監査を2回行い、
  High 指摘はすべて修正済み。ただし外部の専門監査は未実施で、
  公開運用の前提条件です
- 既知の問題：ETH 側の IGP 見積もりが実コストより大幅に高い
  （配備時点の実測で約53倍。超過分は試運転中は配備者に帰属）。
  修正用のガス価格は準備済みです
- 残りの作業：エージェント稼働、準備金の少しずつの投入、自身の
  資金での最初の往復テスト、最後に権限放棄の判断
