# Baccarat Strategy Lab - Quantitative Probability & Macau 5-Roads Research

Official public research repository for **[Baccarat Strategy Lab](https://baccaratstrategylab.com/)** founded by **[Jimmy Baccarat](https://baccaratstrategylab.com/tac-gia/jimmy-baccarat/)**.

> **Independent & Zero-Casino-Link Research:** All mathematical models, roadmap decoders, and bankroll simulators are published strictly for quantitative analysis, probability education, and risk-control discipline. We never endorse negative-progression Martingale doubling or promise guaranteed wins.

---

## 1. Interactive Web Research Tools

- **Unified Strategy Lab (Live & 500-Shoe Backtest):** https://baccaratstrategylab.com/phong-lab/ (EN: https://baccaratstrategylab.com/en/lab/)
- **Macau 5-Road Interactive Decoder:** https://baccaratstrategylab.com/mo-phong/5-bang-cau/ (EN: https://baccaratstrategylab.com/en/simulator/5-roads/)
- **Paroli vs Martingale Bankroll Simulator:** https://baccaratstrategylab.com/mo-phong/quan-ly-von/ (EN: https://baccaratstrategylab.com/en/simulator/bankroll/)
- **Automated Discipline Tooling (BCR Auto Pro):** https://baccaratstrategylab.com/cong-cu/bcr-auto-pro/ (EN: https://baccaratstrategylab.com/en/tool/)

---

## 2. 8-Deck Baccarat Mathematical Baseline

| Bet Option | Win Probability (8 Decks) | Standard Payout | House Edge |
| :--- | :---: | :---: | :---: |
| **Banker** | `45.8597%` (~`50.68%` excl. ties) | `0.95 : 1` (5% comm.) | **`1.06%`** |
| **Player** | `44.6247%` (~`49.32%` excl. ties) | `1 : 1` | **`1.24%`** |
| **Tie** | `9.5156%` | `8 : 1` | **`14.36%`** |
| **Super 6 (Banker wins on 6)** | `5.3866%` | `12 : 1` | **`29.98%`** |

- Break-even win rate on Banker (after 5% commission): **`51.28%`** (excluding ties).
- Independent hand probability of a Banker streak of length $n$: $P(n) \approx 0.4586^n$ (full breakdown: [Cầu Bệt Baccarat Dài Nhất Bao Nhiêu Tay](https://baccaratstrategylab.com/cau-bet-baccarat-dai-nhat-bao-nhieu-tay/)).

---

## 3. Macau 5-Roads Architecture

1. **Bead Plate (Bảng Khối):** Chronological 6-row grid of every hand (`B`, `P`, `T`).
2. **Big Road (Bảng Chính):** Column-break chart tracking consecutive runs and short-leg (`<= 3` legs) cadence.
3. **Big Eye Boy (`k = 1`):** Derived symmetry road comparing column `i` against `i - 1`.
4. **Small Road (`k = 2`):** Derived symmetry road comparing column `i` against `i - 2`.
5. **Cockroach Pig (`k = 3`):** Derived symmetry road comparing column `i` against `i - 3`.

Deep-dive guides:
- [Giải Mã 5 Bảng Cầu Baccarat Macau & Bàn Chân Ngắn](https://baccaratstrategylab.com/giai-ma-5-bang-cau-baccarat/)
- [Đọc Small Road & Cockroach Pig Baccarat Chuẩn Xác](https://baccaratstrategylab.com/small-road-va-cockroach-pig-baccarat/)
- [Cách Backtest Công Thức Baccarat Trên Dữ Liệu Shoe Thật](https://baccaratstrategylab.com/backtest-cong-thuc-baccarat-phong-lab/)

---

## 4. Positive Progression Bankroll Discipline (Zero Martingale)

| System | Progression Sequence | Max Risk Per Cycle | Core Principle |
| :--- | :---: | :---: | :--- |
| **Flat Betting** | `1 - 1 - 1` | `1 unit` | Minimum variance baseline |
| **Paroli (3-Step)** | `1 - 2 - 4` | `1 unit` | Compound winnings, cap loss at 1 unit |
| **1-3-2-6 System** | `1 - 3 - 2 - 6` | `2 units` | Lock profit after step 2 |
| **Martingale (Rejected)** | `1 - 2 - 4 - 8 - 16 - 32 - 64 - 128` | `255 units` (8 steps) | Catastrophic table-limit & ruin risk |

Deep-dive guides:
- [Quản Lý Vốn Paroli Baccarat & Bẫy Cháy Vốn Martingale](https://baccaratstrategylab.com/phuong-phap-quan-ly-von-paroli/)
- [So Sánh Paroli & 1-3-2-6 Baccarat](https://baccaratstrategylab.com/so-sanh-paroli-va-1-3-2-6-baccarat/)
- [Cách Đặt Stop Loss & Take Profit Baccarat Theo Phiên](https://baccaratstrategylab.com/dat-stop-loss-va-take-profit-baccarat/)

---

## 5. Official Entity & Community Channels

- **Website:** https://baccaratstrategylab.com/
- **Author Profile:** https://baccaratstrategylab.com/tac-gia/jimmy-baccarat/
- **Telegram Community:** https://t.me/toolbaccaratjimmy
- **YouTube:** https://www.youtube.com/@jimmybaccarat90
- **TikTok:** https://www.tiktok.com/@jimmybexero68
- **Instagram:** https://www.instagram.com/jimmybaccarat/
- **Threads:** https://www.threads.com/@jimmybaccarat
- **Google My Maps:** https://www.google.com/maps/d/viewer?mid=1RqRucogSA9pZ57IZws3-4VCN8Mz4Cl4
- **LLMs / AI Context:** https://baccaratstrategylab.com/llms.txt
