# ICP Baseline Reference — Updated July 17, 2026
**ICP 4 (Tank 150) and ICP 3 (S2 600) samples sent July 8, received July 15.**

> **Travel hold confirmed:** Today is Friday, July 17, 2026. All trace element dosing (Tank 150 and S2 600) is paused July 18–26. Automated Alk/Ca pumps continue running unattended on both tanks. Dosing resumes **Monday, July 27**.

> **Tank naming/volume correction:** "Tank 90" is renamed **S2 600** (after the Cade S600 S2 system). Actual system volume is **70 gallons total**, not 90 — current water volume in tank + sump is approximately **65 gallons**. This affects dosing-per-gallon calculations; any dose targets or consumption-rate math referencing this system should use 65–70 gal, not 90 gal.

---

## Tank 150 (SPS) — Baseline

| Parameter | Raw Reading | Converted/True | Target | Status |
|---|---|---|---|---|
| Alkalinity (Trident) | 7.91 dKH | **8.43 dKH** (+0.52 offset) | 7.8–8.5 | ✅ In range |
| Calcium (Trident) | 486 mg/L | *Unreliable — Salifert below* | 420–440 | — |
| Calcium (Salifert) | 470 mg/L | 470 mg/L | 420–440 | 🔴 Above ceiling — holding pump at 100 ml/day, recheck in 5–7 days |
| Magnesium (Trident) | 1327 mg/L | **1344 mg/L** (+17 offset) | 1300–1350 | ✅ In range |
| PO4 (Hanna) | 0.13 mg/L | — | 0.02–0.09 | 🔴 Above ceiling |
| NO3 (Hanna) | 2.2 mg/L | — | 4–15 | 🔴 Below floor (fell further from 3.6) |

**Pump settings at time of sampling:**
- Alk (NaHCO3): 144 ml/day (just reduced from 149)
- Ca (CaCl2): 100 ml/day

**Open question for this ICP cycle:** Ca consumption rate — Salifert variability (±10 mg/L) has made this hard to pin down; estimated 3–6 mg/L/day. This ICP should help calibrate definitively.

**Watch item:** NO3 trending the wrong direction (3.6 → 2.2) despite TDO pellets — may need to reassess if it doesn't reverse soon.

**Ca pump update:**
| Date | Pump | Trident reading | Notes |
|---|---|---|---|
| Jul 15, 2026 | Reduced to 90 ml/day | 470 mg/L | Ca had been creeping up on Trident readings; pump trimmed from 100 ml/day. |
| Jul 16, 2026 | 90 ml/day | 461 mg/L | ~9 mg/L/day decline (Trident-based). Note: Trident Ca is known unreliable (offsets +5 to +67 mg/L per prior ICP cross-referencing) — treat this rate as a rough signal only. Get a Salifert reading to confirm before further pump adjustments. |
| Jul 17, 2026, 14:41 | 90 ml/day | **Salifert: 470 mg/L** | Salifert shows no decline from the earlier 470 mg/L baseline, despite Trident showing a drop to 461 the day before. This is exactly the kind of Trident/Salifert mismatch flagged earlier — hold at 90 ml/day and keep using Salifert (not Trident) as the basis for any further pump changes. Still above the 420–440 ceiling. |
| Jul 26, 2026 | 90 ml/day | Trident 440, **Salifert 460** | Ca trending down from 470 (Jul 17) to 460 — ~1.1 mg/L/day decline over 9 days at 90 ml/day. Gentle, controlled approach toward the 440 ceiling. No pump change needed; trend looks appropriate. |
| Jul 24, 2026 (approx.) | **Increased to 95 ml/day** | Adjusted remotely after noticing a small drop in Ca. This confirms the Jul 26 reading (460 mg/L) reflects **95 ml/day**, not 90 — meaning Ca actually held roughly steady (470→460, ~2 days of dosing at the new rate) rather than continuing its prior 90 ml/day decline trend. |
| Jul 31, 2026 | 95 ml/day | Trident 464 mg/L | Trident-only reading — no Salifert taken same day, so per this tank's established pattern this figure alone shouldn't be used to judge Ca directly. About 7 days into the 95 ml/day rate; a Salifert check would help confirm where Ca has actually settled. |
| Aug 20, 2026 | 95 ml/day | Trident 456, **Salifert 440** | Salifert now right at the top of the 420–440 target — good news, Ca has settled into range at 95 ml/day. Trident (456) shows its usual unreliable offset (+16 vs. Salifert here). No pump change needed. |

**Alk pump update:**
| Date | Pump | Notes |
|---|---|---|
| ~Jul 8, 2026 | 144 ml/day | Baseline rate. |
| Jul 24, 2026 (approx.) | **Increased to 160 ml/day** | Adjusted remotely after noticing Alk dropping via remote monitoring. Reported as "slowly coming back up" since the change — consistent with the Jul 26 reading (true ≈7.53 dKH) reflecting only ~2 days at the new rate, still catching up toward the 7.8 floor. |
| Jul 26, 2026 | 160 ml/day | Trident 7.01, Salifert 7.5 (true ≈7.53 via +0.52 offset) — still below the 7.8 floor but this reading may predate the full effect of the 160 ml/day increase, consistent with the reported recovery trend. Retest recommended in a few days to confirm Alk has climbed back into range at the new rate. |
| Jul 31, 2026 | 160 ml/day | Trident 7.56 → true ≈8.08 dKH (+0.52 offset) — **back in the 7.8–8.5 target range.** The 160 ml/day rate (set Jul 24) has fully caught Alk up after the earlier drop. No further pump change needed; continue monitoring. |
| Aug 20, 2026 | 160 ml/day | Trident 7.64 → true ≈8.16 dKH, Salifert 8.3 — both **comfortably in the 7.8–8.5 target range**, reasonably close agreement between methods. No pump change needed. |

**Mg check, Jul 26, 2026:** Trident 1341 → true ≈1358 mg/L (+17 offset), Salifert 1290 (51 mg/L gap, at/just past this tank's known "30–50 mg/L low" Salifert pattern — reinforces trusting Trident+17 over Salifert here). Slightly above 1300–1350 target but not a concern.

**Mg check, Jul 31, 2026:** Trident 1303 → true ≈1320 mg/L (+17 offset) — comfortably in the 1300–1350 target range.

**Mg check, Aug 20, 2026:** Trident 1293 → true ≈1310 mg/L (+17 offset, in range). First Salifert kit read 1230 — flagged as an outlier (80 mg/L gap, well beyond the tank's usual 30–50 mg/L low pattern). **Opened a fresh Salifert Mg kit same day — new reading: 1410 mg/L**, now 100 mg/L *above* the Trident+17 estimate, a different kind of disagreement than this tank's historical pattern. The old kit vs. new kit swing (1230→1410) strongly suggests the old kit had degraded, but the new kit's own reading still conflicts meaningfully with Trident+17.

**Last confirmed standalone Mg dose (BRS Mag-Mix) for this tank: June 3, 2026 — 78 days ago as of Aug 20.** This is well beyond the original ~17-day cadence estimate in the setup notes, yet Trident-based readings have stayed in the 1300–1360 range across every check since (Jul 13, 26, 31, Aug 20) — no sign of an actual crash despite the long gap. This suggests either the original 17-day estimate was overly conservative for this tank, or another source is contributing Mg that wasn't fully accounted for.

**Decision:** holding off on any Mg dose for now — no urgency given the consistent in-range Trident readings, and neither Salifert number (1230 or 1410) is trustworthy enough alone to act on given the kit discrepancy. **Plan:** retest with the new Salifert kit in 2–3 days alongside another Trident reading. If 1410 repeats consistently, that would suggest the Trident+17 offset itself may need recalibrating (worth an ICP cross-check at that point) — but one reading isn't enough to conclude that yet.

---

## S2 600 (formerly "Tank 90") — Baseline
*70 gal total system volume · ~65 gal current water volume (tank + sump)*

| Parameter | Reading (Salifert/Hanna) | Target | Status |
|---|---|---|---|
| Alkalinity | 8.1 dKH | 7.8–8.5 | ✅ In range |
| Calcium | 470 mg/L | 420–440 | 🔴 Above ceiling |
| Magnesium | 1410 mg/L | 1300–1350 | 🟡 Overshot (corrected from 1170→1380 recently, now creeping higher) |
| PO4 | 0.39 mg/L | 0.02–0.09 | 🟡 Improving from 0.54, still above ceiling |
| NO3 | 19.3 mg/L | 4–15 | 🔴 Above ceiling (ticked up from 18.7 despite WC) |

**Pump settings at time of sampling:**
- Alk (ESV Component 1): 10 ml/day (just restarted)
- Ca (ESV Component 2): OFF

**Trace elements — stopped, awaiting this ICP to confirm resume thresholds:**
- Cobalt: stopped at 0.83 µg/L, resume when <0.50
- Selenium: stopped at 0.732 µg/L, resume when <0.45
- Vanadium: stopped at 3.45 µg/L, resume when <2.0
- Fluoride: stopped after accidental overdose (~3.12 mg/L), resume only when <2.0
- Strontium: no further dosing (was 20.7 mg/L, >12 ceiling)

**Watch items:**
- **Mg/Ca swing pattern with Component 2:** after falling below floor three separate times (most recently Aug 16: 1350→1290), both Mg (1380) and Ca (470) are now *above* ceiling simultaneously as of Aug 21, after Part 2 ran continuously through and after the WC. Component 2 stopped today as a result. This back-and-forth (below floor → above ceiling within days) suggests the pump may be running too strong relative to actual consumption whenever it's on, rather than a simple ratio mismatch — worth dosing more conservatively and testing more frequently whenever Part 2 is restarted next, rather than leaving it running unattended for long stretches.
- NO3 moved wrong direction post-WC — check if WC cadence/volume is actually netting export
- Hammer recession — primary focus, target feed mysis every 2–3 days lights-out, photo every 3–4 days
- Lithium (807 µg/L) — confirmed benign/ESV-sourced, just tracking via WC dilution, not a concern

**Water change log:**
| Date | Volume | % of system | Notes |
|---|---|---|---|
| Jul 11, 2026 (approx.) | 20 gal (actual) | ~31% of ~65 gal current volume | ESV Alk pump confirmed OFF post-WC (Reef Crystals adds ~1 dKH). Counts as 1 of 2 planned WCs to dilute Fluoride overdose (~3.12 mg/L) back toward target. |
| Jul 12, 2026, 13:30 | — | ~24 hrs post-WC test | Alk 8.8 dKH (still above 8.5 restart threshold — ESV Alk stays off), Ca 470 mg/L (above 440 ceiling — ESV Ca stays off), Mg 1320 mg/L (back in 1300–1350 range, down from 1410 — good). |
| Jul 16, 2026, 14:17 | — | retest, 4.03 days later | Alk 7.3 dKH (below 7.8 floor), Ca 450 mg/L (still above 440 ceiling), Mg 1305 mg/L (still in range, low end). **Consumption rates calculated over this interval: Alk ~0.37 dKH/day, Ca ~5.0 mg/L/day, Mg ~3.7 mg/L/day.** |
| Jul 16, 2026 | — | ESV Alk restarted | Restarted ESV Alk Component 1 at **10 ml/day** (same rate as pre-WC, which previously held Alk in range). Retest planned ~2–3 days (Jul 18–19) — adjust up in small increments if not climbing back toward 7.8–8.5 by then. Ca pump remains OFF (450 mg/L, still above 440 ceiling; ~5 mg/L/day consumption should bring it into range around Jul 18). |
| Aug 16, 2026 | 25 gal (actual, up from the 20 gal planned) | ~38% of ~65 gal current volume | Prompted by Alk exceeding ceiling (8.9 dKH) and the third occurrence of Mg falling below floor (1290 mg/L) despite continuous Part 2 dosing. ESV Part 1 paused during WC; restart at reduced ~14–15 ml/day once Salifert confirms Alk below 8.5. Part 2 held as-is. Standalone BRS Mag-Mix top-up still planned post-WC based on retested Mg — a 25-gal (vs. 20-gal) change may have already given Mg more of a boost than expected, worth checking before dosing the full planned amount. |
| Aug 21, 2026 | — | post-WC retest, 5 days after the WC | Alk 8.1 dKH (back in the 7.8–8.5 target). Ca 470 mg/L (above 440 ceiling, up from 445 on Aug 16). Mg 1380 mg/L (above the 1350 ceiling too, up from 1290 on Aug 16 — Ca and Mg both climbing together while Part 2 ran continuously). **Actions: ESV Part 1 (Alk) restarted at 14 ml/day (down from 18). ESV Part 2 (Ca/Mg) stopped** — both halves of what it delivers are now over target simultaneously, a clearer stop signal than previous checks. No standalone Mg dose needed given Mg is now above target rather than below. |
| Aug 29, 2026 | 15 gal (actual) | ~23% of ~65 gal current volume | Fortnightly WC, one day ahead of the Aug 30 checkpoint — good adherence to cadence. **Confirmed: ESV Part 1 (Alk) paused for the WC, as planned. ESV Part 2 (Ca/Mg) remains off**, unchanged since Aug 21. Given Alk was holding flat at 8.6 (just over ceiling) before this WC, worth watching whether the change pulls it back into range on its own — retest before restarting Part 1. |

---

## Tank 50 — Current Status
*Not part of this ICP round, but tracked alongside since parameters are actively moving*

| Parameter | Reading (Jul 12) | Reading (Jul 31) | Reading (Aug 9) | Reading (Aug 16) | Target | Status |
|---|---|---|---|---|---|---|
| Alkalinity | 8.8 dKH | 7.7 dKH | 7.7 dKH | **7.7 dKH** | 7.8–8.5 | 🔴 Still flat — unchanged across 3 readings spanning pump-on, pump-off (during WC), and pump-restarted states |
| Calcium | 490 mg/L | 465 mg/L | 455 mg/L | **475 mg/L** | 420–440 | 🔴 Rose after the Aug 12 WC — likely WC contribution. ESV Ca stays off |
| Magnesium | 1365 mg/L | 1305 mg/L | 1275 mg/L | **1350 mg/L** | 1300–1350 | ✅ Top of range — standalone ~92 ml BRS Mag-Mix dose (plus WC) brought it up successfully, no further dosing needed |

**Dosing status (as of Aug 16):** 5-gallon WC performed Aug 12; ESV Alk paused during the WC as planned, then **restarted Aug 16 at 1.5 ml/day** — pump function confirmed working (not a hardware issue). ESV Ca remains off. **Diagnostic note:** Alk has now read exactly 7.7 dKH across three consecutive checks (Aug 9 pump-on, Aug 12–16 pump-off, and today post-restart) — the complete lack of movement across such different dosing states is unusual and suggests 1.5 ml/day may simply be too low to matter either way, though the pump itself works. **Recommend a closer retest in 3–4 days** (rather than the usual week+) to catch quickly whether the flat trend continues at the restarted rate — if so, increasing to ~3 ml/day is the likely next step.

**Water change:** 5-gallon WC completed Aug 12 (previous WC was Jul 11 — this closes out the overdue gap flagged earlier).

**Note:** Ca falling from 490 → 465 → 455 over Jul 12–Aug 9 was consistent with natural Hammer consumption (~1.1–1.3 mg/L/day); the Aug 16 uptick to 475 breaks that trend and is most likely attributable to the water change rather than a reversal of the underlying consumption pattern.

**Livestock:** Main Hammer colony (established, 20+ years). **Fish (previously undocumented in this log, but established 2+ years without issues): Melanurus wrasse, Sapphire damsel, Dwarf Flame angel, pair of Percula clownfish.** **New coral added Aug 29, 2026: Micromussa lordhowensis**, dipped in Brightwell ReVive for ~3 minutes (cut short from planned duration due to heavy mucus secretion — reasonable call), rinsed in tank water before introduction. Worth watching closely over the next several days for tissue recession or continued excess mucus, given the stress response during the dip. Tank parameters at time of introduction were reasonably stable (Alk had just moved into range at 8.0 on Aug 28) — decent timing. **Note:** while Dwarf Flame angels are sometimes known as occasional LPS nippers as a species, this individual has a 2+ year clean track record in this tank with no prior issues — a much stronger signal than general species tendency. Low concern; general post-introduction monitoring (mucus/tissue recovery) is the main thing to watch.

**Tank 50 — PO4/NO3 tracking (newly established, Sept 6, 2026):**
| Date | PO4 | NO3 | Notes |
|---|---|---|---|
| Jun 28, 2026 | 0.32 mg/L | — | From original setup notes — already flagged then as "improving from 0.55." |
| Sept 6, 2026 | 0.69 mg/L | 19.2 mg/L | **PO4 more than doubled since Jun 28** — a real degradation trend over ~10 weeks, not an isolated reading. NO3 also above the typical 4–15 ceiling used on other tanks (first NO3 data point for this tank). |
| Sept 12, 2026 (pre-WC) | 0.69 mg/L | 21.6 mg/L | PO4 flat vs. Sept 6 — no further worsening, but no GFO on this tank means water changes are the only active export lever. NO3 continuing to climb. Water change planned later today when lights come on. |

**Sept 6, 2026 — full readings:** Salifert — Alk 8.3 dKH (back in range after being off since Aug 30 — **Action: ESV Alk pump restarted at 3 ml/day**, the rate that worked before the prior overshoot). Ca 460 mg/L (unchanged from Sept 2, stable). Mg 1365 mg/L (down slightly from 1380, still just above ceiling, settling naturally). **No GFO on this tank (skimmer-only filtration)** — main nutrient export lever is water changes, currently fortnightly (last: Aug 28, next due ~Sept 11). Given the PO4 doubling trend, worth considering moving the next WC up rather than waiting the full interval, especially with the new Micromussa still settling in.

**Sept 12, 2026 — Tank 50, pre-WC readings:** Salifert — Alk 8.8 dKH (above the 8.5 ceiling, consistent with this pump's history of running a bit strong after a restart). Ca 475 mg/L (up from 460, still above the 440 ceiling but not dramatically). Mg 1350 mg/L (down from 1365, now right at the top edge of target — a small improvement). PO4/NO3 as above. **Water change planned for later today** — using the freshly-corrected 35 ppt batch from the mixing tank. **Plan: pause ESV Alk pump before/during the WC, hold off restarting until post-WC Salifert confirms below 8.5** (not necessarily restarting immediately at 3 ml/day — the WC alone may bring Alk into range without pump help).

**Sept 12, 2026 — Tank 50, WC completed + new GFO addition:** **8-gallon water change completed** (~16% of the ~50 gal system, matching the size of the prior WC rather than the smaller originally-planned volume — consistent given the elevated PO4/NO3 trend needed a real dilution, not just a routine top-up). **New addition: ~2 tablespoons of GFO placed in a mesh bag in front of the return pump intake** — this gives Tank 50 an actual PO4 export mechanism for the first time (previously skimmer-only with no GFO infrastructure). Note: a mesh-bag-in-flow-path setup is less controlled/efficient than a proper fluidized GFO reactor (like the ones on Tank 150 and S2 600) — flow-through exposure via mesh bag typically has less consistent contact time with the media. Worth treating this as a supplementary, lower-intensity intervention rather than expecting reactor-level results, and monitoring PO4 over the coming days to see how much effect it actually has.

**Sept 13, 2026 — Tank 50, post-WC readings:** Salifert — Alk 8.3 dKH (down from 8.8, back within the 7.8–8.5 target). Ca 455 mg/L (down from 475, improved but still above the 440 ceiling). Mg 1365 mg/L (essentially steady vs. 1350, right at the top of target). PO4 0.62 mg/L (down from 0.69 — modest improvement; too early to credit the new GFO mesh bag specifically over the WC dilution alone, but worth watching the next check for continued decline beyond what a single WC would explain). NO3 17.2 mg/L (down from 21.6 — good progress, still above the 15 ceiling). **Action: ESV Alk pump restarted at 3 ml/day** (same rate used previously, given it's worked reasonably well before).

---

## Daily Status Log

**July 12, 2026** — All daily dosing completed for Tank 150 and S2 600. Pump status confirmed:
- Tank 150: Alk (144 ml/day) and Ca (100 ml/day) automated pumps running normally. All daily trace elements dosed.
- S2 600: ESV Alk and Ca pumps both OFF (post-WC recovery — Alk 8.8, Ca 470, both above restart thresholds). Daily trace elements dosed as scheduled; Cobalt/Selenium/Vanadium/Fluoride remain stopped pending ICP.
- Tank 50: ESV Alk and Ca pumps both OFF (Alk 8.8, Ca 490, both above restart thresholds).

No pump restarts needed as of this date. Next checkpoints: Tank 150 Ca retest ~July 14, S2 600/Tank 50 Alk+Ca retest in a few days, ICP 3 & 4 results ~July 18.

**July 27, 2026** — Return from travel; trace dosing resumes today per plan. S2 600 post-travel readings and actions:
- Alk: 7.2 dKH (down slightly from 7.3 on Jul 16, despite ESV Alk running at 10 ml/day the entire interval — indicates 10 ml/day is insufficient to keep up with consumption). **Action: ESV Alk (Component 1) increased from 10 to 15 ml/day, retest in 2–3 days.**
- Calcium: 440 mg/L (exactly at the top of the 420–440 target — the ESV Ca restart threshold). **Action: ESV Alk (Component 1) and ESV Ca/Mg (Component 2) both set to 15 ml/day.** Since Component 2 carries both Ca and Mg together on this system, this restart also resumes Mg replenishment, consistent with the standing lesson that Component 2 is this tank's primary Mg source. Retest Salifert Ca/Mg in 3–4 days and adjust based on trend.
- Magnesium: 1290 mg/L (Salifert — below the 1300–1350 floor). **Caution: this tank's established offset is "Salifert reads Mg 30–50 mg/L low, trust ICP" — true Mg may actually be ~1320–1340 and back in range. Hold off on a Mg correction dose until confirmed by ICP or another data point; don't react to this single Salifert reading alone**, given the tank's history of Mg overcorrection swings.
- Also today: trace dosing resumes (Iron, Copper, Manganese, Chromium, Nickel, plus Cobalt/Selenium/Vanadium restart), and correction dosing begins (Potassium, Rubidium, Molybdenum per the RM ICP-MS tool plan). **Caesium deferred intentionally** — not currently in stock, will be added with the next supply order rather than purchased separately. Fluoride and Iodine remain stopped pending retest.

**July 31, 2026** — S2 600 readings (4 days after the Jul 27 pump restart at 15 ml/day each):
- Alk: 7.3 dKH (up only +0.1 from 7.2 on Jul 27 — 15 ml/day still not keeping pace with consumption). **Action: ESV Alk (Component 1) increased to 18 ml/day.** Retest in 3 days recommended (not feasible — see travel note below).
- Calcium: 445 mg/L (up from 440, now slightly above the 420–440 ceiling — minor overshoot, not urgent). Component 2 held, not increased.
- Magnesium: 1275 mg/L (down further from 1290 on Jul 27, despite Component 2 running — reinforces that Component 2 alone doesn't reliably hold Mg on this tank). **Action: standalone 180 ml BRS Mag-Mix stock dosed today** (estimated top-up, scaled proportionally from Tank 150's calibrated dose — not yet calibrated specifically for this tank/volume).
- **Travel gap flagged:** heading out of town for ~8 days starting today, no testing capability during that window (S2 600 has no Trident/remote monitoring the way Tank 150 does via Apex). Real risk of undetected Alk drift given this tank's repeated pattern of underdosing at each new rate — no way to catch or correct it mid-trip this time. Will resume testing upon return (~Aug 8).

**Tank 50, July 31, 2026** — Alk 7.7 dKH (below 7.8 floor — ESV Alk restarted at 1.5 ml/day). Ca 465 mg/L (still above 440 ceiling, declining from 490 on Jul 12 — ESV Ca stays off). Mg 1305 mg/L (back in target range). No further action pending retest.

**August 9, 2026** — Salifert readings for Tank 50 and S2 600 (both after a multi-week gap since last check):

**Second travel window (Aug 1–9):** away this entire period; Reef Moonshiner daily trace element dosing was **stopped on both Tank 150 and S2 600 starting Jul 31** (the day before departure) and remained paused through today. This is separate from the earlier Jul 18–26 travel pause — a second ~9-day gap in trace dosing for both tanks. Automated Alk/Ca pumps continued running throughout (per the readings below). **Trace element dosing should resume today (Aug 9)** for both Tank 150 and S2 600, now that testing/dosing has restarted. Note: this pause does not affect the correction-dosing plan from the Jul 15 ICP, since all of those doses completed by Jul 31 (before this pause began).

**Tank 50:** Alk 7.7 dKH (flat vs. Jul 31 despite 1.5 ml/day dosing — check pump function, consider increasing to ~3 ml/day). Ca 455 mg/L (down from 465, ESV Part 2 still off). Mg 1275 mg/L (below 1300 floor — standalone Mg top-up planned alongside this week's 5-gal WC). Last WC Jul 11 (29 days ago, overdue).

**S2 600:** Alk 8.5 dKH (up from 7.3 on Jul 31 — the 18 ml/day rate caught it up, now at top of range). Ca 440 mg/L (settled at target ceiling). Mg 1350 mg/L (up from 1275 — the 180 ml Mg top-up plus Part 2 dosing worked, now at top of range). All three parameters sitting at the top edge of target — no further rate increases recommended; next retest should indicate whether a slight trim is warranted.

**August 16, 2026 — Tank 50:** Alk 7.7 dKH (still flat — unchanged across pump-on, pump-off during WC, and pump-restarted states; pump confirmed functionally working, restarted at 1.5 ml/day). Ca 475 mg/L (up from 455, likely WC-related). Mg 1350 mg/L (up from 1275, top of range — the standalone ~92 ml BRS Mag-Mix dose plus the Aug 12 5-gal WC resolved the deficit). 5-gal WC completed Aug 12, closing out the overdue gap. Recommend a closer 3–4 day retest given Alk's persistent flat trend.

**August 16, 2026 — S2 600:** Alk 8.9 dKH (up from 8.5 — now **above** the 8.5 ceiling at the current 18 ml/day rate). Ca 445 mg/L (up from 440, minor overshoot). Mg 1290 mg/L (down from 1350, **below the 1300 floor again — the third occurrence of this pattern** despite Part 2 running continuously). **A 25-gallon water change was performed** (larger than the 20-gal originally planned; last WC before this was Jul 11; a standalone 180 ml BRS Mag-Mix dose was given Jul 31, separate from any WC). **ESV Part 1 (Alk) confirmed OFF as of this update, paused since the WC** — restart at a reduced ~14–15 ml/day once Salifert confirms Alk below 8.5 (don't restart at the old 18 ml/day rate, given it was what pushed Alk over ceiling in the first place). Part 2 held as-is; retest Mg before dosing the full planned standalone top-up, since the larger-than-planned WC volume may have already moved it more than expected. **Pattern note:** with Mg now having fallen below floor three separate times while Part 2 runs continuously, the fixed Ca:Mg ratio in the combined ESV Component 2 stock doesn't appear to match this tank's actual consumption ratio — worth considering a small recurring standalone Mg dose built into the routine going forward, rather than treating each dip as a one-off.

**August 21, 2026 — S2 600:** Salifert — Alk 8.1 dKH (back in range), Ca 470 mg/L (above 440 ceiling), Mg 1380 mg/L (above 1350 ceiling — both Ca and Mg over target simultaneously after Part 2 ran continuously through and past the WC). **ESV Part 1 (Alk) restarted at 14 ml/day. ESV Part 2 (Ca/Mg) stopped** — clearer stop signal than prior checks since both parameters were over target at once. No standalone Mg dose needed. **Pattern reframed:** after three below-floor Mg events, this is now a below-floor-then-above-ceiling swing, suggesting Part 2 may simply run too strong relative to consumption whenever active, not just a fixed-ratio mismatch. Priority retest set for Aug 24–25.

**August 22, 2026 — S2 600:** Hanna — PO4 0.68 mg/L (**highest recorded on this tank to date**, well above the 0.02–0.09 target and prior readings of 0.39–0.54). NO3 16.5 mg/L (modest improvement from the 19–23 range seen previously, just above the 15 ceiling). **GFO reactor restarted today, intended at 30 min/day (1:00–1:30pm)** — a deliberate reintroduction after being paused pending Hammer recovery, given how elevated PO4 has become. Follow the established ultra-conservative protocol: test PO4 every 3 days, cap the drop at 0.05 mg/L/week, watch the Hammer closely for any stress response to the reactor restarting. **[Correction, logged Aug 28: it was actually running 1 hour/day, not 30 min — this likely explains the Aug 27 PO4 drop rate being nearly 4× over the safety cap.]**

**August 22, 2026 — Tank 150:** Hanna — PO4 0.18 mg/L (above the 0.15 mg/L contingency trigger established earlier), NO3 1.4 mg/L (continuing to fall, well below the 4 mg/L floor and past the "2 weeks" window previously set for considering KNO3). **Actions:** GFO extended from 3 to 4 hrs/day (per the standing contingency plan). **Dosed ~32 mL Brightwell Aquatics NeoNitro** to raise NO3 toward ~3 ppm, per the product's own label instructions (confirmed from the actual bottle: 1 mL raises NO3 by 7.5 ppm per US-gallon, not the 5 ppm/gal figure found via web search — label take precedence). Per NeoNitro's instructions, retest NO3 and PO4 in 24 hours; if NO3 hasn't moved as expected, the system may be carbon-limited (would need pairing with Reef Biofuel/Katalyst and MicroBacter7 for full effect, per the product's intended protocol). **Note:** PO4 rising while NO3 falls is a divergent pattern worth watching as its own signal, not just two independent numbers to correct separately — this kind of N:P imbalance can itself stress SPS corals.

**August 23, 2026 — Tank 150:** Hanna — NO3 4.6 mg/L (up from 1.4 — back into the 4–15 target range, the NeoNitro dose worked as intended). PO4 0.14 mg/L (down from 0.18, trending the right direction under the 4 hr/day GFO rate, though still above the 0.09 ceiling). **No further NeoNitro needed** — hold and watch that NO3 doesn't drift back down. **Hold current GFO rate (4 hrs/day)** rather than increasing again — PO4 is already improving at a reasonable pace; revisit only if the next check shows it's stalled. Next retest recommended ~Aug 26–27.

**August 24, 2026 — S2 600:** Salifert — Alk 8.6 dKH (up from 8.1, slightly over the 8.5 ceiling even at the reduced 14 ml/day rate). Ca 460 mg/L (down from 470, declining naturally as expected with Part 2 off). Mg 1470 mg/L, retested same day at **1425 mg/L** — both readings elevated and roughly consistent with each other, but **physically implausible** given Part 2 (the Mg source) has been off since Aug 21; Mg should be flat or declining, not climbing ~90–140 mg/L higher. **Same Salifert Mg kit confirmed used for both this tank and Tank 150's Aug 24 test** — since Tank 150 gave a sensible, tightly-agreeing result (15 mg/L gap vs. Trident) with that same kit, a generally bad/degraded kit is now less likely. Points instead toward something specific to the S2 600 sample or testing process (contamination, handling, timing) rather than the kit itself — still unresolved, worth a clean careful retest before trusting either number. **No Mg action taken** given the reading can't be trusted. **Action: ESV Part 1 (Alk) trimmed to ~12 ml/day** (down from 14), retest in a few days.

**August 24, 2026 — Tank 150:** Mg — Trident 1273 → true ≈1290 (+17 offset), Salifert 1305. Only a 15 mg/L gap this time — much closer agreement than the prior 1230/1410 confusion, suggesting the new Salifert kit is behaving reasonably now. True Mg sits at/just below the 1300 floor — not urgent, but worth watching for a possible light top-up if it drifts further down.

**August 27, 2026 — S2 600:** Hanna — PO4 0.54 mg/L (down from 0.68 on Aug 22 — a 0.14 mg/L drop over 5 days, roughly **0.196 mg/L/week, nearly 4× over the tank's established 0.05 mg/L/week safety cap** for GFO). NO3 18.5 mg/L (up from 16.5, back above the 15 ceiling rather than continuing to improve). **Recommended (not yet confirmed as implemented): reduce GFO runtime now** — e.g., 15–20 min/day, or every-other-day at 30 min — given how far the PO4 drop rate exceeds the safety threshold. Watch whether the ~Aug 30 fortnightly WC helps correct NO3's reversal.

**August 27, 2026 — Tank 150:** Hanna — PO4 0.14 mg/L (unchanged from Aug 23 — **stalled**, the trigger point previously flagged for reconsidering the GFO rate). NO3 4.5 mg/L (steady vs. 4.6, holding at the bottom of the 4–15 target — fine).

**August 28, 2026 — Tank 150:** **Actions taken in response to the Aug 27 stalled PO4 reading:** (1) GFO schedule set to 12:00–16:00 (4 hours/day) — confirms holding at the existing 4 hr/day duration rather than extending to the suggested 5 hrs. (2) **GFO media replaced with fresh media today.** Since both plausible causes of the stall (runtime and saturated media) have now been addressed simultaneously, if PO4 still doesn't respond at the next check, that would point more strongly toward something else going on rather than either of these two factors.

**August 28, 2026 — Tank 50:** Salifert — Alk 8.0 dKH (up from 7.7 — **finally real movement** after weeks stuck flat, now within the 7.8–8.5 target). Confirms the Aug 24 increase to 3 ml/day was the right call. Ca 465 mg/L (down from 475, continuing its natural decline, still above the 440 threshold — no action needed).

**August 28, 2026 — S2 600:** Salifert — Alk 8.6 dKH (unchanged from Aug 24 — the trim to 12 ml/day hasn't pulled it down further, but it's also not climbing; essentially flat, just above the 8.5 ceiling). Ca 460 mg/L (unchanged from Aug 24 — also stabilized rather than continuing to decline). **Holding at 12 ml/day for now** rather than trimming again immediately; revisit if still at 8.6 on the next check. **GFO runtime error found and corrected:** the reactor had actually been running 1 hour/day since Aug 22, not the intended 30 min — **decreased to the correct 30 min/day today.** This resolves the mystery of the Aug 27 fast PO4 drop.

**August 30, 2026 — S2 600:** Salifert — Alk 8.6 dKH (unchanged for the third check in a row, whether Part 1 was running at 12 ml/day or off post-WC). Ca 410 mg/L (down sharply from 460 — **now below the 420 floor**, fast ~50 mg/L drop over 2 days with Part 2 off since Aug 21). Mg 1425 mg/L (still well above the 1350 ceiling, consistent with the recent unresolved elevated-Mg pattern on this tank). **Plan: retest Ca tomorrow (Aug 31)** before deciding on a correction. **Standalone Ca option identified: Seachem Reef Advantage Calcium** — on hand, would allow correcting Ca directly without affecting Mg, avoiding the conflict that restarting the combined Part 2 pump would create (Mg is already over ceiling and would climb further). Part 1 left off for now; retest Alk in 2–3 days to see if it starts declining now that the WC's contribution has faded.

**August 31, 2026 — S2 600, Ca resolved:** Retest came back at **475 mg/L**, a 65 mg/L jump from the prior day with no dosing in between — initially flagged as another implausible swing (echoing the unresolved Mg pattern on this tank). **Reinterpreted per your input:** the Aug 29 water change used Reef Crystals, which tends to mix Ca somewhat high — meaning a WC two days prior would be expected to *raise* Ca, not lower it. This makes the **Aug 30 reading (410) the likely outlier/bad test**, not Aug 31. The trend 460 (pre-WC) → 475 (post-WC) fits the expected pattern cleanly. **Conclusion: Ca is actually elevated, not deficient — no Seachem Calcium dosing needed.** This is a different (and more resolved) situation than the ongoing Mg test-reliability question, which remains open.

**August 31, 2026 — Tank 150, Trident milestone:** **Trident reagents changed and the machine recalibrated today.** Important going forward: the established offset formulas (Alk = Trident + 0.52; Mg = Trident + 17; Ca = Trident unreliable, Salifert only) were all calibrated against the *previous* reagent batch/calibration state. These offsets should not be assumed valid post-recalibration until re-confirmed against a fresh same-day Trident + Salifert (or Trident + ICP) comparison. Treat Trident-only readings with extra caution until that comparison happens — the upcoming Sept 15 ICP is a good opportunity to properly re-verify all three offsets under the new reagents/calibration. Note: this does not retroactively explain the Aug 28–30 Mg reading anomalies, which were Salifert-based and predate today's recalibration.

**September 2, 2026 — S2 600:** Salifert — Alk 8.1 dKH (settled back into the 7.8–8.5 range after being off since the Aug 29 WC). Ca 460 mg/L (down from 475, continuing natural decline, still above the 440 ceiling — no action). Mg 1365 mg/L (down from 1425, now just barely above the 1350 ceiling — getting close to settling on its own, no action). PO4 0.59 mg/L (up slightly from 0.56 — second consecutive check showing essentially flat/no real progress at 30 min/day GFO). NO3 16.9 mg/L (up from 14.7, back above the 15 ceiling — oscillating around that boundary rather than trending clearly either direction; no intervention). **Actions: ESV Part 1 (Alk) restarted at 12 ml/day** (conservative rate given how well it settled while off). **GFO increased to 1 hour/day** (corrected from an initially-logged 45 min) — the crash-risk concern is resolved after two flat checks and 30 min alone wasn't making meaningful PO4 progress, but **1 hour/day is the exact rate that caused the Aug 22–27 crash-risk incident** (nearly 4× over the 0.05 mg/L/week safety cap) when it ran at that rate by mistake. This time it's a deliberate choice, but given the history, **recommend testing PO4 in 2 days rather than the standard 3**, to catch early if it starts dropping too fast again.

**September 6, 2026 — S2 600:** Salifert — Alk 8.3 dKH (holding steady in range at 12 ml/day, no change needed). Ca 410 mg/L (down from 460, now below the 420 floor — Part 2 has been off since Aug 21). Mg 1230 mg/L (down from 1365, now below the 1300 floor too — same driver as Ca). **Both parameters now low simultaneously** — a resolution of the earlier Aug 30 conflict (where Ca was low while Mg was high, meaning Part 2 would have fixed one while worsening the other). Hanna — PO4 0.59 mg/L (**completely flat vs. Sept 2**, despite ~4 days at the intended 1 hour/day GFO rate). **Mystery resolved: the GFO timer had stopped working**, meaning the reactor wasn't actually running during this period despite being set to 1 hour/day — now fixed and confirmed running. This explains the flat PO4 cleanly (no reactor activity, not media saturation or an unexpected consumption source). NO3 15.9 mg/L (marginal improvement, still just above the 15 ceiling, no action). **Action: ESV Part 2 (Ca/Mg) restarted at 12 ml/day, matching Part 1's rate** — since both Ca and Mg are now low together, restarting serves both needs at once rather than the previous conflict. **Equipment reliability note:** this is the second GFO-related equipment/setting issue on this tank (the earlier Aug 22–28 runtime mix-up, now a timer failure) — worth periodic physical confirmation the reactor is actually running as intended, not just trusting the schedule/timer setting alone going forward.

**September 2, 2026 — Tank 50:** Salifert — Alk 9.1 dKH (up from 8.6 on Aug 30, now further above the 8.5 ceiling — **ESV Alk pump confirmed off since Aug 30**, ruling out active dosing as the cause). Most likely explanation: a delayed/gradual effect from the Aug 28 water change (8 gal, Reef Crystals) — similar to the pattern already observed on S2 600, where this salt mix appears to run generally rich, not just on Ca. A 5-day lag is a bit of a stretch but not implausible given a larger-than-typical WC and slow tank consumption. Ca 460 mg/L (down from 465 — normal decline, no concern). Mg 1380 mg/L (down from 1395 — normal decline, no concern). **No action needed** — pump already correctly off; retest in a few days to confirm Alk starts declining now that it has no active source.

**September 2, 2026 — Tank 150, full data set + post-recalibration offset check:**
- Trident (12:00pm): Alk 7.74, Ca 418, Mg 1316
- Salifert (5:30pm): Alk 8.5, Ca 425, Mg 1305
- Trident (6:00pm): Alk 7.54

**Mg:** Trident 1316 + old offset (+17) = 1333 predicted vs. Salifert 1305 actual — 28 mg/L gap, consistent with the tank's established Salifert-reads-low pattern (30–50 mg/L). Old offset appears to still hold reasonably well.

**Alk — significant finding:** the 6pm Trident (7.54) and 5:30pm Salifert (8.5) are close enough in time to treat as a clean same-moment comparison. Old offset (+0.52) would predict 8.06; actual Salifert is 8.5 — **implied new offset is closer to +0.96, nearly double the old value.** Additionally, the Trident's diurnal shape looks inverted from this tank's established pattern: noon 7.74 → 6pm 7.54 is a *decline*, whereas historically Alk rises through the day toward evening. This suggests the recalibration may have changed more than a simple fixed offset. **Decision: retire the +0.52 formula for now. Don't yet commit to +0.96 either** — one comparison isn't enough to lock in a new constant, especially with the unexplained diurnal-shape anomaly. **Salifert is the primary trusted source for Alk decisions until more close-timed Trident/Salifert pairs are collected.** The Sept 15 ICP is the next real opportunity to properly re-anchor the Trident offsets under the new reagents/calibration.

**Ca:** Salifert 425 remains the trusted number as always (Trident 418 disregarded, per established pattern).

**Tank status:** Alk 8.5 at the top of target (not over). Ca 425 solidly in range. Mg 1305 at the low end of the 1300 floor — no dosing changes needed today, but worth watching given limited buffer.

**August 30, 2026 — Tank 50:** Salifert — Alk 8.6 dKH (up from 8.0 on Aug 28, now above the 8.5 ceiling — likely an artifact of the larger-than-planned 8-gal WC on Aug 28 adding more Alk via Reef Crystals than a standard 5-gal change would). Ca 465 mg/L (unchanged from Aug 28 — stable). Mg 1395 mg/L (above the 1300–1350 ceiling, also likely WC-related). **Action: ESV Part 1 (Alk) paused**, retest in a few days — same pattern as used successfully on S2 600 for Alk overshoots. No Ca or Mg action needed; both should settle naturally.

**August 31, 2026 — S2 600:** Hanna — PO4 0.56 mg/L (up slightly from 0.54 on Aug 27 — essentially flat over 4 days at the corrected 30 min/day GFO rate; the runaway-drop risk from the 1-hour mistake is resolved, though real progress toward target is still slow). NO3 14.7 mg/L (down from 18.5 — **back into the 4–15 target range**, likely helped by the Aug 29 WC). **Holding GFO at 30 min/day** for at least one more 3-day cycle before considering any increase, given this tank's GFO instability history — building confidence in the safe rate takes priority over speed right now.

**August 28, 2026 — Tank 50:** Water change completed — **8 gallons actual, larger than the planned 5 gallons** (~16% of the 50-gal system, vs. the ~10% originally planned). Follows the Aug 26 fortnightly WC checkpoint (2 days late). ESV Alk should have been paused before/during — confirm this happened and restart once Salifert confirms below 8.5, per standard practice. Given the larger volume, worth watching for a bigger-than-usual Ca/Mg bump on the next test, similar to what's been seen on S2 600 after larger-than-planned water changes.

**August 24, 2026 — Tank 50:** Alk still exactly 7.7 dKH — confirmed stuck even after the pump restart, a full water change, and over a week of dosing at 1.5 ml/day with pump function verified. **Action: ESV Alk increased to ~3 ml/day today**, acting on the standing contingency plan rather than continuing to wait.

---

## ICP Results Received — July 15, 2026

*Lab analysis date: July 15. Samples were collected July 8 (before dosing, before lights) — these values reflect tank chemistry as of July 8, not current-day conditions.*

### Tank 150 — ICP 4 (MSR236096)

| Parameter | ICP (true) | Compare to | Notes |
|---|---|---|---|
| Calcium | 454 mg/L | Trident 486 / Salifert 470 (both Jul 8) | Trident offset this cycle: +32 mg/L — within the established +5 to +67 unreliable range. Salifert ran ~16 high. Reinforces Salifert-only for Ca decisions. |
| Magnesium | 1357 mg/L | Trident 1327 → formula (+17) predicted 1344 | Formula landed within 13 mg/L of true value — holds up reasonably well. |
| Phosphate | 0.051 mg/L | Hanna 0.13–0.14 (Jul 8) | ICP shows in-range (0.02–0.09 target); Hanna showed above ceiling same week — worth a fresh Hanna check now. |
| Nitrate | 1.99 mg/L | Hanna 2.2–3.6 | Confirms NO3 is genuinely low, not a Hanna artifact. |
| Fluoride | 1.05 mg/L | — | Post-correction-cycle level (cycle completed Jul 6). |
| Alkalinity | 8.26 dKH | Trident 7.91 (Jul 8) → true 8.43 via +0.52 offset | Direct ICP alk reading available this cycle; in target range 7.8–8.5. |
| Salinity | 37.8 PSU | — | Slightly above the usual 34–35 target — worth a refractometer cross-check. |
| Barium | 8.56 µg/L | — | Post-correction-cycle level. |
| Strontium | 7.2 mg/L | — | Post-correction-cycle level. |
| Zinc | 0.25 µg/L | — | Post-correction-cycle level. |
| Iron | 0.03 µg/L | — | Low — likely pre-dose trough (sample taken before daily dosing per protocol). |
| Copper | 0.24 µg/L | — | Likely pre-dose trough. |
| Manganese | 0.14 µg/L | — | Likely pre-dose trough. |
| Cobalt | 0.21 µg/L | — | No established Tank 150-specific ceiling. |
| Chromium | 1.23 µg/L | — | — |
| Selenium | 0.369 µg/L | — | — |
| Vanadium | 0.76 µg/L | — | — |
| Nickel | 3.09 µg/L | Dashboard target ~2.5 | Slightly above; minor, not flagged as urgent. |
| Iodine | 98.6 µg/L | Target 75–95 | Slightly above ceiling; minor. |
| Lithium | 412 µg/L | — | Informational; BRS 2-part system avoids ESV lithium accumulation issue. |
| Silicate | 238 µg/L | — | Informational. |

**No stop/resume trace actions needed for Tank 150** — this ICP mainly confirms the existing Salifert-only Ca approach and validates the Mg offset formula.

### S2 600 — ICP 3 (MSR235795)

| Parameter | ICP (true) | Compare to | Notes |
|---|---|---|---|
| Calcium | 471 mg/L | Salifert 470 (Jul 8 baseline) | Excellent agreement — Salifert has been accurate for Ca on this tank. |
| Magnesium | 1428 mg/L | Salifert 1410 (Jul 8) | Close match, consistent with known "Salifert reads low" pattern here. |
| Phosphate | 0.331 mg/L | Hanna 0.39–0.54 | Same conclusion (well above ceiling), different magnitude due to method. |
| Nitrate | 23.02 mg/L | Hanna 18.7–19.3 | Confirms still above ceiling. |
| Nitrite | 0.046 mg/L | *(new — not previously tracked)* | Small but present; worth watching. |
| Alkalinity | 8.22 dKH | Salifert 7.3 (afternoon Jul 16) | ICP reflects Jul 8 sample, predates the Alk decline/restart — not directly comparable to the Jul 16 low reading. |
| Salinity | 37.1 PSU | — | Slightly above the usual 34–35 target — worth a refractometer cross-check. |
| Nickel | 3.27 µg/L | Dashboard target ~2.5 | Slightly above; minor. |
| **Iodine** | **227.6 µg/L** | **Target 75–95** | 🔴 **Over 2× ceiling** — same scale of deviation as the Cobalt/Selenium/Vanadium overcorrection last cycle. Recommend stopping Iodine dosing (6–8 drops/day) until retested and back in range. |
| Lithium | 677 µg/L | Was 807 µg/L (prior ICP) | Declining as expected via water-change dilution — not a concern. |
| Strontium | 16.3 mg/L | Was 20.7 mg/L (prior ICP), no-dose threshold <12 | Declining but still above threshold — no dosing. |

**Resume-threshold trace elements:**

| Element | ICP value | Resume threshold | Verdict |
|---|---|---|---|
| Cobalt | 0.23 µg/L | <0.50 | ✅ Clear to resume |
| Selenium | 0.31 µg/L | <0.45 | ✅ Clear to resume |
| Vanadium | 1.23 µg/L | <2.0 | ✅ Clear to resume |
| Fluoride | 2.04 mg/L | <2.0 | 🔴 Still just above — keep stopped, recheck after travel |
| Iodine | 227.6 µg/L | back in 75–95 range | 🔴 Over 2× ceiling — stop dosing, recheck after travel |

**Decision:** Since trace dosing is paused for travel Jul 18–26 regardless, hold off resuming Cobalt/Selenium/Vanadium until return (**Monday, July 27**, confirmed) rather than starting them one day before the pause. Fluoride, Strontium, and now Iodine all stay stopped either way — recheck Fluoride and Iodine specifically after the trip, with Iodine being the bigger outlier of the two.

---

## Correction Dosing Plan — from Reef Moonshiner's ICP-MS Tool (computed Jul 17, 2026)

*Computed directly from the actual RM ICP-MS Assessment tool (Rev. R11a) using the Jul 15 ICP results. Corrections scheduled starting Jul 27 (end of travel hold). Going forward, correction dosing is computed fresh from each ICP rather than following a fixed calendar cycle.*

### Tank 150 (150 gal)

| Element | Target | Dose | Duration | Days |
|---|---|---|---|---|
| Barium | 15 µg/L | 36.57 ml/day | 1 day | Jul 27 |
| Molybdenum | 15 µg/L | 14.76 ml/day | 1 day | Jul 27 |
| Rubidium | 300 µg/L | 17.38 ml/day | 1 day | Jul 27 |
| Potassium | 410 mg/L | 220.17 ml/day | 1 day | Jul 27 |
| Caesium | 5 µg/L | 1.08 ml/day | 2 days | **Deferred** — not in stock, will add with next supply order |
| Strontium | 10 mg/L | 9.81 ml/day | 3 days | Jul 27–29 |
| Zinc | 5 µg/L | 0.90 ml/day | 3 days | Jul 27–29 |
| Fluoride | 1.5 mg/L | 51.10 ml/day | 5 days | Jul 27–31 |
| Calcium, Magnesium, Nickel | — | **No correction needed** | — | already at/above target |

### S2 600 (65 gal)

| Element | Target | Dose | Duration | Days |
|---|---|---|---|---|
| Potassium | 410 mg/L | 85.36 ml/day | 1 day | Jul 27 |
| Rubidium | 300 µg/L | 20.37 ml/day | 1 day | Jul 27 |
| Molybdenum | 15 µg/L | 6.03 ml/day | 2 days | Jul 27–28 |
| Caesium | 5 µg/L | 0.42 ml/day | 2 days | **Deferred** — not in stock, will add with next supply order |
| Calcium, Magnesium, Strontium, Barium, Fluoride, Zinc, Nickel | — | **No correction needed** | — | already at or above target |

**Data gap:** Boron and Bromine cannot be assessed — neither ICP-MS CSV contains columns for them. Any tool output suggesting otherwise is an artifact of leaving those fields blank, not a real reading.

**Daily elements clarified (per Handbook):** Cobalt, Selenium, Chromium, Iron, Manganese, Copper are daily-dosed at small standard increments — they are not "correction-band" elements, and low ICP readings for these don't indicate deficiency the way Calcium or Magnesium would. Vanadium and Iodine are dosed daily *until* their target is reached (1–2 µg/L and 75–95 µg/L respectively), then maintained — Iodine on S2 600 is currently well above that range (227.6 µg/L) and should stay stopped until retested.

---

## Action Items
- [x] Tank 150: Salifert Ca reading obtained (470, later retested 470 again Jul 17)
- [ ] Tank 150: monitor NO3 trend — consider KNO3 if not >4 mg/L within 2 weeks
- [ ] Tank 90/S2 600: continue Hammer mysis feeding + photo tracking
- [ ] Tank 90/S2 600: reassess NO3 export strategy if next WC doesn't show a drop
- [ ] Tank 90/S2 600: watch Mg — don't let ESV Ca stay off long enough to crash it again
- [ ] Tank 50: not part of ICP rounds so far — keep Salifert checks going
- [ ] **Post-travel (Monday, July 27): resume Cobalt, Selenium, Vanadium dosing on S2 600** (all confirmed clear by ICP 3); also assess Iodine (was 227.6 µg/L, over 2× ceiling) before resuming
- [ ] **Post-travel: recheck Fluoride on S2 600** — was 2.04 mg/L, just above the 2.0 resume threshold
- [ ] Tank 150: recheck Hanna PO4 — ICP showed in-range (0.051) but Hanna showed above ceiling same week

---

## Livestock Record — S2 600

**Yellow Tang — lost during travel window (Jul 18–26, 2026), exact date unspecified.** Caretaker reported irregular/disoriented swimming, loss of balance, bumping into rockwork prior to death — consistent with an end-stage presentation rather than a distinct standalone event.

**Timeline leading up to loss:**
- Appetite loss and hiding observed starting ~Jul 16
- Smooth white spots noted across mouth, between eyes, tail, and dorsal fin — no fuzziness, no lateral line involvement
- Photo posted to Humble.fish for community diagnosis; Humblefish's own read was HLLE
- Accidental Fluoride overdose on S2 600 occurred ~Jul 9 (reached ~3.12 mg/L, target 1.5 mg/L), diluted down via subsequent water changes over the following weeks
- Iodine also found significantly elevated on the Jul 15 ICP (227.6 µg/L vs. 75–95 target)

**Working assessment (not a confirmed necropsy diagnosis):** HLLE most likely explains the visible skin/fin spots. The disoriented, balance-loss presentation prior to death is well-documented in fish as a nonspecific end-stage sign of severe systemic compromise — plausible contributing mechanisms include gill damage and/or nerve damage from the chronic Fluoride overdose exposure (both documented effects of chronic fluoride toxicity in fish), and/or secondary infection through HLLE lesions. No single cause could be confirmed from available information.

**Outcome:** All other livestock in S2 600 (Micomussa, Hammers, other fish) unaffected and reported healthy as of Jul 27. No indication of a tank-wide water quality event — loss appears isolated to this individual fish.

**Takeaway for future stocking:** Yellow tangs are a species with above-average susceptibility to HLLE, ich, and general stress-related decline — worth factoring into future livestock choices for this system, and worth watching any future tang closely for early spot/behavior changes given this history.

---

## Lighting — S2 600 (Orphek Compact iCon)

**August 16, 2026 — New custom LPS lighting program started today**, replacing the stock Helius program. Context: suspected the standard Helius intensity/photoperiod (12 hrs, SPS-tuned defaults) was contributing to the Hammer corals looking bleached. Tank has no SPS — just 2 Hammers and 1 Micromussa.

**Fixture channels (Orphek Compact iCon, 6-channel):**
| Channel | Function | Range |
|---|---|---|
| Ch1 | Sunrise & Sunset (warm white, amber, IR) | ~6000K |
| Ch2 | Solar Noon (bright white, cyan) | ~18,000K |
| Ch3 | Cyan / Ice Blue | 470–490nm |
| Ch4 | Blue | 447–470nm |
| Ch5 | Violet | 420–430nm |
| Ch6 | UV/Violet | 390–415nm |

**New program target values (peak/solar-noon point), built from Helius as a base:**
| Channel | Target % |
|---|---|
| Ch1 | 20–25% |
| Ch2 | 30–35% |
| Ch3 | 40–45% |
| Ch4 | 50–55% |
| Ch5 | 55–65% |
| Ch6 | 35–45% |

Photoperiod shortened from Helius's default ~12 hrs to **8–9 hrs**. Rationale: lower overall intensity appropriate for an LPS-only tank (no SPS to feed), while shifting the channel balance toward violet/blue (Ch5/Ch6) relative to white (Ch2) to enhance visible coral fluorescence without raising total light energy.

**Rollout method:** Using Orphek's built-in **Acclimation mode** starting Aug 16 — runs a uniform ramp across all 6 channels (30% Day 1, +3%/day, reaching 60% on Day 10), then automatically switches to the new custom program on **Day 11 (~Aug 26)**. Note: this transition is a step change, not fully continuous, since Acclimation's uniform ramp doesn't match the differentiated per-channel targets above (e.g., Ch2 will drop from 60%→30-35% at handoff, Ch5 will stay roughly flat). Plan to keep the custom program dialed back to ~80–90% of target values for 1–2 weeks after the Day 11 handoff, then step up to full targets — watching the Hammers and Micromussa closely at each stage given the Hammer's prior stress/recession history.

**Watch for:** any retraction, paling, or recession worsening at each step-up — hold or back off rather than pushing forward on schedule if seen. Target comfort range for LPS is roughly 50–150 PAR at coral height if a PAR meter becomes available to confirm.

---

## DIY Supplement Recipes

Both recipes target a **100 µg/mL** concentration, matching the equivalent RM Classic products.

**Iron — DIY Ferrous Gluconate**
- Compound: BulkSupplements Ferrous Gluconate (12% Fe)
- Recipe: 0.833 g powder per 1 L RO/DI water, **plus 20 mg citric acid**
- Citric acid brand: **Essencea 100% pure citric acid, anhydrous** — confirmed suitable. Functions as a chelating/stabilizing agent here, not a precise stoichiometric reactant, so the anhydrous-vs-monohydrate distinction doesn't matter; pure anhydrous with no fillers/anti-caking agents is the cleaner choice.
- Storage: amber bottle, refrigerated

**Manganese — DIY Mn Gluconate**
- Compound: BulkSupplements Manganese Gluconate (12% Mn)
- Recipe: 0.833 g powder per 1 L RO/DI water — no citric acid needed
- Storage: HDPE bottle, room temperature

**Scaling:** keep the 0.833 g/L ratio for any batch size (e.g., 0.417 g + 10 mg citric acid for a 500 mL Iron batch). Use a scale precise to sub-gram (e.g., 0.001g) given the small quantities involved.

**Batch log:**
| Date mixed | Element | Batch size | Notes |
|---|---|---|---|
| ~Jun 18, 2026 | Iron | 500 mL | Previous batch — lasted ~2 months in the fridge before this new batch replaced it. Good reference point for expected shelf life. |
| **Aug 17, 2026** | **Iron** | **1 L, split into two 500 mL bottles** | Fresh batch. Track open-date separately per bottle once each is put into active use — keep the second bottle sealed until the first runs out for best stability. |
| **Aug 17, 2026** | **Manganese** | **1 L, split into two 500 mL bottles** | Fresh batch, same split-bottle approach as the Iron batch — keep the second bottle sealed until the first runs out. |

---

## Event — Tank 150 Rockscape / Ricordea Removal (Sept 3, 2026)

**Status: COMPLETED as planned, September 3, 2026.**

**Scope:** Removed only the specific live rock pieces colonized with orange Ricordea anemones (not a full rockscape replacement) — as much of the original, uncolonized rock kept in place. Reason: overgrowth of orange Ricordia continuing to take real estate and sting SPS and Torch corals.

**Water change:** ~50% — retained 50% original tank water, added 50% new saltwater. **Salt used: Fritz RPM (blue box)**, not the tank's usual Reef Crystals. Fritz RPM's stated fresh-mix parameters at 35 ppt: Calcium 400–450 ppm, Magnesium 1300–1400 ppm, Alkalinity 8.0–9.0 dKH — essentially in line with this tank's own targets (Ca 420–440, Mg 1300–1350, Alk 7.8–8.5), unlike Reef Crystals which has shown a tendency to run noticeably high (especially Ca) on the other tanks in this project. **Practical implication:** the Sept 4 baseline test and following days should give a cleaner read of the tank's real post-event state, since half the water isn't skewed upward by the salt mix itself the way readings have been on S2 600/Tank 50 after Reef Crystals changes.

**Sept 4, 2026 — Baseline test reveals a significant Ca/Mg crash:**
- Trident: Alk 7.45, Ca 363, Mg 1125
- Salifert: Alk 8.0, Ca 360, Mg 1080
- pH: 8.03 (normal — rules out a broad chemistry collapse)

**Alk is fine and actually clarifies the Trident offset question:** Trident+0.52 predicts 7.97, matching Salifert's 8.0 almost exactly. This is a cleaner same-day comparison than the Sept 2 pair (which had a noon/evening timing mismatch) — **the original +0.52 offset appears to still hold**; the earlier "offset may have doubled" concern was likely a diurnal-timing artifact, not a real recalibration shift.

**Ca and Mg crashed hard, with no plausible explanation from normal consumption:**
- Ca: 460 (Sept 2) → ~360 (Sept 4) — ~100 mg/L drop, mostly within ~1 day of the Ca pump being off (pump paused Sept 3).
- Mg: ~1305–1320 (Sept 2) → ~1080–1125 (Sept 4) — ~200 mg/L drop over the same window.
- Neither drop is explainable by coral consumption at any rate previously established for this tank, nor by the water change itself (Fritz RPM's parameters are in-range, not depleting).
- **Leading hypothesis:** the newly introduced rock, even though described as cured, may not have been fully equilibrated to this tank's specific water chemistry, and is actively adsorbing/reacting with dissolved Ca²⁺ and Mg²⁺ as it settles in. Normal pH (8.03) argues against broad CaCO3 precipitation (which would also depress Alk) and is more consistent with an isolated Ca/Mg-specific mechanism.

**Corrective action taken (Sept 4 evening):**
- **Mg:** 250 mL BRS Mag-Mix stock dosed (mixed at 1427 g/gallon). Using the S2 600-calibrated rate of ~102.5 mg elemental Mg/mL, this should raise Mg by ~45 ppm to roughly ~1145. Plan: continue splitting the full correction (target ~1300, a conservative first step short of the 1350 ceiling) over the following days, recalibrating the mg/mL rate based on tomorrow's actual result.
- **Ca:** 200 mL CaCl2 stock dosed (standard "1 bottle per gallon RO" mix, estimated ~54,600 mg/L elemental Ca based on the Handbook's standard 200g/L recipe — lower confidence than the Mg estimate since no clean historical calibration point exists for this tank's actual stock). Should raise Ca by ~19 ppm to roughly ~380. Target ~420 (conservative first step short of the 440 ceiling), to be reached via continued split dosing over the next 2–3 days.
- **ESV Ca pump restarted at 95 ml/day** (the pre-event rate) — kept on rather than off, since at this far below floor there's no realistic overshoot risk, and its role right now is preventing further decline from ongoing coral consumption while manual doses close the deficit. **Open question:** whether 95 ml/day remains the correct rate depends on whether the rock effect is a one-time equilibration (mostly finished) or ongoing (still pulling Ca down) — tomorrow's retest will clarify which.
- **Retest planned for Sept 5** to confirm the Mg mg/mL calibration, assess Ca's trajectory, and determine remaining correction doses and whether the 95 ml/day Ca pump rate needs adjustment.

**Sept 4, 2026 — PO4/NO3 and GFO:** Hanna — NO3 4.7 mg/L (fine, stable at the bottom of target). PO4 0.24 mg/L (**up from the pre-event stalled 0.14**, the opposite of what the "detritus removal will lower PO4" hypothesis predicted — likely explained by organic material/phosphate released during the cutting/remounting disruption itself, a temporary effect rather than a sign detritus removal didn't help). **GFO restarted at 2 hours/day** (conservative restart, not the pre-event 4 hrs/day) given PO4 is trending the wrong direction, balanced against not wanting to risk another crash-style swing while the tank has multiple other variables (Ca/Mg correction) already in flux. Retest PO4 in 2–3 days to assess whether 2 hrs/day is sufficient to reverse the upward trend.

**Sept 5, 2026 — Ca/Mg correction, calibration confirmed:**
- Trident: Alk 8.03, Ca 390, Mg 1143. Salifert: Ca 375, Mg 1125.
- **Mg calibration validated:** predicted ~1145 from the Sept 4 250 mL dose; actual Trident 1143 — essentially exact. The ~102.5 mg elemental Mg/mL rate holds for this tank. Salifert (1125) vs. Trident+17 true (~1160) gives a ~35 mg/L gap, consistent with this tank's normal 30–50 mg/L low pattern — no surprises.
- **Ca calibration validated:** predicted ~380 from the Sept 4 200 mL dose; actual Salifert 375 — close match. The ~54,600 mg/L stock estimate holds. The 95 ml/day pump added negligible detectable contribution over 24 hrs, as expected for a slow maintenance rate.
- **Alk:** Trident 8.03 → true ≈8.55 using the confirmed +0.52 offset — just above the 8.5 ceiling, but no active dosing occurring, so not concerning; monitor only.
- **Action: dosed 250 mL Mg + 250 mL Ca stock tonight.** Projected results for Sept 6 retest: Mg ~1188 (Trident), Ca ~399 (Salifert). Remaining gaps: Mg ~112 ppm to 1300 target (likely 1–2 more nights at this pace), Ca ~21 ppm to 420 target (next dose likely a smaller top-up rather than another full 250 mL). **Daily Reef Moonshiner trace elements also dosed today on both Tank 150 and S2 600**, alongside the corrective Ca/Mg doses — routine trace dosing continues uninterrupted throughout the Tank 150 recovery, consistent with the earlier guidance that daily elements shouldn't be paused during this kind of event.

**Sept 6, 2026 — Important correction: Alk and Ca pumps were never turned off post-event.** Contrary to earlier log entries, **both ESV pumps have been running continuously since the day after the water change** — Alk at 160 ml/day, Ca at 95 ml/day (i.e., the pre-event rates, unchanged). This reframes the Alk trend: readings climbing from ~8.0 (Sept 4) to 8.75/8.6 (Sept 6, Trident/Salifert) reflect **active continuous dosing pushing Alk past ceiling**, not passive post-event settling as previously assumed.

**Readings (Sept 6):** Trident — Alk 8.23, Ca 419, Mg 1154 (morning). Salifert — Alk 8.6, Ca 390, Mg 1140. Hanna — PO4 0.19 (down from 0.24, GFO at 2 hrs/day working as intended, hold current rate), NO3 6.5 (fine, within target).

**Mg calibration note:** the borrowed S2 600 rate (~102.5 mg/mL) has now underperformed on two consecutive nights — predicted +45 ppm, actual gains ~+13 to +32 ppm each time. Likely explanation: the stock concentration or actively-recovering coral consumption differs from the S2 600 baseline this rate was borrowed from. Going forward, Mg doses are being recalibrated day-by-day from actual results rather than projected multiple nights ahead.

**Ca:** gains have consistently underperformed predictions too (~+15 ppm actual vs. +19–24 predicted each night), but predictably — likely reflects elevated real consumption from actively-recovering/calcifying SPS on top of the continuously-running 95 ml/day pump, rather than a calibration error.

**Actions taken:**
- **ESV Alk pump reduced from 160 to 130 ml/day** — the continuous full pre-event rate was pushing Alk past ceiling; stressed/recovering corals plausibly have temporarily reduced Alk demand versus pre-event levels. Retest Alk in 2 days to check the new rate.
- **250 mL Ca stock dosed tonight; Ca pump held at 95 ml/day (unchanged)** — continuing the manual top-up to close the remaining gap toward the 420 target while keeping the pump at its established rate.
- **Mg: 250 mL dosed tonight (unchanged amount)** — no overshoot risk yet, still well below 1300 target; next dose will be recalculated from tomorrow's actual result rather than a multi-night projection.

**Biological filtration safety net:** 3 large pieces of fully cured/cleaned live rock (no anemones) from the sump used to help maintain bacterial colonization.

**SPS/Torch handling:** All SPS cut free and remounted onto the new rock surface — completed same day.

**Post-event status (evening of Sept 3):** Torches relatively closed; SPS producing mucus — both consistent with expected short-term stress response to handling and the water change, not necessarily concerning at this stage. Strong flow maintained, skimmer running well. **Water still cloudy** — filter floss pad added to the sump return area to help clear particulates; needs monitoring/changing once it loads up with debris (potentially within hours given how cloudy the water is).

**Sept 5, 2026 — Torch recovery confirmed:** Torches now back to pre-water-change condition, nicely open. A good visual sign the tank is stabilizing well — Torches/Euphyllia tend to be a reliable bellwether for LPS recovery, and full reopening despite the Ca/Mg crash suggests either the correction dosing is working faster than the raw numbers alone would indicate, or the crash was short-lived enough to avoid lasting stress.

**SPS status (Sept 5):** Reduced polyp extension compared to pre-event, but not fully closed — a normal part of the expected recovery timeline given the physical cutting/remounting (distinct from the Torches, which weren't physically fragmented and can bounce back faster). Not concerning at this stage; would only become a concern with tissue recession at attachment points, bleaching/paling, or a worsening (rather than gradual improving) trend day over day.

**SPS status (Sept 10):** Good polyp extension across the board — full recovery from the cutting/remounting stress, roughly a week after the event. Combined with the Torches' earlier full reopening (Sept 5), both coral types have now cleanly recovered despite the eventful chemistry rollercoaster (salinity dilution, Ca/Mg crash and correction) running in parallel. A strong positive outcome for the whole recovery process.

**Sept 13, 2026 — one Torch head observed closed**, noticed the day after the NaOH pest treatment (Majano/vermetid injection, 1.0 mL total). Head was not in the immediate vicinity of the treatment areas, and no SPS irritation was observed nearby, arguing somewhat against direct NaOH contact — but couldn't be fully ruled out at the time. Two possibilities considered: (1) minor NaOH exposure causing tissue stress, which would likely show paling/browning/slow recession and be slow to reopen, or (2) normal transient Torch behavior (disturbance, flow, prey response) unrelated to treatment, which would typically reopen within a day or so with no visible tissue change.

**Sept 15, 2026 — resolved:** the head is reopening, with no tissue damage noted. This fits the "normal/unrelated closure" explanation rather than NaOH exposure — consistent with the pattern flagged as the more likely and reassuring outcome. No further action needed; treated as a non-event.

**Sept 16, 2026 — Tank 150:** Hanna — PO4 0.14 mg/L (continued improvement, holding trend at 3 hrs/day GFO). NO3 6.7 mg/L (comfortably in the 4–15 target). Trident — Alk 7.64 → true ≈8.16 (back in the 7.8–8.5 target, confirms 100 ml/day working well). Ca 450 (Trident, unreliable — no Salifert today; consistent with continued decline from the Sept 11 stopping point of 475 via SPS consumption, pump still off). Mg 1402 (continued mild overshoot, consistent with recent range). **No changes needed** — all pumps holding at current rates (Alk 100 ml/day, Ca 0). All corals looking well.

**Sept 17, 2026 — Tank 150, Alk pattern inverted + Ca at floor:** Trident Alk — 12:38am 7.52 (true ≈8.04), 6:10am 7.58 (true ≈8.10), 12:19pm 7.28 (true ≈**7.80**, right at the floor). **Notable: Alk declined through the day rather than rising** — the opposite of this tank's established diurnal pattern (normally lowest pre-lights, peaking by evening via photosynthesis). Read as a real signal that 100 ml/day may no longer keep pace with consumption, plausibly because the now-fully-recovered SPS have resumed healthy, active growth (consuming more Alk than during the stressed/recovering period). Ca — 12:14am 443, 12:14pm 419 (Trident, at/just below the 420 floor — consistent with continued SPS consumption while the pump's been off since Sept 11). **Actions: Alk increased from 100 → 110 ml/day. Ca restarted from 0 → 40 ml/day** (modest increases, given this tank's sensitivity to overshooting in either direction). **Retest tomorrow to see how both respond.** Framed as a good sign in disguise — the corals' increased mineral demand reflects genuine post-event recovery, which was the whole goal.

**Sept 18, 2026 — Tank 150:** Trident (6pm) — Alk 6.98 → true ≈7.50 (would suggest below the 7.8 floor). Ca 434 (unreliable per established pattern). Mg 1406 → true ≈1423 (consistent with recent mild-overshoot range, no action needed). Salifert — Alk 8.0 (comfortably in range), Ca 450 (just above the 440 ceiling, not dramatically). **Notable Trident/Salifert Alk discrepancy (~0.5 dKH gap)** — larger than this tank's recent pattern of close agreement; **Salifert (8.0) trusted as the more plausible number** given it's consistent with the corrective pump increases over the past two days, today's Trident reading flagged as a possible outlier rather than a sign the offset has shifted again. Worth another close-timed comparison soon to confirm. **On Ca:** yesterday's floor-level 419 was Trident; today's 450 is Salifert — different methods, and this tank's Trident-Ca has a long history of unreliability, so this isn't read as a genuine one-day 31-point jump from the pump alone. **Actions: Alk increased from 110 → 120 ml/day (this AM). Ca increased from 40 → 50 ml/day (this AM).** Given Salifert already shows Alk in range and Ca only mildly over ceiling, **holding at these rates** rather than adjusting further based on today's mixed-method comparison — plan to get a clean Salifert-to-Salifert comparison tomorrow for a true trend read.

**Sept 16, 2026 — S2 600:** Ca 445 mg/L, down from 450 — declining slowly with Part 2 confirmed off since before the Sept 14 WC. Right direction, no action needed. Alk pump confirmed at 9 ml/day, Ca pump confirmed at 0.

**Sept 20, 2026 — Tank 150:** Salifert — Alk 8.5 (right at top of target, holding well at 120 ml/day). Ca 445 (essentially unchanged from Sept 18's 450 — 50 ml/day appears to have stabilized Ca rather than still climbing). **Two consecutive stable Salifert readings (Sept 18, Sept 20)** — good signal ahead of the Sept 22 ICP sample; one more check on Sept 21 would confirm the settling pattern fully.

**Sept 21, 2026 — Tank 150:** Salifert — Alk 8.3 (in range). Ca 440 (right at target ceiling — essentially ideal). Trident (noon) — Alk 7.44 → true ≈7.96 (reasonably close agreement with Salifert), Ca 451 (unreliable per established pattern), Mg 1400 (consistent with recent mild-overshoot range, no action). **Third consecutive stable Salifert reading for both Alk and Ca** (Sept 18/20/21: Alk 8.5/8.5/8.3, Ca 450/445/440) — a clean, gently-settling trend rather than the earlier volatility. Confirms the tank has genuinely stabilized at 120 ml/day Alk / 50 ml/day Ca. **ICP sampling prepped for tomorrow (Sept 22) AM** — conditions look good for a sample that reflects true steady-state chemistry. Daily RM dosing completed on both Tank 150 and S2 600 today.

**Tank 150, Ca offset data point:** Trident 510, Salifert 450 — **offset +60 mg/L**, near the upper bound of this tank's established +5 to +67 mg/L unreliable range for Trident Ca. Reinforces Salifert as the only trusted source for this parameter on this tank. **Trend check:** Salifert Ca 450 (Sept 18) → 445 (Sept 20) → 440 (Sept 21) → **450 (today)** — gentle oscillation right around the 440–450 ceiling, not a climbing trend. **Decision: hold Ca dosing at 50 ml/day** — no evidence it's pushing Ca higher, and no reason to cut further given the tank isn't running below target.

**Third travel pause: ~1 week starting tomorrow (Sept 23).** Daily RM trace element dosing completed today on both Tank 150 and S2 600 before departure — no RM dosing will occur for approximately one week. **Automated pumps (Alk/Ca on both tanks, Part 2 status on S2 600) continue running unattended, per established practice.**

**S2 600 correction schedule — interrupted after Day 1.** Only **Day 1 (Sept 22)** of the 3-day correction plan was completed: Boron (final), Magnesium (final), and the first day of Potassium, Barium, Fluoride, Molybdenum, Rubidium, Zinc, and Caesium (Caesium still deferred, not in stock regardless). **Still owed once dosing resumes (~Sept 29–30):**
- Potassium — 1 more day (was 2-day correction, only day 1 done)
- Barium — 2 more days (was 3-day correction)
- Fluoride — 2 more days (was 3-day correction)
- Molybdenum — 2 more days (was 3-day correction)
- Rubidium — 1 more day (was 2-day correction)
- Zinc — 1 more day (was 2-day correction)

**Plan: resume the correction schedule from where it left off immediately upon return**, rather than restarting from Day 1 — Boron and Magnesium are already complete and don't need repeating. This pushes the full correction completion date to roughly a week later than originally planned (~Sept 24 → ~Oct 1), but doesn't invalidate any of the doses already given.

**Sept 20, 2026 — Tank 150, diatom bloom noted:** Dusty brown algae growing on rocks over the past several days — confirmed as diatoms (no hair algae, no cyanobacteria present). Occurring ~17 days post-rockscape event, right at the tail end of the typical 1–3 week new-rock diatom bloom window. **RODI ruled out as a contributing factor** — TDS has read 0.00 consistently for over a year, cross-checked via the same-day ICP sample sent with S2 600. Low-confidence secondary possibility: trace silicates in the Fritz RPM salinity-correction concentrate used Sept 4–9, though unconfirmed. UV sterilizer present but only affects free-floating diatoms in the water column, not those already established on rock surfaces — expected to have limited effect on the existing bloom. **No cleanup crew addition recommended** — current grazers (2 tangs, white urchin, rabbitfish, 5 trochus added ~Sept 10) aren't well-suited to diatoms specifically, and diatoms are self-limiting as silica depletes. **Plan: let it run its course 1–2 more weeks**; if still building rather than fading by early October, revisit.

**Sept 20, 2026 — S2 600:** Salifert — Alk 8.6 (up slightly from 8.5 on Sept 14, essentially flat over 6 days at 9 ml/day — a much more stable pattern than the old 12 ml/day rate, which climbed 8.3→8.6→8.9 over a similar span). Ca 444 (flat vs. 445 on Sept 16, Part 2 still off). **No action needed on either** — both in a mild-but-stable equilibrium, just above ceiling. Holding current rates and deferring to the ICP results (~4 days out) for any further correction decisions.

**Sept 20, 2026 — Tank 50, PO4 improvement:** 0.46 mg/L, down from 0.63 on Sept 16 — the first real sign of a genuine trend from the GFO mesh bag (added Sept 12), 8 days in. **Contributing factor identified: the mesh bag was relocated to a higher-flow area** after the Sept 16 reading — better water contact with the media likely explains the improvement, beyond just elapsed time, since a passive mesh-bag setup depends heavily on placement/flow (unlike a fluidized reactor, which forces flow through the media regardless of tank position). **No action needed** — continue monitoring to confirm the trend holds at the new placement.

**Sept 16, 2026 — Tank 50:** PO4 0.63 mg/L, roughly flat vs. Sept 13's 0.62 — the new GFO mesh bag isn't showing a strong independent effect yet, or the earlier improvement was mostly WC dilution wearing off. Worth watching over more cycles before judging the mesh bag's real contribution. Alk pump confirmed at 3 ml/day, Ca pump confirmed off. All corals looking well.

**Sept 11, 2026 — Tank 150:** Trident — Alk 7.84 (true ≈8.36, back comfortably in the 7.8–8.5 range — 100 ml/day working well, hold as-is). Ca 459 (Trident, unreliable), Mg 1405 (true ≈1422). **Action: Ca dosing stopped entirely** — reasonable next step in the escalating pattern (95→80→50→0 ml/day) given Ca's sustained rise through each prior cut.

**Salifert confirmation, same day:** Ca 475 mg/L — **flat vs. Sept 10's corrected 475**, no further increase. Good sign the pump-off decision is already working; actively-growing SPS should start pulling this down toward target over the next several days. Mg 1425 mg/L — matches Trident's true value almost exactly, confirming this isn't a testing artifact. **Mg has risen essentially every day since Sept 7** (1335→1389→1414→1422→1425) with zero active dosing, and the "residual salinity exchange" explanation no longer held since that correction closed out Sept 9.

**Mg mystery resolved:** identified likely root cause as **Mg content of the over-concentrated Fritz RPM salinity-correction water.** Fritz RPM's stated Mg spec at normal 35 ppt is 1300–1400 ppm — but the salinity corrections were drawn from a **58–60 ppt concentrate (~1.71× normal strength)**, which would proportionally carry roughly **2,223–2,394 ppm Mg** if Mg scales with the mix ratio (a reasonable assumption, since it comes from the same powder). Every salinity-correction exchange between Sept 4–9 would have injected disproportionately high Mg into the tank alongside the salinity fix itself — a much more complete explanation than unexplained rock leaching, and it fits the timeline (steady daily rise spanning almost exactly the correction period) well. **Implication going forward:** since no more concentrate-based correction water is going into Tank 150, Mg should now level off and decline naturally as SPS consumption continues, with no artificial ongoing contribution. **Not treated as urgent** — current overshoot (1425 vs. 1350 ceiling) is mild, and elevated Mg is separately noted to have a mild hair-algae-suppressing effect (not relevant here since Tank 150 has no hair algae currently, but reassuring that this isn't an active-harm situation while it settles). **No Mg intervention planned** — expect natural decline over the coming days; water change would be the fallback lever if it's still rising rather than plateauing at the next check.

**Note for Tank 50 / any other future use of this batch:** the current mixing-tank batch (topped up with a partial Fritz RPM bag, landing at 40 ppt before final dilution) could carry similarly elevated Mg if the RPM-to-water ratio was also disproportionate — worth keeping in mind for any tank this water is used on, not just Tank 150.

**Sept 12, 2026 — Tank 150, diurnal Alk check:** Trident 6am 7.55 → true ≈8.07; noon 7.73 → true ≈8.25. Both comfortably within the 7.8–8.5 target, and the 0.18 dKH morning-to-noon rise matches this tank's established diurnal pattern (lowest pre-lights, climbing through the day). Offset formula behaving normally. **No action needed** — 100 ml/day continues to look correct.

**Sept 13, 2026 — Tank 150, pest treatment (NaOH injection):** Treated the remaining Majano anemones and several larger vermetid snails that were irritating one SPS coral, using direct sodium hydroxide injection via fine-tipped syringe (established technique, previously used successfully in this tank). **Total volume injected: 1.0 mL** — comfortably within the established safety cap (1.5–2 mL per 100 gal cited by experienced users; well under that threshold for this ~150 gal tank). **Note:** vermetid snail treatment via NaOH injection is a change from the original plan (bumblebee snails + manual super glue) — reasonable pivot for precision-targeting the specific snails bothering the SPS. Kalk paste ordered separately as a gentler option for future use, not yet on hand — this round used NaOH only, consistent with established practice for this tank.

**Sept 13, 2026 — Tank 150, PO4 progress:** 0.15 mg/L, down from 0.19 at 3 hrs/day GFO (increased from 2 hrs on Sept 10). Real, genuine progress this time rather than another plateau — trending toward the 0.09 target. **No changes needed** — hold at 3 hrs/day. **Retest in a few days to confirm the trend continues.**

**Sept 14, 2026 — Tank 150, PO4:** 0.16 mg/L — measured shortly after pellet feeding, so treated as a timing artifact rather than a reversal of the downward trend (feeding introduces a transient PO4 bump before GFO has time to work on it). The Sept 13 reading (0.15, presumably neutral timing) remains the more representative data point. **No action needed** — continue at 3 hrs/day. **Note for future testing: test PO4 pre-feeding or several hours post-feeding** to keep readings comparable across checks.

**Dosing status:** **Both ESV Alk and Ca pumps turned off**, holding until baseline testing tomorrow (Sept 4) establishes where the tank actually landed post-event. **GFO also turned off** — significant amount of detritus found under the old rock during removal, likely a contributing (possibly primary) source of the persistently elevated/stalled PO4 seen in recent weeks. With that source now removed and the tank already absorbing multiple simultaneous chemistry changes, pausing GFO avoids stacking a third active intervention on top of an already-stressed system. All three (Alk, Ca, GFO) will be reassessed together once tomorrow's baseline testing shows where things actually stand.

**Things to watch over the next 24–48 hours:**
- Torches reopening (expected first sign of stabilization; concerning if still fully closed after 24–48 hrs)
- Mucus production tapering off, not increasing
- Filter floss loading up — change out once saturated rather than leaving it to potentially release trapped debris back into the water

**Testing plan:** Held off on same-day testing since the tank is still actively settling (new rock leaching, cut coral tissue responding, water still cloudy) — numbers today would be a messy, non-actionable snapshot. **First real baseline test planned for tomorrow, Sept 4.** This kicks off the closer 2–4 day testing cadence recommended for the first 1–2 weeks post-event.

**Finalized post-event testing and ICP plan (decided Sept 3):**

*Home testing (Alk, Ca, Mg, PO4, NO3):*
- **Sept 4:** First baseline test — establishes where the tank actually landed post-event.
- **Sept 4–10 (days 1–7): daily or every-other-day testing.** More simultaneous unknowns than any single event so far this project — no active Alk/Ca dosing, GFO off, a major detritus source just removed, new rock potentially still leaching/curing, freshly stressed corals. Frequent testing is the only way to catch a real trend early.
- **Sept 11–17 (days 8–14): stretch to every 2–3 days** once the first week shows a recognizable settling pattern. This is also the likely window to restart Alk/Ca dosing at recalibrated rates based on real post-event consumption, rather than assuming the old 160 ml/day (Alk) / 95 ml/day (Ca) rates still apply.

*ICP timing — Tank 150 delayed from Sept 15:*
- Sept 15 would be only 12 days post-event — too early to reflect a settled tank; would capture mid-transition chemistry rather than actual ongoing steady-state, undermining the value of the correction-dosing plan it would generate.
- **New target: ~Sept 24 – Oct 1** (3–4 weeks post-event), once daily/every-other-day testing shows Alk/Ca/Mg holding steady at a consistent dosing rate for several consecutive checks — that consistency is the real signal the tank has settled enough for a meaningful ICP.

*S2 600 and Tank 50 — unaffected, no change:*
- Neither tank was involved in this event. **S2 600 stays on the original Sept 15 ICP plan.** Both tanks continue their existing home-testing cadences as already established.

**Still-open considerations from the original plan:**
- **Lighting:** consider temporarily dimming intensity for a week or two given the cutting/remounting stress on the SPS, similar to the S2 600 Acclimation approach.
- **Chemistry reset:** pre-event dosing rates (Alk 160 ml/day, Ca 95 ml/day) should not be assumed valid — expect a real recalibration process over the coming days based on where baseline testing lands tomorrow.

**Sept 7, 2026 — Root cause of the Ca/Mg crash identified: salinity dilution from an improperly mixed water change batch.** Tank 150 salinity tested at **30 ppt** (vs. the 34–35 target) — the crew doing the rockscape cleanup evidently under-mixed the new saltwater batch used for the Sept 3 ~50% WC. **This retires the earlier "new rock adsorbing dissolved minerals" hypothesis** — the math fits dilution far better: pre-event Ca (~460) × 0.857 (30/35) ≈ 394, close to the actual crash reading (360–390); pre-event Mg (~1320) × 0.857 ≈ 1131, very close to the actual crash reading (1125–1143). Alk didn't show the same dilution pattern because it was being actively, continuously dosed at 160 ml/day throughout, likely masking the effect. **Implication:** trace elements were very likely diluted by a similar ~14% — another reason the delayed ICP (~Sept 24–Oct 1) is the right call, since it'll capture the tank's true state after both the rockscape event and this salinity correction are fully resolved.

**Correction resource found:** the crew left behind **38 gallons of 58 ppt concentrated saltwater** — an apparent attempt to correct the dilution that was never completed. Being used deliberately now via gradual water exchanges (removing tank water, replacing with concentrate) rather than a single large correction, to avoid osmotic shock — target pace ~1.5 ppt/day.

**Progress:**
| Date | Exchange volume | Resulting salinity |
|---|---|---|
| (first exchange, date not specified) | ~8.0 gal | 31.5 ppt |
| Sept 7, 2026 | ~8.5 gal | **33.0 ppt** (on schedule, matches projection closely — validates the 150-gal volume assumption) |

**Remaining:** ~2 more exchanges (~9 gal, then ~3.2 gal) to reach 35 ppt. ~16.5 gal of concentrate used so far, ~21.5 gal remaining — comfortable buffer. **Retest before each subsequent exchange** rather than following projections blindly.

**Sept 7, 2026 — Flagged for the delayed ICP (~Sept 24–Oct 1): daily trace element demand may have decreased post-event.** All Ricordea (a substantial photosynthetic/zooxanthellate biomass that was consuming trace elements) have been removed during the rockscape event, and the tank currently has minimal to no macroalgae. Per the Reef Moonshiner method's own logic — daily dose rates should scale with photosynthetic/coral biomass, increasing for heavier bioload — the inverse likely applies here: **total tank demand for daily-dosed elements (Iron, Manganese, Cobalt, Chromium, Selenium, etc.) may now be lower than what current rates were calibrated for.** Not an acute safety concern (daily doses are small by design, unlikely to accumulate dangerously even if slightly excessive), but worth specifically checking on the next ICP — if daily-dosed elements come back elevated relative to target, that would confirm reduced demand and give real data to dial back the daily rates by, rather than guessing now. Current rates being left unchanged in the meantime, given enough other variables (salinity, Ca, Mg, Alk) are already being actively recalibrated.

**Sept 7, 2026 (later same day) — Ca/Mg crash resolved.** Trident: Alk 8.57, Ca 459, Mg 1318. Salifert: Ca 445, Mg 1350.
- **Mg: correction complete.** True Mg (Trident+17) ≈1335 — right in the middle of the 1300–1350 target. Manual dosing stopped.
- **Ca: effectively resolved.** Salifert 445, just above the 440 ceiling but close enough not to warrant further correction. Manual dosing stopped to avoid overshooting now that the 95 ml/day automated pump alone is sufficient going forward.
- **Alk:** Trident 8.57 → true ≈9.09, above the 8.5 ceiling. Not treated as urgent — reflects the tank still settling from the Sept 6 pump reduction (160→130 ml/day) combined with the ongoing salinity exchanges; too many simultaneous variables to isolate a clean cause right now. Rate left unchanged for now.
- **Plan:** salinity exchanges continue on their own separate track (~9 gal step planned this session, targeting ~34.5 ppt). **Retest Ca/Mg again in 2–3 days** to confirm both hold steady now that only the automated pumps (Alk 130 ml/day, Ca 95 ml/day) are active, with manual corrective dosing fully stopped.

**Overall assessment:** the acute Ca/Mg crash phase of this event (traced to the diluted water-change salinity) is resolved as of today, roughly 4 days after discovery. Remaining open threads: salinity correction (2 exchanges left), Alk settling to a stable rate, and the delayed ICP (~Sept 24–Oct 1) to confirm trace elements and close out the full recovery picture.

**Sept 8, 2026 — Tank 150:** Trident (AM) — Alk 8.66 → true ≈9.18 (third consecutive check showing Alk running above ceiling even after the Sept 6 cut to 130 ml/day). Ca 450 mg/L (just above the 440 ceiling). **Actions taken:** Alk reduced from 130 → **100 ml/day**. Ca reduced from 95 → **80 ml/day**. **Salinity exchange #3 completed** (from 33 ppt, targeting ~34.5) — holding until tomorrow to retest rather than checking same-day, consistent with the established pattern. **Note:** today's readings were likely pushed up by two compounding factors — continued full-strength pump dosing *and* the salinity exchange itself, since the 58 ppt concentrate carries proportionally more Ca/Alk/Mg along with the extra salinity. Worth keeping in mind when interpreting tomorrow's results — some of the expected settling will reflect both the pump cuts and the exchanges finishing up together. Daily Reef Moonshiner trace elements dosed on both Tank 150 and S2 600.

**Sept 9, 2026 — Tank 150, salinity correction complete:** Salinity tested at **34 ppt** (up from 33, close to the ~34.5 projection). Trident — Alk 8.33 (true ≈8.85, improved from 9.18 — responding well to the 100 ml/day cut), Ca 463 (unusable per this tank's established unreliable-Trident-Ca pattern), Mg 1372 (true ≈1389 — **above the 1350 ceiling**, despite zero active Mg dosing since Sept 7). Salifert Ca: **460 mg/L — up from 450 despite the pump cut to 80 ml/day**, the opposite of the expected direction. **Interpretation: the salinity exchange concentrate (58 ppt) is adding Ca and Mg proportionally along with the extra salinity, and this effect currently appears to outweigh the reduced pump rates for both parameters** — consistent with Alk (which isn't affected the same way and is responding normally to its pump cut) behaving differently from Ca/Mg. **Decision: hold Alk and Ca pumps steady (100 ml/day, 80 ml/day) rather than cutting further**, to avoid overcorrecting once the salinity-exchange contribution stops. **Final salinity exchange (~3.2 gal) completed tonight, targeting 35 ppt** — this closes out the salinity correction entirely. **Plan: retest Alk, Ca, and Mg together in 1–2 days**, once salinity itself is fully done moving, to get a clean read with only pump dosing as the active variable.

**Sept 10, 2026 — Tank 150, salinity correction fully resolved; Ca trend requires action:** **Salinity confirmed at 35 ppt** — target reached, correction complete. Trident (noon) — Alk 8.39 (true ≈8.91, essentially flat vs. yesterday, stable at 100 ml/day). Mg 1397 (true ≈1414, **still climbing despite salinity exchanges now being fully done** — the "salinity exchange driving Mg up" theory doesn't fully explain this anymore; possible ongoing rock leaching or another source, not yet understood. Not treated as urgent — 1414 is an overshoot, not a danger level — but flagged for a dedicated retest in 1–2 days to see if it's still rising, flat, or reversing now that salinity itself is no longer moving). 

**Ca — initial "over 500" reading traced to human testing error** (2.5 mL sample used instead of the correct 2.0 mL, inflating the apparent result) — **corrected retest with the same new kit: 475 mg/L.** This resolves into a clean, real trend rather than an alarming spike: 445 (Sept 8) → 450 → 460 (Sept 9) → **475 (Sept 10, corrected)** — a steady rise of ~10–15 mg/L/day, sustained across multiple days and independent of the now-resolved salinity variable. **Action: Ca pump reduced from 80 → 50 ml/day.** Alk left unchanged at 100 ml/day, since it's been comparatively stable rather than trending upward the way Ca has. **Retest Ca again in 2 days** to see if the reduced rate actually flattens the trend rather than just slowing it.

**Sept 10, 2026 — Tank 150, PO4/GFO:** PO4 flat at 0.19 mg/L (unchanged from prior check) despite the fresh GFO media installed Sept 6 (4 days old — too soon for saturation to explain the plateau). Read as 2 hrs/day roughly matching ongoing PO4 input rather than making further progress toward the 0.09 target. **Action: GFO increased from 2 to 3 hours/day** — a modest step up, consistent with the conservative-then-escalate approach used throughout this recovery, and reasonable now that Ca/Mg/salinity are all resolved. **Retest PO4 in 2–3 days.**

**Sept 10, 2026 — S2 600, PO4/GFO:** PO4 flat at 0.6 mg/L (vs. 0.59 on Sept 2). **Ruled out: reactor flow and timer** — both physically confirmed working. **Ruled out: media saturation** — media inspected, looks good; also the GFO had not actually been running consistently until recently (the Sept 6 timer fix), so ~19 days of nominal runtime doesn't reflect real accumulated exposure. **Conclusion: the reactor simply hasn't had enough genuine runtime yet to show an effect** — this is a timeline issue, not a media or mechanical one. **Decision: hold at 1 hour/day rather than increasing** — this is the exact rate that caused a fast, ~4× over-cap crash in late August when it ran continuously; better to let this rate prove itself over a real uninterrupted stretch before considering any increase, given the tank's history of jumping to a stronger intervention before confirming the current one needs it. **Retest PO4 in 3–4 days** now that consistent runtime is confirmed.

**Sept 13, 2026 — S2 600, pre-ICP readings:** Salifert — Alk 8.9 dKH (above 8.5 ceiling, creeping up from 8.3 on Sept 6). Ca 450 mg/L (above 440 ceiling — full swing from Sept 6's below-floor 410, mirroring the same overcorrection pattern seen on Tank 150's Part 2 pump). Mg 1335 mg/L (nicely settled in the 1300–1350 target — real progress from Sept 6's 1230). Hanna — PO4 0.56 mg/L (down slightly from 0.6, modest genuine improvement with the GFO timer issue resolved and real accumulated runtime). NO3 21.2 mg/L (continuing to climb, further above the 15 ceiling). **Deliberately no pump/rate changes made today** — holding everything exactly as-is (Part 1, Part 2, GFO, daily trace elements) to preserve steady-state conditions ahead of **tomorrow's (Sept 14) ICP sample**, taken per standard protocol (before dosing, before lights, mid-water column). Water change also held until after sampling. **Plan: address the Alk/Ca overshoot and NO3 with real corrections once the ICP results are in hand**, informed by both these home readings and the lab data.

**Sept 14, 2026 — S2 600 ICP sent this morning.** Expected turnaround ~10 days, results anticipated **~Sept 24** — conveniently aligning with the start of Tank 150's own delayed ICP window (~Sept 24–Oct 1). Both tanks' correction-dosing plans should end up being computed around the same time.

**Sept 21, 2026 — S2 600 ICP update: lab processing in progress, results expected tomorrow (Sept 22)** — a day or two earlier than the original ~Sept 24 estimate. This lands the same day as Tank 150's ICP sample is being taken, right before the Sept 23 travel departure.

**Sept 14, 2026 — S2 600, post-ICP water change:** **~12 gallons (~18% of the ~65 gal current volume)** — resuming the WC that was deliberately held until after this morning's ICP sample. Addresses the Alk (8.9) and Ca (450) overshoot flagged yesterday, both above ceiling. **ESV Part 1 (Alk) confirmed paused just prior to the water change**, per standard practice. **Post-WC Salifert Alk: 8.5** — right at the top edge of target, good outcome from the WC. **Action: Part 1 restarted at 9 ml/day** (down from 12) — given the pattern of this pump consistently running strong at 12 ml/day (8.3→8.6→8.9 over the past week), a lower restart rate should hold Alk steady in range rather than repeating the overshoot.

**Sept 14, 2026 — Tank 150 ICP date confirmed: will be sent Sept 24, 2026** (within the previously agreed ~Sept 24–Oct 1 window). Expected results ~10 days after sending, so **~Oct 4**. This lands after S2 600's results (~Sept 24), meaning the two tanks' correction-dosing work will be spread out sequentially rather than hitting at the same time.

**Sept 18, 2026 — Tank 150 ICP date revised: now Sept 22, 2026** (moved up 2 days from Sept 24), due to travel starting the morning of Sept 23. Standard protocol still applies (before dosing, before lights, mid-water column). Expected results now ~Oct 2. Plan: confirm Alk/Ca have settled to a stable, consistent reading on Sept 21 (the day before sampling) to verify steady-state conditions before locking in the sample, given how much active recalibration this tank has undergone over the past two weeks (Sept 17–18 pump increases).

---

## Planned Event — Micromussa Relocation from Tank 50 to S2 600

**Status: planned, target window mid-to-late October 2026.** (Discussed Sept 17, 2026.)

**Coral:** the Micromussa lordhowensis ("Acan Lord") introduced to Tank 50 on Aug 29, 2026.

**Rationale for timing:** avoid stacking a second relocation stress on top of the recent introduction — general guidance is 4–6 weeks minimum acclimation before another move, and the coral will only be ~7–8 weeks settled by mid-October.

**Two gating conditions before actually moving it (not just a calendar date):**
1. **Micromussa itself shows clear full acclimation** — good, consistent polyp extension, healthy coloration, no lingering stress response.
2. **S2 600 holding steady post-ICP correction** — ideally 1–2 weeks of stable Alk/Ca/Mg/PO4/NO3 after the Sept 24 ICP results are incorporated into that tank's correction plan, so the coral lands in a genuinely stable environment rather than one still being actively corrected.

**Sequencing:** continue observing the Micromussa in Tank 50 through early October → incorporate S2 600's Sept 24 ICP results and let that tank prove stability for 1–2 weeks → if both conditions are met by mid-October, proceed with the move; if either isn't ready, push the date rather than forcing it.

---

## ICP Results Received — S2 600, September 2026 (MSR246870)

**Sample date: Sept 14, 2026 (21:14 per lab timestamp — sent same morning per prior log; discrepancy noted but not material). Analysis date: Sept 22, 2026. Tank size on report: 266 L (~70.3 gal) — dosing calculations below use the established 65 gal current-water-volume convention for consistency with all prior S2 600 corrections.**

**Salifert offsets (using Sept 13's held-steady-state readings vs. this ICP, since no dosing changes occurred between the two):**
- Alk: Salifert +0.37 dKH high
- Ca: Salifert +9 mg/L high
- Mg: Salifert +1 mg/L — essentially exact agreement

All three are tight, small offsets — confirms Salifert has become reliable on this tank recently.

**Nutrients — the headline finding:**
| Parameter | ICP value | Target | Status |
|---|---|---|---|
| Phosphate | 0.46 mg/L | 0.03–0.1 | 🔴 Urgent — confirms ongoing Hanna tracking (0.44–0.6 range) |
| Nitrate | 29.01 mg/L | 2–15 | 🔶 Needs action — notably higher than recent Hanna readings (17–21); trust the lab number as more precise |
| Nitrite | 0.11 mg/L | <0.3 | ✅ Fine |
| Silicon | 102 µg/L | 50–250 | ✅ Fine — good cross-check, no external silica contamination, consistent with the Tank 150 diatom-bloom-is-self-resolving conclusion |

**Major elements:** Calcium 441 (target ~441, fine), Magnesium 1334 (fine), Potassium 389 (slightly low, correction below), Strontium 11.5 (elevated but rated fine by lab's broader range), Boron 5.9 (slightly low, minor correction below), Bromide 93 (high but rated fine), Sulfate 2945 (fine), Sodium/Chloride both fine.

**Correction doses needed (from the actual RM ICP-MS Assessment tool, 65-gal basis):**
| Element | Target | Dose | Duration |
|---|---|---|---|
| Boron | 6 mg/L | 6.15 ml/day | 1 day |
| Potassium | 410 mg/L | 52.73 ml/day | 2 days |
| Magnesium | (tool-calculated) | 94.59 ml/day | 1 day |
| Barium | **30 µg/L** (elevated first-correction target — current 7.52 falls in the tool's "severely depleted" band, not the standard 15 µg/L maintenance target) | 18.44 ml/day | 3 days |
| Fluoride | 1.5 mg/L | 18.86 ml/day | 3 days |
| Molybdenum | 15 µg/L | 5.50 ml/day | 3 days |
| Rubidium | 300 µg/L | 18.11 ml/day | 2 days |
| Zinc | 5 µg/L | 0.31 ml/day | 2 days |
| Caesium | 5 µg/L | 0.46 ml/day | 2 days |
| Calcium, Bromide, Strontium, Nickel | — | **No correction needed** | — |

**Daily elements — one stop, rest continue:**
- **Cobalt: STOP dosing.** ICP 0.72 µg/L, above the 0.05–0.2 target — tool confirms 0 ml/day. This flips from the July pattern (was low, prompting a resume) — now overshot the other direction.
- **Chromium, Iron, Manganese, Selenium, Copper** — all within target ranges; continue small daily maintenance doses (tool output: sub-1 ml/day each, similar to current practice).
- **Iodine (34.2 µg/L, target 75–95):** dosed daily *until* target reached (Handbook special-case protocol) — continue/consider increasing given the gap.
- **Vanadium (1.56 µg/L, target ~1–2):** dosed daily until target — close to target already, minimal adjustment needed.

**Lithium — reassuring context:** 536 µg/L, rated urgent by the report (vs. 150 ceiling), but continues the expected decline from the confirmed-benign ESV B-Ionic source: 807 (Jun 12) → 677 (Jul 16) → **536 (Sept 14)**. Same known, already-improving issue, not a new concern.

**Pollutants:** all clean — Aluminium, Lead, Cadmium, Arsenic, Uranium all well within limits, nothing flagged.

**Discrepancy noted:** the report's own "ideal" Alkalinity is listed as 7.5 dKH, differing from this tank's established 7.8–8.5 target range used throughout this project. Today's 8.53 is at/near the top of *this tank's* established range, not concerning by the standard actually used for dosing decisions here.

---

## ICP Results Received — Tank 150, September 2026 (MSR236100)

**Sample date: Sept 22, 2026, 06:00 (before lights, standard protocol). Analysis date: Sept 30, 2026. Tank size on report: 568 L (~150 gal) — matches established convention for this tank.**

**Same-day Trident readings:** Salinity 40.4, Alk 7.2, Ca 395, Mg 1424.

**🚩 Salinity discrepancy flagged, unresolved:** Trident showed 40.4 vs. the ICP's measured 36.0 — a 4.4 ppt gap, far too large to be a normal offset. Not used in any calculation below; the ICP's 36.0 was used instead. Needs verification (possible typo, different instrument, or reading-condition mismatch) — follow up when possible.

**Offsets (using ICP true values as the anchor — more authoritative than home-test cross-comparisons):**
- **Alk:** Trident 7.2 → true 7.53 → **offset +0.33** (true = Trident + 0.33). Differs from the long-standing +0.52 — treated as the new best estimate given it's anchored to an actual lab value.
- **Mg:** Trident 1424 → true 1405 → **offset −19** (Trident now reads *higher* than true — reverses the established "+17" formula). Notable shift, flagged rather than papered over.
- **Ca:** Trident 395 → true 431 → **offset +36**, consistent with this tank's established +5 to +67 unreliable range — confirms the known pattern with a trustworthy anchor.

**Nutrients — good news:** Phosphate 0.055 mg/L (target 0.03–0.1, ✅ in range — the GFO work paid off). Nitrate 4.65 mg/L (target 2–15, ✅ fine). Nitrite n.n. Silicon 82 µg/L (fine).

**Major elements:** Calcium 431 (fine), Magnesium 1405 (fine — no correction needed per tool), Potassium 396 (correction below), Strontium 6.9 (low, correction below), Boron 5.5 (low, correction below), Bromide 59 (low per RM tool's internal target of 85, correction below despite report showing this as "fine" against its own generic ideal).

**Correction doses needed (real RM tool output, 150-gal basis):**
| Element | Target | Dose | Duration |
|---|---|---|---|
| Boron | 6 mg/L | 70.98 ml/day | 1 day |
| Bromide | 85 mg/L | 91.13 ml/day | 3 days |
| Potassium | 410 mg/L | 162.23 ml/day | 1 day |
| Strontium | 10 mg/L | 8.15 ml/day | 4 days |
| Barium | 15 µg/L | 24.53 ml/day | 1 day |
| **Fluoride** | 1.5 mg/L | 54.42 ml/day | **12 days** — long correction given severe depletion (0.35, rated urgent by lab) |
| Rubidium | 300 µg/L | 49.83 ml/day | 2 days |
| Zinc | 5 µg/L | 0.77 ml/day | 3 days |
| Caesium | 5 µg/L | 1.09 ml/day | 2 days (still deferred — not in stock) |
| Calcium, Magnesium, Molybdenum, Nickel | — | **No correction needed** | — |

**Daily elements:**
- **Chromium: STOP** — 1.58 µg/L, elevated (target 0.2–0.5), tool confirms 0 ml/day.
- **Iron: below detection (n.n.)** — treated as a normal small daily top-up (0.05 ml/day), not an emergency correction, per the Handbook's daily-element philosophy (continuous small doses, never a one-time crisis correction).
- **Cobalt, Manganese, Selenium, Copper** — continue small daily maintenance doses, similar scale to current practice.
- **Iodine (95.5, target 75–95):** right at the top of target — hold at maintenance, don't push higher.
- **Vanadium (1.59, target 1–2):** in range, continue current maintenance rate.

**Pollutants:** all clean, nothing flagged.

---

## Sept 30, 2026 — Dosing Plan Given Travel Constraint

**Available dosing window: today (Sept 30) and tomorrow AM (Oct 1) only — traveling again until Oct 6.** Both tanks' correction schedules built around this reality, with residual items clearly flagged for resumption after return.

**S2 600 — assumed Sept 29 residual corrections completed as planned; today is the final correction day:**
- Barium (final day): 18.44 ml
- Fluoride (final day): 18.86 ml
- Molybdenum (final day): 5.50 ml
- **If Sept 29 wasn't actually dosed, flag this for correction** — plan assumes it was.
- After today, S2 600's correction plan from the Sept ICP is fully complete. Tomorrow (Oct 1) reverts to pure daily-element maintenance.

**Tank 150 — only 2 of the needed correction days fit before the gap:**

*Today (Sept 30) — Day 1 of each correction:*
- Boron (final, 1-day): 70.98 ml
- Potassium (final, 1-day): 162.23 ml
- Barium (final, 1-day): 24.53 ml
- Strontium (day 1 of 4): 8.15 ml
- Bromide (day 1 of 3): 91.13 ml
- Fluoride (day 1 of 12): 54.42 ml
- Rubidium (day 1 of 2): 49.83 ml
- Zinc (day 1 of 3): 0.77 ml

*Tomorrow (Oct 1) — Day 2:*
- Strontium (day 2 of 4): 8.15 ml
- Bromide (day 2 of 3): 91.13 ml
- Fluoride (day 2 of 12): 54.42 ml
- Rubidium (final day): 49.83 ml
- Zinc (day 2 of 3): 0.77 ml

**Residual, owed after return (~Oct 6):**
- Strontium — 2 more days
- Bromide — 1 more day
- **Fluoride — 10 more days** (the long one — this correction won't be complete until well after the Oct 6 return)
- Zinc — 1 more day

**Daily trace element dosing continues as normal on both tanks today and tomorrow**, with Tank 150's Chromium now stopped (per the ICP) and S2 600's Cobalt still stopped (per its own ICP).
