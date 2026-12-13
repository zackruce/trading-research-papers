# The Funded Trader's Multi-Timeframe Reversal Strategy

## Executive Summary & Core Philosophy
This trading framework is a systematic multi-timeframe reversal model designed for prop firm / funded account trading [1]. Developed and traded by Seline (London session host for Traderify TV), this model relies on strict alignment across three distinct timeframes to capture high-probability liquidity sweep reversals [1, 2].

### The Core Motto
> **"One Model. One Session. Three Reads. Two Rules."** [5]

The primary objective of this framework is consistency and capital preservation through extreme trade selectivity [1, 2, 4]. By enforcing strict alignment filters, traders eliminate false setups and execute only when higher-timeframe liquidity grabs, lower-timeframe confirmations, and session filters align [2, 3, 4].

---

## The Four Pillars Framework

```
+-----------------------------------------------------------------------+
|                            1 SESSION                                  |
|                         London Session Only                           |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|                            3 TIMEFRAMES                               |
|  1. 4-Hour (HTF)   : Directional Bias (P4H / P4L Sweep & Rejection)   |
|  2. 15-Min (MTF)   : Setup Arming (P15m Sweep in Same Direction)     |
|  3. 1-Min (LTF)    : Trigger (IFVG Candle Body Closure)              |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|                            2 RULES                                    |
|  Rule 1: All 3 Reads MUST Align (No Alignment = No Trade)            |
|  Rule 2: London Session Only                                          |
+-----------------------------------------------------------------------+
                                   |
                                   v
+-----------------------------------------------------------------------+
|                       2 CONFLUENCE FILTERS                            |
|  Filter 1: Asian Session Liquidity Sweep (Asia High / Asia Low)       |
|  Filter 2: HTF Gap & CE Tap (Taps HTF FVG & holds Midpoint)           |
+-----------------------------------------------------------------------+
```

---

## Detailed Step-by-Step Multi-Timeframe Alignment Protocol

### Read 1: 4-Hour Timeframe (HTF Directional Bias)
* **Objective:** Establish the session's macro directional bias based on institutional liquidity sweeps [1, 2].
* **Mechanism:** Identify the Previous 4-Hour High (P4H) and Previous 4-Hour Low (P4L) [1, 2].
* **Execution Conditions:**
  * **Bullish Bias (Longs Only):** Price sweeps below the Previous 4-Hour Low (P4L) and snaps back / rejects [1, 2]. Price must *not* break and continue trending down [2].
  * **Bearish Bias (Shorts Only):** Price sweeps above the Previous 4-Hour High (P4H) and snaps back / rejects [2].
* **Outcome:** Direction for the entire session is locked in [2].

---

### Read 2: 15-Minute Timeframe (MTF Setup Arming)
* **Objective:** Confirm that intermediate market structure agrees with the higher-timeframe directional bias [2, 3].
* **Mechanism:** Monitor the 15-minute chart for a liquidity grab in the *exact same direction* as the 4-hour sweep [2].
* **Execution Conditions:**
  * **For Longs:** Price must sweep the Previous 15-Minute Low [2].
  * **For Shorts:** Price must sweep the Previous 15-Minute High [2].
* **Alignment Rule:**
  * **Setup Armed:** 15-minute sweep agrees with the 4-hour sweep [2, 3].
  * **Setup Disarmed / PASS:** If the 15-minute sweeps in the opposite direction or fails to sweep, the reads disagree [3, 4]. **Do not trade** [3, 4, 5].

---

### Read 3: 1-Minute Timeframe (LTF Execution Trigger)
* **Objective:** Pinpoint the exact entry trigger, stop loss, and target [2, 3].
* **Mechanism:** Locate an **Inverse Fair Value Gap (IFVG)** on the 1-minute chart [3].
* **Definition of IFVG:** A Fair Value Gap (FVG) that fails and flips [3]. Price slams back through an old gap, and a candle body closes through it [3]. The inverted gap now acts as support (for longs) or resistance (for shorts) [3].
* **Execution Conditions:**
  * **Entry:** Market order executed immediately upon 1-minute candle body closure confirming the IFVG [3].
  * **Stop Loss (SL):** Placed just beyond the extreme low (for long) or extreme high (for short) that was swept [3]. If price trades back through this point, the trade idea is invalidated [3].
  * **Take Profit Targets (TP):**
    * **Initial Target:** 1:1 Risk-to-Reward ratio [3].
    * **Full Target:** Opposing liquidity (session highs for longs, session lows for shorts) [3].

---

## Non-Negotiable Rules & Disqualification Protocol

| Rule | Description | Impact of Non-Compliance |
| :--- | :--- | :--- |
| **Rule 1: Mandatory Read Alignment** | All three reads (4H sweep, 15m sweep, 1m IFVG) MUST align in the same direction [3, 4, 5]. | **PASS / NO TRADE.** Taking a trade without full alignment is a guess, not a setup [3, 4]. |
| **Rule 2: London Session Restriction** | Execution is restricted strictly to the London session window [1, 5]. | **PASS / NO TRADE.** The model is not as clean or repeatable outside this session [5]. |

---

## Confluence Filters (Position Sizing Enhancers)

When a setup meets all three reads and non-negotiable rules, these two filters determine whether to size up on the trade [3]:

1. **Asian Session Liquidity Sweep:**
   * The sweep is significantly stronger when it also takes out Asian session liquidity (Asia Low for longs, Asia High for shorts) [3, 4].
2. **HTF Gap & Consequent Encroachment (CE) Tap:**
   * Entry taps into a Higher Timeframe Fair Value Gap (e.g., 4-Hour bullish gap) and holds its Consequent Encroachment (CE / 50% midpoint) [3, 4].
   * This provides a discounted price level for longs or a premium for shorts [3, 4].

---

## Real-World Trade Case Studies

### Case Study A: The $7,680 Winning Trade (Friday, June 12th - London Session)
* **Read 1 (4H):** Previous 4-Hour Low swept and rejected [4].
* **Read 2 (15m):** 15-minute low swept in agreement [4].
* **Filter Confluence:** Asian Session Low taken + Price tapped 4H bullish gap CE [3, 4].
* **Read 3 (1m):** Price slammed through 1-minute gap; candle body closed through, confirming IFVG [4].
* **Execution:** Market long at IFVG close; SL placed below swept low; TP set to session highs [3, 4].
* **Result:** $7,680 profit secured [4].

### Case Study B: The Invalidated Trade (Passing a Trap)
* **Read 1 (4H):** Previous 4-Hour Low swept [4].
* **Read 2 (15m):** 15-minute chart failed to sweep with the 4H low [4].
* **Action:** PASS (No Trade) [4].
* **Outcome:** The trade would have been a loss [4]. Passing preserved capital and funded account status [1, 4].

---

## Pre-Trade & Execution Master Checklist

### Phase 1: Pre-Session Setup & Filters
- [ ] **Session Check:** Is the current time strictly within the London Session trading window? [1, 5]
- [ ] **Economic Calendar:** Ensure no major high-impact news releases conflict with execution windows.

### Phase 2: Read 1 - 4-Hour Timeframe Analysis
- [ ] Has the Previous 4-Hour Low (P4L) or High (P4H) been swept? [1, 2]
- [ ] Did price snap back and reject the level rather than continuing to trend? [2]
- [ ] **Determine Session Bias:**
  - [ ] Bullish Bias (P4L Swept & Rejected) -> Longs Only [2]
  - [ ] Bearish Bias (P4H Swept & Rejected) -> Shorts Only [2]

### Phase 3: Read 2 - 15-Minute Timeframe Alignment
- [ ] Drop to the 15-minute chart [2].
- [ ] Did price sweep the Previous 15-Minute Low (for Longs) or High (for Shorts)? [2]
- [ ] **Alignment Check:**
  - [ ] YES: 15m sweep agrees with 4H directional bias -> **SETUP ARMED** [2, 3].
  - [ ] NO / Disagrees: **PASS IMMEDIATELY** (Do not trade) [3, 4].

### Phase 4: Confluence Filter Evaluation (Sizing Check)
- [ ] **Asian Liquidity Filter:** Did the sweep take out Asian Session Low (Long) or Asian Session High (Short)? [3, 4]
- [ ] **HTF Gap Filter:** Did price tap into a HTF FVG (e.g., 4H Gap) and hold its CE (50% midpoint)? [3, 4]
- [ ] *Sizing Status:* Standard Size (Base Setup) vs. Increased Size (Confluences Met) [3].

### Phase 5: Read 3 - 1-Minute Execution Trigger
- [ ] Drop to the 1-minute chart [3, 4].
- [ ] Identify an old Fair Value Gap (FVG) that price slams back through [3].
- [ ] **IFVG Confirmation:** Has a 1-minute candle body closed completely through the gap? [3]
- [ ] **Order Execution:** Place market order immediately upon 1-minute candle body closure [3].

### Phase 6: Risk & Trade Management
- [ ] **Stop Loss Placement:** Set SL just beyond the swept extreme low (Long) or high (Short) [3].
- [ ] **Target 1:** Set initial partial target at 1:1 Risk-to-Reward [3].
- [ ] **Target 2 (Full TP):** Set final target at opposing liquidity (opposing session highs/lows) [3].
- [ ] **Post-Entry:** If price trades back through the swept low/high, accept invalidation instantly [3].

---
*Document grounded in source video: "The Only Strategy I've Traded Since I Got Funded (Still Works)" by Seline / Traderify TV.*
