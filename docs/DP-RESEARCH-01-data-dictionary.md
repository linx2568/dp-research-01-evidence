# DP-RESEARCH-01 数据字典

本文件说明 `DP-RESEARCH-01-decisions.csv` 与 `DP-RESEARCH-01-summary.json` 的字段含义、单位和计算约定。所有字段均来自 DP-LIVE-10C 冻结账本的第 532–571 行本地离线副本，不包含生产路径或主机信息。

## 1. 样本与时间字段

| 字段 | 单位 | 说明 |
|---|---|---|
| `ledger_row` | 行号 | 原始 JSONL 账本行号，固定为 532–571；不重新编号。 |
| `slug` | 字符串 | Gamma 市场 slug，格式 `btc-updown-5m-<epoch>`；40 条唯一。 |
| `window_start_ms` / `window_end_ms` | 毫秒 | 5 分钟窗口边界；窗口长度固定 300,000 ms。 |
| `window_start_cst` / `window_end_cst` | CST | 上述边界的 `UTC+8` 展示值。 |
| `signal_ts_ms` / `signal_ts_cst` | 毫秒 / CST | 策略生成决策的时间；必须落在窗口内。 |
| `elapsed_s` | 秒 | `signal_ts_ms - window_start_ms`，向下取整；本样本 240–287 秒。 |
| `settled_at_ms` / `settled_at_cst` | 毫秒 / CST | Gamma 结算落账时间；本样本均不早于窗口结束，且不超过窗口结束后 15 分钟。 |

## 2. 方向与结算字段

| 字段 | 说明 |
|---|---|
| `side` | Shadow 决策方向：`Up` 或 `Down`。 |
| `winner` | Gamma 官方结算赢家：`Up` 或 `Down`。 |
| `settlement_status` | 本样本全部为 `settled`。 |
| `settlement_source` | 本样本全部为 `gamma_outcome_prices`，不是本地重新推导。 |
| `side_correct` | `side == winner`；这是策略方向是否正确的唯一字段。 |
| `official_direction` | 与 `winner` 相同，保留用于对照。 |
| `local_direction` | `local_end_twap` 相对 `local_t0` 的本地方向；仅用于审计。 |
| `direction_agree` | `local_direction == winner`，即本地结束 TWAP 相对 boundary spot 的方向是否与官方赢家一致。它**不是**策略 `side` 是否正确。 |
| `signal_spot_direction_vs_model_t0` | `s_last_usd` 相对模型 `t0_usd` 的即期方向；用于观察“信号时即期方向是否延续”，不是官方方向。 |

## 3. 价格、门槛与 basis 字段

| 字段 | 单位 | 说明 |
|---|---|---|
| `official_ptb` | USD | Gamma 官方 `price_to_beat`。 |
| `local_t0` | USD | 本地窗口边界 spot 审计值，来自 `boundary_spots`；**不是**策略模型使用的 `t0_usd`。 |
| `model_t0_usd` | USD | 策略 `p_fair` 实际使用的 causal TWAP baseline（`t0_usd`）。 |
| `official_ptb_minus_model_t0_usd` | USD | `official_ptb - model_t0_usd`；这是“官方门槛相对模型门槛”的差距，也是更接近策略方向阈值误差的量。 |
| `ptb_basis_usd` | USD | `official_ptb - local_t0`，沿用 10C 报告定义的审计 basis。 |
| `ptb_basis_bps` | bps | `ptb_basis_usd / local_t0 * 10000`。 |
| `official_final` | USD | Gamma 官方最终结算参考价。 |
| `local_end_twap` | USD | 本地窗口结束时的 60 秒 TWAP 当前值，仅审计。 |
| `twap_error_usd` | USD | `official_final - local_end_twap`。 |
| `official_final_minus_ptb_usd` | USD | `official_final - official_ptb`；正负号决定官方赢家。 |
| `side_margin_usd` | USD | 以 `side` 方向表示的结算余量：`Up` 取 `official_final - official_ptb`，`Down` 取相反数；正值表示 side 方向胜出，负值表示失败。 |
| `local_end_minus_local_t0_usd` | USD | `local_end_twap - local_t0`；本地审计方向。 |

**关键区分：** `ptb_basis_usd` 使用 boundary spot，长尾可达到数十美元；`official_ptb_minus_model_t0_usd` 使用模型真正使用的 causal TWAP，本样本仅约 -5.64 到 +6.47 USD。不能把前者直接解释为策略阈值误差。

## 4. 策略与盘口字段

| 字段 | 说明 |
|---|---|
| `ask_sig` | 信号时刻目标方向的盘口 ask。 |
| `other_ask_sig` | 另一方向的 ask。 |
| `cap` | 该决策允许的最高成交价。 |
| `p_fair` | 策略模型输出的上涨公平概率；`side=Down` 时对应下跌概率。 |
| `edge` | `p_fair - ask_sig`。 |
| `s_last_usd` / `t0_usd` / `mu_usd` / `sigma_eff` | 模型输入：当前 spot、causal baseline、漂移项、有效波动。 |
| `fee_rate` | 平台 taker fee 系数；本样本全部为 `0.05`。 |
| `book_quality` | 账本没有逐决策 signal-time 盘口健康字段，40/40 为 `not_recorded`。 |
| `book_quality_source` | `ledger_missing`；仅 row 568 的 250 ms 执行状态为 `unhealthy`，不能当作 signal-time 盘口质量。 |

## 5. 模拟成交字段

每条决策有 `t250_*` 与 `t1000_*` 两套字段。两条轨道使用**同一个 Shadow 决策**，不是两个独立样本。

| 字段 | 说明 |
|---|---|
| `tXXX_status` | `filled` / `no_match` / `unhealthy` / `stale`；本样本未出现 `stale`。 |
| `tXXX_entry_price` | 模拟成交价；未成交为 0。 |
| `tXXX_slippage` | `entry_price - ask_sig`；负值表示成交价优于信号 ask，正值表示更差。 |
| `tXXX_gross_shares` | `notional / rounded_entry_price`，6 位小数、round-half-even。 |
| `tXXX_net_shares` | `gross_shares - fee_shares`；胜负结算使用该值。 |
| `tXXX_notional` | 模拟注额；成交时为 1.000000 USDC。 |
| `tXXX_fee_usdc` | `fee_shares * entry_price`，其中 `fee_shares = gross_shares * fee_rate * (1 - entry_price)`；等价于 `gross_shares * fee_rate * p * (1-p)`。仅用于展示，PnL 已通过净份额扣除费用。 |
| `tXXX_net_pnl_usdc` | 赢：`net_shares - notional`；输：`-notional`；未成交：0。6 位 half-even。 |
| `tXXX_won` | 该轨道是否赢得结算；未成交为 `false`，但 PnL 为 0。 |
| `tXXX_reason` | 未成交或 unhealthy 的原因；成交为空。 |
| `tXXX_eval_at_cst` | 该轨道模拟评估时间；250 ms 轨道约在信号后 250 ms，1000 ms 轨道约在 1 s 后。 |

### 成本口径

- 已计入：平台 taker fee（通过 `fee_shares` 从毛份额中扣除）、模拟成交价相对信号 ask 的滑点。
- 未计入：gas、链上结算费、builder fee、资金费率、订单簿冲击、部分成交、排队失败、真实网络重试成本。
- `fee_usdc` 已通过 `net_shares` 内嵌到 PnL，**不能**再从 PnL 中二次扣除。
- 亏损决策的模拟 PnL 固定为 `-1.000000`，因为注额固定 1 USDC 且输家份额为 0。

## 6. 完整性字段

| 字段 | 说明 |
|---|---|
| `frozen_sample.n` | 固定 40。 |
| `sample_text_sha256` | 第 532–571 行原始文本拼接后的 SHA256。 |
| `legacy_prefix_sha256` | 第 1–531 行原始文本的 SHA256；用于确认 Legacy 前缀未变。 |
| `appended_rows_after_571` | 本地副本第 571 行之后追加的行数；本样本为 0。 |
| `timestamp_errors` | 窗口、信号、结算、两条轨道评估时间的校验错误；本样本为空。 |
| `structure_errors` | 结算状态、来源、slug epoch、elapsed 等结构校验错误；本样本为空。 |
| `exact_money_check_errors` | 从原始记录独立复算 gross/net/fee/PnL 的差异；本样本为空。 |
| `missing_counts` | 关键字段缺失计数；本样本为空。 |
| `book_quality` 缺失 | 账本本身没有该字段，单独列为数据缺口，不计入 `missing_counts`。 |

## 7. 结论使用边界

- 40 条是同一 23 小时观察期内的固定样本，不是独立同分布大样本。
- `direction_agree` 是事后审计方向，不是策略 side，也不是模型 `p_fair` 方向。
- `ptb_basis_usd` 与 `official_ptb_minus_model_t0_usd` 不可互换。
- 所有 PnL、胜率、Profit Factor、回撤均为 0U Shadow 模拟的样本内描述统计，不构成实盘优势或 Live 准入证据。
