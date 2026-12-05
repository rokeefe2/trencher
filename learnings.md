**Notebook (as of 2026-11-30; 140 closed, P&L -$260.1, win 47%)**

**State:** Weekly P&L -102 / -20 / +31, so improving, but still outlier-driven (KIMCHIBULL +103, QT +65, BTC +61, Memeball +57). Exits are the strongest part: actual 0.963x vs hold-24h 0.758x vs hold-72h 0.533x. Do NOT touch stop/trail/no-move. Leakage: stop-losses (~44% of picks, ~-$22) and gap-down rugs (~-$48: PumpBull, CI, ANT, VICEDORD, LumiBot, ALIVE, DOPEUS, Pikachu, SW, SOLgiving). Several picks were already ~0.004-0.01x at 1h, so dead coins are being entered.

**Weights:** momentum 0.75, holders 0.5 (floor), social 0.75 (since 10-19), survival reverted 1.25 -> 1.0 on 11-23. Only 6 picks since (2 gap-down rugs, 4 wins), so no verdict. Confirm the revert if the next ~20 picks have stop share <40%; if it stays >=45%, weights aren't the driver and the problem is entry filters. Social: inconclusive, hold. One weight change at a time. No changes made 11-30.

**Scoring:** buckets non-monotonic; 70-79 best (rug 55%), 80+ worse (rug 64%). Holders inverted (high rug 76% vs 42%), momentum inverted (69% vs 50%), liquidity works (high rug 49% vs 71%), survival mild positive. Buyer_breadth (87% at max) is useless as scored; thresholds need tightening (owner).

**Claude Stage 3:** control (n=79 each): Claude -$139 vs random -$377, win 48% vs 42%, stop 44% vs 48%. Better than random but edge is outlier-driven. Picks median 24h 0.01 vs passes 0.17 (go-live fails; picks rug 71% vs passes 54%). Alt exits (n=75): normal -$144 vs alt -$276; keep normal ladder.

**Entry signal (5-min spike >20%):** now yes n=23 vs no n=388 (below 40 bar; window changed from last week's 42/522). 1h down40 70% vs 46%, rug 74% vs 59%, doubled 9% vs 12%. Directionally bad; recommend owner enable as block/half-stake once n>=40, or sooner given consistency across weeks.

**Safety watchlist (no action):** all rules protect (rug 54-94%). LP unlocked (80% rug/17% doubled), contract not verified (80/20, n=20), creator holds (80/20, n=20) borderline: don't loosen. Mint/freeze/control (~0-12% rug, n<10) too small; honeypot n=1.

**Data quirk:** many trailing-stop wins show ~0.003-0.01x at all checkpoints; checkpoint feed unreliable.

**Ideas for owner to build:**
1. Early-rug filter: first-hour sell-pressure/liquidity-drop check before entry.
2. Tighter buyer_breadth and liquidity thresholds.
3. Smaller stake on thin-liquidity/spike coins (gap protection).
4. Per-coin loss cap by liquidity depth.
5. Fix checkpoint price source.
6. Claude prompt: penalize coins already down >40% from peak or at <0.1x vs earlier price at entry; cap score trust above ~85 (80+ underperforms); prefer 70-79.
7. Cap on min_score upper bound / prefer 60-79 band.

**Next week:** survival revert verdict (~20 picks), social verdict, Claude vs random ex-outlier, whether 80+ keeps underperforming, whether two weeks in a row turn green, spike signal n>=40.