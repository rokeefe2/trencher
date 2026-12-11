**Notebook (as of 2026-12-07; 143 closed, closed P&L -$334, win 46%; open SATINU +98 at 6.6x, SHRINCS flat)**

**State:** Weekly P&L -102 / -20 / -43, so not improving; outlier-driven (KIMCHIBULL +103, SATINU open +98, QT +65, BTC +61, Memeball +57). Exits are the strongest part: actual 0.953x vs hold-24h 0.748x vs hold-72h 0.532x. Do NOT touch stop/trail/no-move. Leakage: stop-losses (~45%, ~-$22) and gap-down rugs (~-$48: PumpBull, CI, ANT, VICEDORD, LumiBot, ALIVE, DOPEUS, Pikachu, SW, SOLgiving). Several picks were already ~0.004-0.01x at 1h, so dead coins are being entered.

**Weights:** momentum 0.75, holders 0.5 (floor), social 0.75 (since 10-19), survival reverted 1.25 -> 1.0 on 11-23. Since the revert: 9 closed, 5 stop-losses (56%), plus 2 open. Need ~20 picks for a verdict; confirm if stop share <40%, if >=45% weights aren't the driver and the problem is entry filters. No changes made 12-07 (avoid confounding).

**Candidate next change:** liquidity weight 1.0 -> 1.15 (high-liq rug 48% vs 71%, median 24h 0.23 vs 0.00; strongest separator). Do it only once the survival verdict is in, or if it is clearly not the driver.

**Scoring:** buckets flat above 70 (70-79 rug 61%, 80+ rug 63%). Holders inverted (rug 77% vs 44%), momentum inverted for rugs (68% vs 52%), liquidity works, survival mild. Buyer_breadth 86% at max, useless; thresholds need tightening (owner).

**Claude Stage 3:** control (n=82 vs 83): Claude -$213 vs random -$439, win 46% vs 41%, stop 46% vs 49%. Better than random but both negative and edge is outlier-driven. Picks median 24h 0.01 vs passes 0.14 (go-live fails; rug 67% vs 57%). Alt exits (n=78): normal -$218 vs alt -$350; keep normal ladder.

**Entry signal (5-min spike >20%):** yes n=13 vs no n=343 (below 40 bar). 1h down40 69% vs 47%, rug 85% vs 61%. Directionally bad every week; recommend owner enable as block/half-stake once n>=40, or sooner given consistency.

**Safety watchlist (no action):** all rules with n>=20 protect (rug 56-96%). LP locked 80% rug/13% doubled, creator holds 84/16 (n=25) borderline: don't loosen. Mint/freeze/control (~0-12% rug, n<10) too small; honeypot n=1.

**Data quirk:** many trailing-stop wins show ~0.003-0.01x at all checkpoints; checkpoint feed unreliable.

**Ideas for owner to build:**
1. Early-rug filter: first-hour sell-pressure/liquidity-drop check before entry; reject coins already <0.1x vs earlier price.
2. Tighter buyer_breadth and liquidity thresholds.
3. Smaller stake on thin-liquidity/spike coins (gap protection).
4. Per-coin loss cap by liquidity depth.
5. Fix checkpoint price source.
6. Claude prompt: penalize coins down >40% from peak at entry; do not trust scores above ~85.

**Next week:** survival revert verdict, liquidity weight bump, whether SATINU exits well, Claude vs random ex-outlier, spike signal n>=40, any green week.