# Brick-Builder Activity Table: Reference

Engineering notes behind `legotable-plans.pdf`. You do not need this to build the table.

Revision: 8 dividers (corner dividers removed), two 1/4-20 bolts per leg, local Home Depot stock check of Dec 6 2026.

## Part 1. Changes and corrections in this revision

- **Dividers.** The four corner dividers are gone from the model. Eight remain: three per long side on the plate seams (10-1/16" apart), one in the middle of each short side. That gives 4 straight bins (9-3/8" x 5-1/4") and 4 L-shaped corner bins (legs about 14-7/8", 5-1/4" wide). The earlier claim of "16 bays" was wrong: the original had 12 bins; this version has 8. Twelve even bins would need all 12 dividers.
- **Hardware.** Each leg now takes two 1/4-20 x 2-1/2" zinc hex bolts (HD 800626, 8 of them) driven with a 7/16" socket, and two 1/4-20 x 20 mm Type E inserts (two 4-packs of 817798). The holes in the block are 5/16" clearance, 5/8" and 1-5/8" up from the bottom, 1" apart. The insert hole is 1-1/4" deep, at the drill size printed on the package. This replaced the single-bolt joint, whose racking safety factor to crushing was only 2.4.
- **Buy list.** Lean total is **$136.22** before tax (see the plan for the priced list).
- **Store.** Everything is priced from a local Home Depot. No 5/16-18 screw-in wood inserts are stocked there. The 25-pack and 12-pack of the zinc 1/4" washers sold earlier are out; the Everbilt 1/4" zinc flat washer 12-pack (825131, $1.57) is used instead.

## Part 2. Hardware verification

| Item | HD # | Price | Stock at local Home Depot, Dec 6 2026 | Verified by |
|---|---|---|---|---|
| 1x6x8 whitewood | 100028725 | $14.32 | 303 | store stock lookup |
| 2x4x96 stud | 312528776 | $3.98 | 3,278 | store stock lookup |
| 23/32 cabinet-grade plywood 4x8 | 302610611 | $49.77 | 16 | store stock lookup |
| Everbilt 1/4-20 x 20 mm Type E insert nut, 4-pk ×2 | 817798 | $4.75 each ($9.50) | 6 packs (need 2); Aisle 24, Bay 016 | store stock lookup |
| Everbilt 1/4-20 x 2-1/2" zinc hex bolt ×8 | 800626 (/p/204633263) | $0.39 each ($3.12) | 52 (need 8) | store stock lookup |
| Everbilt 1/4" zinc flat washer, 12-pk | 825131 | $1.57 | 20 | store stock lookup |
| Oak round dowel 3/8 x 36" | 6506U | $2.04 | 71 | store stock lookup |
| #8 x 2" flat-head wood screws, 50-pk | 204275485 | $10.32 | 9 | store stock lookup |
| #8 x 1-1/4" flat-head wood screws, 100-pk | 204275496 | $8.98 | 7 | store stock lookup |

Stock numbers were checked at a local Home Depot on Dec 6 2026. The insert size, the bolt size and the insert drill size ("per package") were not independently checked against the package; confirm the drill bit size printed on the insert pack before drilling.

Lumber subtotal $100.69. Hardware and fasteners $35.53. **Total $136.22.**

## Part 2. Audit tables

Checked against the SolidCraft model (`legotable.sc`) and against the parts that mate to each other. Board math uses a **1/8" saw kerf** and **about 1" of end trim** on each end of an 8-foot board. Fastener math uses a **±1/16" miss** on thickness. Shop work is to the nearest 1/16"; do not chase 32nds.

### 1. Measurements and fit

| Item | Result | Notes |
|---|---|---|
| Overall L = IL + 2 tw + 2 t | **PASS** | 51-7/8" = 40" + 2×5-1/4" + 2×11/16" |
| Overall W = IW + 2 tw + 2 t | **PASS** | 31-13/16" = 19-15/16" + 2×5-1/4" + 2×11/16" |
| A length equals overall L | **PASS** | A = 51-7/8" |
| B length equals inside width (W − 2t) | **PASS** | B = 30-7/16" |
| Floor is 1/16" under groove-to-groove both ways | **PASS** | groove-to-groove 51-1/4" × 31-3/16"; C 31-1/8" × 51-3/16" |
| Floor sits in the 3/8" groove (not bottomed hard) | **PASS** | about 5/16" in the groove each end, 1/16" shy of the 3/8" depth |
| Island band outside is IL × IW | **PASS** | F 40", G 19-15/16" |
| H is 1/16" under the rabbet both ways | **PASS** | rabbet 19-5/16" × 39-3/8"; H 19-1/4" × 39-5/16" |
| J fits between the G bands (IL − 2t) | **PASS** | J = 38-5/8" |
| K fits between J and F, ((IW − 2t − rsw)/2) | **PASS** | K = 8-15/16" |
| Dividers span the trough (length = tw) | **PASS** | L = 5-1/4" |
| Plate field covers the island with a small overhang both ways | **PASS** | field 40.157" × 20.079"; overhang about 1/16" each side (a hair over) |
| Plates still cover if the island is 1/16" large | **PASS** | about 3/64" overhang remains; the plates still cover |
| Plate top at 19", rim at 19-1/2" | **PASS** | H=19", rim=19-1/2" |
| Legs equal floor underside (16-3/8") | **PASS** | D = 16-3/8" |
| Divider tops sit about 3/8" below the plate surface | **PASS** | 3/8" below plates, 7/8" below the rim |
| Trough depth below plates is about 1-7/8" | **PASS** | 1-7/8" |
| 8 dividers: 3 per long side + 1 at each short-side center | **PASS** | 8 dividers (6 long-side, 2 short-side) |
| Long-side dividers sit on the plate seams (10-1/16" apart) | **PASS** | x = -10-1/16", 0", 10-1/16" |
| Bins: 4 straight (9-3/8" x 5-1/4") + 4 L-shaped corner bins; none narrower than 5" | **PASS** | straight bin clear length 9-3/8"; each L bin has legs of about 14-7/8" and 14-7/8", 5-1/4" wide. 12 even bins would need all 12 dividers (the corner dividers removed in this version) |
| At 3/4", A = 50-1/2" + 2×3/4" = 52" | **PASS** | A @ 3/4" = 52" |
| B is the same at either thickness | **PASS** | B = 30-7/16" |
| All A parts match each other | **PASS** | qty 2 |
| All B parts match each other | **PASS** | qty 2 |
| All D parts match each other | **PASS** | qty 4 |
| All E parts match each other | **PASS** | qty 4 |
| All F parts match each other | **PASS** | qty 2 |
| All G parts match each other | **PASS** | qty 2 |
| All K parts match each other | **PASS** | qty 6 |
| All L parts match each other | **PASS** | qty 8 |

### 2. Board and plywood layout (minimum buy)

| Item | Result | Notes |
|---|---|---|
| 1x6 #1 and #2: A + B + 1" end trim + 1/8" kerf, leftover rips into 6 L each (8 L needed) | **PASS** | used to leftover start 83.562"; leftover 11.438" (need 10.625" × 3 of 1-1/2" with kerf, 4.750" of 5-1/2") |
| 1x6 #3: two ~1-3/4" strips + one 1-1/16" strip fit the 5-1/2" width | **PASS** | 2×1.7812 + 1.0625 + 2×kerf = 4.8750"; leftover width 0.625" |
| 1x6 #3 strip 1 holds two F (40") | **PASS** | 80.125" used of 94" usable; leftover 13.88" |
| 1x6 #3 strip 2 holds two G (19-15/16") | **PASS** | 40.000" used of 94" usable; leftover 54.00" (backup for L or M) |
| 1x6 #3 strip 3 holds J + six K with 1/8" kerf and 1" end trim | **PASS** | 93.000" used of 94" usable; leftover 1.000" |
| Two 1x6s are not enough | **PASS** | A+B leftovers are only 11.44" long; F is 40" and J is 38-5/8". A third 1x6 is required. 2x4 leftovers are reserved for legs and blocks, and are the wrong thickness for 1x parts. |
| Each 2x4: four 17" leg blanks + two 10-1/2" E blanks, with kerf and 1" end trim | **PASS** | 91.625" of 96"; leftover 4.38". Two studs hold all eight blanks and four E blanks. No spare needed. |
| Plywood: crosscut at 52" first so H fits in the 48" × ~43-7/8" remainder | **PASS** | C is about 31-1/8" × 51-3/16". After a 52" crosscut and 1/8" kerf, remainder is 43.875" × 48". H is 19-1/4" × 39-5/16", which fits. If you rip the 31-1/8" width first, the leftover strip is only 16.750" and H will not fit. M plugs come from scrap. |
| Minimum purchase is 3 of 1x6, 2 of 2x4, one 4x8 plywood | **PASS** | No change to the buy list. Lean lumber subtotal stays $100.69. |

### 3. Screw, bolt, and insert lengths

| Item | Result | Notes |
|---|---|---|
| Kreg: coarse thread for pine (official) | **PASS** | K4 manual and learn.kregtool.com: #8 coarse-thread for softwood, plywood, MDF. |
| Kreg official chart has no 11/16" row; 11/16" is in the 3/4" range | **PASS** | K4 chart: 5/8" stock → 1" screw, 5/8" mark; 3/4" stock → 1-1/4" screw, 3/4" mark. learn.kregtool.com “Why material thickness matters”: 1/2" range = 7/16–5/8" (1" screw); 3/4" range = 5/8–7/8" (1-1/4" screw). 11/16" sits in the 3/4" range. On a K4-style jig, set the 3/4" mark and the stop collar on the 3/4" setup-gauge mark (500/700 series: Easy-Set collar window at 3/4"). Use 1-1/4" coarse screws. Test on a scrap of the same thickness so the tip does not break through A. |
| #8 x 2" block screws, placed 1-5/8" from the long tip | **PASS** | Wood path 1-5/8" at that spot, so the screw bites 3/8" into the 11/16" apron and stops 5/16" short of the outside face. Worst case (screw 1/16" off and apron 1/16" thin): 3/16" short. Distance from the screw to the end of the miter face: 1/2". The old 1.5" assumption was wrong for the mitered end, where the path is 0 at the long tip and 2-1/8" at the far end. Two screws per end, stacked: 16 in all. The block is also glued to the floor underside (about 12 sq in of face area), which carries the bolt preload; the screws are insurance. |
| #8 × 1-1/4" down through H into the 1-1/16" ribs | **PASS** | Nominal: through 23/32" measured plywood into a 1-1/16" rib, bite 1/2", tip 1/2" short of the rib bottom. Worst 1/16" (thinner ply, shorter rib): still 3/8" short. Thick ply (3/4"+1/16"): bite still 7/16". Offset the screws in H from the screws coming up through the floor so the tips do not meet in the 1-1/16" rib. |
| #8 × 1-1/4" up through the floor into the ribs / band / dividers | **PASS** | Same stack as H into the ribs. Into the 1-3/4" band or the 1-1/2" dividers the leftover is even larger. Through a 11/16" apron into a divider: bite 9/16", and the far end of L is 5-1/4" away, so no poke-through. Counts in the plan (about every 8" under the band, 4 under J, 1 per K, 2 per divider, plus H at about 6"): about 67, which fits the 100-pack. |
| Two sizes are required | **PASS** | A 1-1/4" screw through a 1-1/2" block would not reach the apron. A 2" screw through 23/32" plywood into a 1-1/16" rib would exit the rib by about 1/4". |
| 1/4-20 x 2-1/2" hex bolt into the 20 mm insert | **PASS** | Under-head length 2-1/2" minus the 1-1/2" block and a 1/16" washer leaves 15/16" in the leg: through the full 0.787" (20 mm) insert and 0.15" beyond it. Hole depth 1-1/4" leaves 5/16" before the bolt tip bottoms. The wood path from the chamfer to the outer corner is 3-3/8", so the tip stays 2-7/16" short of coming out. |
| Two 1/4-20 x 2-1/2" bolts per leg, engagement unchanged | **PASS** | Eight inserts (two 4-packs) and eight bolts. Each bolt still has 15/16" in the leg through the 20 mm insert, as before. |
| Leg joint racking, two 1/4-20 bolts, SF to crushing >= 3 | **PASS** | Assumptions: 40 lb horizontal shove at the 19-1/2" rim, four legs sharing, giving 195 in-lb per joint. The joint is modeled as prying about the bottom of the 2-1/4" block (the leg bearing on the aprons and the floor is ignored). Two bolts, at 5/8" and 1-5/8" from that edge, resist with a 2-1/4" combined lever arm. Each 1/4" SAE washer (5/8" OD on the 5/16" hole, area 0.23 sq in) limits preload to 150-299 lb at 650-1300 psi in the pine. Capacity is 337-673 in-lb. Safety factor to expected pine crushing (1300 psi) is 3.5 at the rim load and 4.8 against the older 140 in-lb (40 lb at bolt height) figure. Both are >= 3. The ratio to a 650 psi allowable (about an NDS short-term value, already reduced from crushing) is 1.7 (rim) and 2.4 (old figure). Snug with the 7/16" socket, do not crank, and re-snug after a week. |

### Kreg pocket-screw settings (sources)

- Kreg K4 owner's manual, Screw Selection / Kreg Jig Setting Chart (kregtool.com): material thickness is the actual thickness; 3/4" stock uses a 1-1/4" screw and the 3/4" jig and stop-collar marks; 5/8" stock uses a 1" screw. Coarse thread for pine.
- Kreg, "Why material thickness matters" (learn.kregtool.com): the 3/4" range is 5/8-7/8" and takes a 1-1/4" screw; the 1/2" range is 7/16-5/8" and takes a 1" screw. 11/16" sits in the 3/4" range.
- Kreg, "How to select the right pocket-hole screw": set the jig and stop collar to the matching range, and use coarse-thread screws in pine.

## Part 3. Block-screw rule

The corner block is mitered at 45° on both ends, so the wood a screw passes through changes along the block: 0 at the long tip, about 2-1/8" at the other end. With a #8 x 2" screw and an 11/16" apron, the screw must start where the block path is 1-5/8", which is 1-5/8" from the long tip. The tip then bites 3/8" into the apron and stops 5/16" short of the outside face. A screw 1/16" off, in a 1/16"-thin apron, is still 3/16" short. Two screws per end, stacked: 16 for the table. The block is also glued to the floor underside (about 12 sq in of face area), which carries the bolt preload; the screws are insurance.

## Part 4. Leg joint recheck with two 1/4-20 bolts

**Racking-load assumptions.** A 40 lb horizontal shove at the rim (19-1/2" above the floor) is the design load: a firm kid lean or shove, not a running impact. The top is stiff, so the four leg joints share the moment equally: 40 × 19.5 / 4 = **195 in-lb per joint**. The older 140 in-lb figure used a 14" arm (the bolt height) and is kept only as a comparison. The check is prying of the block-to-leg joint about the bottom edge of the 2-1/4" block. Bearing of the leg against the aprons and the floor is ignored (conservative). Bolt shear is not the limiter.

**Two-bolt geometry.** The bolts are stacked 1" apart, 5/8" and 1-5/8" up from the bottom of the block, both centered on the 45° face (the chamfer is only about 1" wide, so they cannot sit side by side). Transfer-drill both, same as before. Each bolt still has 15/16" in the leg through the 20 mm insert; a 1-1/4" hole leaves 5/16" before the tip bottoms.

**Capacity.** Each 1/4" SAE flat washer (5/8" OD, bearing on the 5/16" hole) has area 0.23 sq in. Pine under the washer is taken at 650-1300 psi (about an NDS short-term allowable to expected crushing). Equal preload in the two bolts resists 2.25 × P in-lb (0.625" + 1.625"). Capacity is 336-673 in-lb.

**Safety factor.** To expected pine crushing (1300 psi): **3.5** at the 195 in-lb rim load, and **4.8** against the older 140 in-lb figure. Both are ≥ 3. The ratio to the 650 psi allowable (already a reduced design value, not a failure stress) is 1.7 (rim) and 2.4 (old figure). Snug with the 7/16" socket, do not crank, and re-snug the eight bolts after a week.

A 1/4" × 1-1/4" fender washer (Everbilt 825251, 6-pack, $1.57) would raise the allowable-stress ratio to about 8 with the same two bolts, or to about 4 with a single bolt. It is **not on the buy list**: stock for that SKU was not verified. If it is on the aisle with the flat washers, it is a simple swap.

## Part 5. Stability and weight (updated for 8 dividers)

Pine 26 lb/cu ft, plywood 34 lb/cu ft, plates 0.45 lb each, plus 1.1 lb of hardware. Weight is about **57 lb** with the plates (wood alone 52 lb).

- **Floor sag, 150 lb kid sitting on the island:** the load goes into the floor along the island band lines, 30-1/2" span, about 0.08" (L/360 is 0.085"). In practice less, because the island is glued and screwed to the floor and the two work as one deep box. Unchanged by the divider change.
- **Tip-over:** the feet sit inside the corners, so the rim overhangs them by 11/16". Pushing straight down on an edge takes about 1250 lb to tip it. A sideways shove at the rim needs about 44 lb to tip it, but the table slides first (17 to 28 lb on a typical floor).
- Removing the four corner dividers lowers the weight by about 0.3 lb. No change to any other number.

## Part 6. Dry-run findings

Walked the 12 steps in order against the model.

**Checked and fine**

- Every part is cut before it is used: A, B (steps 2-3), C (step 4, from the dry-fit), M and N (steps 1-6), E (step 7), F, G, H, J, K (step 8), L (step 9), D (step 1 blank, step 10 final length).
- No step needs a later part. The legs are cut to length in step 10 from the 17" blanks of step 1 (the frame is final by then). The two block holes are drilled in step 7, before the transfer-drill in step 10. The floor is cut after the dry fit, not before.
- Clamps and drivers reach: the glue-up is done upside down with the open back of the frame facing up, so the pocket screws and clamps are reachable. Corner blocks go in after the frame is glued, from the open back. The screws that fix the island and the dividers go in from the underside while the frame is flipped (before the legs are on).
- Pocket holes (below the groove) do not collide with the dowel holes (above the groove) or with the cove cutouts (8-1/2" and 7-13/16" from the ends).
- Every dimension in the 12 steps matches the cut list within 1/16" (see Part 7).

**Fixed during the dry run**

- The glue-up was folded into the frame step; it is now its own step (5), with a dry fit (step 4), a clamp plan, and a diagonal check.
- Step 9 said to drill pilots down through the floor and then drive screws from below; reworded so it is clear: glue the island and dividers, then drill 3/16" holes up through the floor and drive the screws.
- Floor C now says "cut to fit" at the dry fit, with the model size as a typical value.

**Watch items**

- **Dowel edge margin is only 5/32".** The 3/8" dowel hole sits 11/32" from the end of B (half the apron thickness). Drill slowly with a brad-point bit, and clamp a scrap behind the exit side. Move the dowel in toward the middle of B if you split one.
- **Screw bite is 3/8" into the apron** at the block screws. Place them at the 1-5/8" mark, not by eye.
- **Two bolts per leg.** Transfer-drill both holes, then drive both inserts before you bolt the leg on. Re-snug all eight bolts after a week. Safety factor to crushing is 3.5 at the 40 lb rim shove.
- The insert drill size is "per package"; check it before drilling.

## Part 7. Dimension checks

70 checks, 0 failures. Tolerance 1/16". The script compares the cutting list and the claims in the steps with the measured model geometry.

- PASS: A qty (table 2, model 2)
- PASS: A T (table 0.6875, model 0.6875)
- PASS: A W (table 5.5000, model 5.5000)
- PASS: A L (table 51.8750, model 51.8750)
- PASS: B qty (table 2, model 2)
- PASS: B T (table 0.6875, model 0.6875)
- PASS: B W (table 5.5000, model 5.5000)
- PASS: B L (table 30.4375, model 30.4375)
- PASS: C qty (table 1, model 1)
- PASS: C T (table 0.7188, model 0.7188)
- PASS: C W (table 31.1250, model 31.1250)
- PASS: C L (table 51.1875, model 51.1875)
- PASS: D qty (table 4, model 4)
- PASS: D T (table 2.7500, model 2.7500)
- PASS: D W (table 2.7500, model 2.7500)
- PASS: D L (table 16.3750, model 16.3750)
- PASS: E qty (table 4, model 4)
- PASS: E T (table 1.5000, model 1.5000)
- PASS: E W (table 2.2500, model 2.2500)
- PASS: E L (table 9.6875, model 9.7175)
- PASS: F qty (table 2, model 2)
- PASS: F T (table 0.6875, model 0.6875)
- PASS: F W (table 1.7500, model 1.7812)
- PASS: F L (table 40.0000, model 40.0000)
- PASS: G qty (table 2, model 2)
- PASS: G T (table 0.6875, model 0.6875)
- PASS: G W (table 1.7500, model 1.7812)
- PASS: G L (table 19.9375, model 19.9375)
- PASS: H qty (table 1, model 1)
- PASS: H T (table 0.7188, model 0.7188)
- PASS: H W (table 19.2500, model 19.2500)
- PASS: H L (table 39.3125, model 39.3125)
- PASS: J qty (table 1, model 1)
- PASS: J T (table 0.6875, model 0.6875)
- PASS: J W (table 1.0625, model 1.0625)
- PASS: J L (table 38.6250, model 38.6250)
- PASS: K qty (table 6, model 6)
- PASS: K T (table 0.6875, model 0.6875)
- PASS: K W (table 1.0625, model 1.0625)
- PASS: K L (table 8.9375, model 8.9375)
- PASS: L qty (table 8, model 8)
- PASS: L T (table 0.6875, model 0.6875)
- PASS: L W (table 1.5000, model 1.5000)
- PASS: L L (table 5.2500, model 5.2500)
- PASS: 8 inserts in the model (model has 8)
- PASS: dividers = 8 (model has 8)
- PASS: no corner dividers ()
- PASS: Baseplates 8 (4 x 2) ()
- PASS: overall length (51.8750 appears in plan)
- PASS: overall depth (31.8125 appears in plan)
- PASS: diagonal (60.8527 appears in plan)
- PASS: leg length (16.3750 appears in plan)
- PASS: block long point (9.7175 appears in plan)
- PASS: A length (51.8750 appears in plan)
- PASS: B length (30.4375 appears in plan)
- PASS: rabbet width (0.3750 appears in plan)
- PASS: F length (40.0000 appears in plan)
- PASS: G length (19.9375 appears in plan)
- PASS: J length (38.6250 appears in plan)
- PASS: K length (8.9375 appears in plan)
- PASS: H length (39.3125 appears in plan)
- PASS: groove-to-groove (L) in step 4 (51.2500)
- PASS: Floor fits grooves with 1/16 slack (floor 51.1875 vs 51.1875)
- PASS: step order: legs after blocks/island ()
- PASS: step order: floor cut after dry fit ()
- PASS: hardware strings consistent ()
- PASS: total $136.22 ()
- PASS: two insert packs (Everbilt 1/4-20 x 20 mm Type E insert nut, 4-pack (Aisle 24, Bay 016) | 817798 |)
- PASS: eight bolts ()
