# Firebirds 50/50 Raffle Advisor

## Project overview

A single-page mobile web app that helps a user decide whether to buy a $100 raffle ticket bundle (300 tickets) at a Coachella Valley Firebirds (AHL hockey) game. The raffle is a 50/50 split run by the One Valley Foundation at Acrisure Arena in Palm Desert, CA.

The app tracks the prize board as the game progresses, analyzes the ticket purchase patterns implied by each observed increment, and gives a data-driven BUY / PASS / UNCERTAIN recommendation.

## The core mathematical thesis

In a standard 50/50 raffle, EV is always 50 cents on the dollar — you can never profit. **This raffle is different** because of extreme tier pricing:

| Tier | Cost | Tickets | Rate |
|------|------|---------|------|
| A | $10 | 3 | 0.30/dollar (casual) |
| B | $29 | 15 | 0.52/dollar (casual) |
| C | $40 | 80 | 2.00/dollar (savvy) |
| D | $100 | 300 | 3.00/dollar (best — target purchase) |

**The EV formula** when buying 300 tickets for $100:
```
EV = (300 / (300 + T_others)) × (currentPrize + 50)
```

**Profitable condition** (derived algebraically):
```
300 × C_others − 200 × T_others > 30,000
```

Where C_others = total dollars spent by others, T_others = total tickets bought by others.

**Key insight:** When others buy at Tier A (0.3 tickets/$), they inflate the prize pool without proportionally increasing ticket competition. The Tier D buyer gets 10× more tickets per dollar than a Tier A buyer, creating a structural advantage.

**Breakeven buyer mix:** At any realistic prize pool (>$500), roughly 56–62% of others' total spend must be at Tier A/B for EV > $100. This is plausible in a casual arena crowd.

**Worst case is always $50:** If everyone buys at Tier D, EV = exactly $50 regardless of pool size. (Proved: 100(P+50)/(2(P+50)) = $50.)

## How the app works

### Prize board tracking

The in-arena board displays the current prize (= 50% of total ticket sales). As the game progresses the user logs each observed amount (e.g., $100, $140, $240). The app works backward from each increment.

### Per-increment ticket bounds

For each observed prize increment ΔP:
- Implied spend in that window = 2 × ΔP
- **Max tickets** (worst case for user): greedy fill with highest-rate tiers ($100→$40→$29→$10)
- **Min tickets** (best case for user): all spend at Tier A → floor(2ΔP / 10) × 3

**Key deduction:** If 2×ΔP < $100, a $100 bundle is mathematically impossible (can't buy a fraction of a bundle). The max tickets for that window is capped at Tier C rates. This is shown in the UI as "✓ No $100 buys".

More readings → tighter per-window bounds → tighter overall EV range.

### Verdict logic

- **BUY**: Even the worst-case EV ≥ $100 (profitable regardless of buyer mix)
- **PASS**: Even the best-case EV < $100 (unprofitable regardless of buyer mix)
- **UNCERTAIN**: Range straddles $100 → slider appears for user to estimate buyer mix

### Rounding caveat

The prize board displays integers, but Tier B ($29) contributes $14.50 to the prize pool — a non-integer. The rounding logic is unknown (floor, round, or accumulated). The app treats each increment as 2×ΔP spend with ~$1 uncertainty, which is negligible at realistic prize levels.

## Files

- `index.html` — the complete single-file app (HTML + vanilla JS + Tailwind CSS via CDN)
- `CLAUDE.md` — this file

## Running locally

Chrome blocks `file://` local access. Serve with:
```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Historical context

Season 2025-26 jackpots ranged from $1,549 to $9,666 (average ≈ $4,900). The drawing occurs during the 3rd period. Tickets sold from doors-open through end of 2nd intermission at kiosks (Sections 103, 110, 125) and mobile sellers.

Prize claim: 30 days, Section 110 kiosk or Firebirds office. Taxes withheld on net prizes >$5,000.

One Valley Foundation license: 2025-04. Info: onevalleyfoundation.org/5050-raffle/

## What to build next (ideas)

- Historical game data import to calibrate typical buyer mix
- Notification/alert when EV crosses $100 threshold as pool grows
- Export/share session log
- Offline mode (embed Tailwind instead of CDN)
