# Glynn in Plain Sight: Administrative List Maintenance, Residential Mobility, and Civic Access Friction in Coastal Georgia (2020–2026)

**Author:** Jasmine Colbert — Political Data Researcher & Local Systems Analyst  
**Methodology & Governance:** Strictly Aggregate Non-Partisan Research | Tier 0 Verified Baseline | Phase 4 Hostile Claims Audit Enforced  
**Geographic Focus:** Glynn County, Georgia (All 14 Current Analytical Precincts; Deep-Dive Case Studies on Mainland Brunswick `500BWKN`, `501BWKS`, `502BWKC` and St. Simons Island Comparators `201SSIN`, `203SSIS`)

---

## 1. Executive Summary

Across the United States, a high "inactive voter" rate in an urban or working-class precinct is routinely misdiagnosed as voter apathy or rapid residential out-migration. In coastal Glynn County, Georgia, combining **multi-snapshot longitudinal voter-file audits (`June 2026 → August 2026 Tier 0`)**, **USPS National Change of Address (NCOA) mobility bridges**, **polygon-verified precinct crosswalks (`2020 → 2024 → Current`)**, and a **174-meeting municipal/county civic access census** reveals a far more nuanced reality: **voter inactivity is not a single phenomenon.**

Across Glynn County’s **68,944 current registered voters** in the August 2026 Tier 0 baseline, **7,279 registrants (10.56%)** sit on the inactive roll, and **29,686 records (43.06%)** carry an NCOA postal flag. Yet across neighborhoods separated by less than ten miles of causeway and marsh, the mechanisms driving voter inactivity diverge into **four distinct structural archetypes**:

1. **Administrative Mail-Bounce & "No-Contact" Aging (`501BWKS` — Brunswick South / Howard Coffin Park):** Carries the **highest inactive burden in Glynn County (`18.64%` in Aug 2026; `26.49%` pre-purge in June 2026)**, yet exhibits the **lowest NCOA move rate (`44.95%`)** among all focal precincts and a **+2.64 percentage-point increase in official presidential turnout** (`55.42%` in 2020 to `58.06%` in 2024). Residents are not fleeing the neighborhood; rather, informal intra-neighborhood moves, older multi-unit address discrepancies, and returned election mail under O.C.G.A. § 21-2-234/235 trap long-term residents (median tenure 9 years) on the inactive list.
2. **Chronic Structural & Socioeconomic Turnout Depression (`502BWKC` — Brunswick Central / Urbana-Perry Parks):** Exhibits an average inactive registration burden (`10.09%`, below the `10.56%` county average), but suffers the **lowest overall presidential turnout in Glynn County (`49.11%` in 2024)** and the **lowest participation rate among inactive registrants (`7.63%`)**. The barrier in Brunswick Central is not administrative list bloat—it is acute socioeconomic and transit friction combined with deep institutional alienation.
3. **Young Workforce & Campus Renter Mobility (`500BWKN` — Brunswick North / College Place UMC):** Displays a high inactive burden (`15.75%`), the **youngest inactive median age in the county (`35 years`)**, and the **highest mainland inactive voting rate (`17.50%` voted in 2024 despite inactive status)**. Located adjacent to the College of Coastal Georgia (CCGA) and major healthcare apartment corridors, inactivity here reflects lease-cycle apartment turnover among engaged young adults.
4. **Affluent Seasonal & Retiree Formal NCOA Tracking (`201SSIN` & `203SSIS` — St. Simons Island):** Exhibits very low inactive burdens (`6.52%` and `7.28%`), `87.04%` composite island presidential turnout, an older inactive cohort (median age `48–50`), and **overwhelming USPS NCOA prevalence (`72.70%` and `71.80%`)**. Here, inactivity reflects formal postal forwarding by affluent retirees, seasonal residents, and second-home owners.

---

## 2. Reconciling Boundary Changes & Longitudinal Registration Snapshots

### 2.1 The Polygon-Verified Precinct Crosswalk (2020 → 2024 → Current)
Between 2020 and January 2026, Glynn County consolidated its voting precincts from **20 reporting precincts (2020)** to **17 precincts (2024)** and finally to **14 current analytical precincts** (following the January 13, 2026 Board of Elections closure and redistribution of `BRK` Brookman, `ARCO`, and `CST`).

To prevent false precision or arbitrary areal interpolation, historical election returns (`61,952` registered / `42,202` cast in 2020; `61,214` registered / `44,219` cast in 2024) are evaluated strictly within **six exact, non-overlapping Comparison Groups (`CG01`–`CG06`)**:

| Comparison Group | Current Analytical Precincts Included | 2020 Official Turnout | 2024 Official Turnout | Turnout Shift (2020→2024) | Comparability Status |
|---|---|---|---|---|---|
| **CG04 (`500BWKN`)** | `500BWKN` (Brunswick North / College Place UMC) | `60.58%` (1,434 / 2,367) | `60.50%` (1,394 / 2,304) | `-0.08 pp` | **Clean Individual Geography** |
| **CG05 (`501BWKS`)** | `501BWKS` (Brunswick South / Howard Coffin Park) | `55.42%` (1,840 / 3,320) | `58.06%` (1,836 / 3,162) | **`+2.64 pp`** | **Clean Individual Geography** |
| **CG06 (`502BWKC`)** | `502BWKC` (Brunswick Central / Urbana-Perry Parks) | `48.65%` (1,770 / 3,638) | `49.11%` (1,619 / 3,297) | `+0.45 pp` | **Clean Individual Geography** |
| **CG03 (`104JI`)** | `104JI` (Jekyll Island) | `81.14%` (628 / 774) | `84.99%` (623 / 733) | **`+3.86 pp`** | **Clean Individual Geography** |
| **CG02 (SSI Composite)** | `201SSIN` (St. Simons North), `202SSIC` (St. Simons Central) | `83.74%` (9,090 / 10,855) | `87.04%` (9,620 / 11,052) | **`+3.30 pp`** | **Exact Island Composite** |
| **CG01 (Mainland + SSIS)** | `101SGLYN`, `102BLY`, `203SSIS`, `301WGLYN`, `302CGLYN`, `303NGLYN`, `304BAL`, `402EGLYN` | `66.93%` (27,440 / 40,998) | `71.62%` (29,127 / 40,666) | **`+4.69 pp`** | **Exact 8-Precinct Composite** |
| **GLYNN COUNTY TOTAL** | **All 14 Current Analytical Precincts** | **`68.12%` (42,202 / 61,952)** | **`72.24%` (44,219 / 61,214)** | **`+4.12 pp`** | **100% SOVC Reconciled** |

*(Methodological Note: A disputed `0.934 km²` overlap between 2020 `2943 First Baptist` and 2024 `THE` was retained inside `CG01` after GIS verification confirmed `156` mapped county address points within the polygon.)*

### 2.2 Longitudinal Registration Trajectory (June 2026 vs. August 2026 Tier 0 Baseline)
Comparing the **June 10, 2026 pre-maintenance snapshot** (`73,893` total / `10,198` inactive / `13.80%` countywide burden) against the **August 21, 2026 Tier 0 baseline** (`68,944` total / `7,279` inactive / `10.56%` countywide burden) captures the administrative transition of **2,919 inactive records** off the active/inactive roll prior to the fall general election:

| Precinct Code | Common Precinct Name | June 2026 Total Reg | June 2026 Inactive | June 2026 Burden % | Aug 2026 Total Reg | Aug 2026 Active | Aug 2026 Inactive | Aug 2026 Burden % | Inactive Voted 2024 % | Inactive NCOA Flag % | Median Inactive Age |
|---|---|---|---|---|---|---|---|---|---|---|---|
| **`501BWKS`** | **Brunswick South** | 4,254 | 1,127 | `26.49%` | 3,557 | 2,894 | 663 | **`18.64%`** | `14.18%` (94) | **`44.95%`** (298) | 43.0 |
| **`402EGLYN`** | **East Glynn** | 7,206 | 1,124 | `15.60%` | 7,148 | 6,003 | 1,145 | **`16.02%`** | `13.45%` (154) | `38.95%` (446) | 41.0 |
| **`500BWKN`** | **Brunswick North** | 2,912 | 551 | `18.92%` | 2,539 | 2,139 | 400 | **`15.75%`** | **`17.50%`** (70) | `47.50%` (190) | **35.0** |
| **`304BAL`** | **Ballard** | 7,705 | 1,379 | `17.90%` | 7,025 | 6,076 | 949 | **`13.51%`** | `13.59%` (129) | `42.26%` (401) | 41.0 |
| **`303NGLYN`** | **North Glynn** | 5,784 | 572 | `9.89%` | 5,820 | 5,225 | 595 | **`10.22%`** | `12.61%` (75) | `43.70%` (260) | 41.0 |
| **`302CGLYN`** | **Central Glynn** | 8,995 | 906 | `10.07%` | 8,990 | 8,083 | 907 | **`10.09%`** | `11.58%` (105) | `45.31%` (411) | 43.0 |
| **`502BWKC`** | **Brunswick Central** | 4,265 | 753 | `17.66%` | 3,638 | 3,271 | 367 | **`10.09%`** | **`7.63%`** (28) | `47.96%` (176) | 40.0 |
| **`104JI`** | **Jekyll Island** | 914 | 164 | `17.94%` | 757 | 683 | 74 | **`9.78%`** | `24.32%` (18) | `74.32%` (55) | 66.0 |
| **`301WGLYN`** | **West Glynn** | 4,710 | 436 | `9.26%` | 4,715 | 4,288 | 427 | **`9.06%`** | `10.07%` (43) | `49.88%` (213) | 43.0 |
| **`101SGLYN`** | **South Glynn** | 7,220 | 621 | `8.60%` | 7,252 | 6,644 | 608 | **`8.38%`** | `17.60%` (107) | `54.93%` (334) | 45.0 |
| **`102BLY`** | **Blythe Island** | 1,746 | 254 | `14.55%` | 1,505 | 1,392 | 113 | **`7.51%`** | `18.58%` (21) | `58.41%` (66) | 49.0 |
| **`203SSIS`** | **St. Simons South** | 4,828 | 698 | `14.46%` | 4,190 | 3,885 | 305 | **`7.28%`** | `16.07%` (49) | **`71.80%`** (219) | 48.0 |
| **`201SSIN`** | **St. Simons North** | 6,385 | 787 | `12.33%` | 5,679 | 5,309 | 370 | **`6.52%`** | **`21.08%`** (78) | **`72.70%`** (269) | 50.0 |
| **`202SSIC`** | **St. Simons Central** | 6,969 | 826 | `11.85%` | 6,129 | 5,773 | 356 | **`5.81%`** | `23.03%` (82) | `68.54%` (244) | 53.0 |
| **TOTAL** | **Glynn Countywide** | **73,893** | **10,198** | **`13.80%`** | **68,944** | **61,665** | **7,279** | **`10.56%`** | **`14.47%` (1,053)** | **`46.46%` (inact)** | **44.0** |

---

## 3. Civic Access Baseline & Phase 4 Hostile Claims Audit

To understand how institutional scheduling and municipal governance interact with neighborhood participation, Phase 3 and Phase 4 audited **174 dated meeting records (`164 confirmed`, `10 cancelled`)** across **16 governing, planning, utility, development, and housing bodies** between October 6, 2025 and October 5, 2026.

### 3.1 The Time-of-Day Civic Access Divide (`49.4%` Pre-6:00 PM Finding)
Across the **164 confirmed baseline meetings**, **81 meetings (`49.39%`)** were scheduled or recorded as starting **before 6:00 PM**:
- **100% Daytime / Workday (`<5:00 PM`) Bodies:** County Finance Committee (`12/12`), Board of Appeals (`11/11`), Joint Water & Sewer Commission (`13/13`), Golden Isles Development Authority (`9/9`), Glynn County Airport Commission (`11/11`), BATS Policy Committee (`4/4`), Downtown Development Authority (`4/4`).
- **100% Adjacent-Workday (`5:00–5:59 PM`) Bodies:** City Planning & Appeals Commission (`7/7`), Urban Redevelopment Agency (`3/4` at 5:00–5:59 PM, `1/4` before 5:00 PM).
- **Predominantly Evening (`≥6:00 PM`) Bodies:** County Board of Commissioners (`34/37` evening, `91.9%`), City Commission (`18/21` evening, `85.7%`), Mainland Planning Commission (`13/13` evening), Islands Planning Commission (`10/10` evening), Joint Planning Commission (`3/3` evening), Brunswick Housing Authority Board (`5/5` evening).
- **Unresolved Baseline Census:** Glynn-Brunswick Land Bank Authority (published schedule exists, but actual baseline meeting census remains `NOT FOUND` / `UNRESOLVED`).

> [!IMPORTANT]
> **Mandatory Epistemological & Methodological Caveats (Enforced by Phase 4 Audit):**
> 1. **Frequency vs. Consequence:** The `49.4%` pre-6:00 PM figure is a **meeting-record timing statistic only**. It is *not* standalone proof of who holds political power, which decisions were most consequential, or whether public comment would have altered outcomes.
> 2. **Archive Timestamp Caveat:** **21 of the 164 confirmed meeting rows** rely on recorded video/archive timestamps where an official scheduled start time was unavailable in the primary notice or minutes. Archive timestamps must never be described as scheduled start times without primary agenda corroboration.

### 3.2 Phase 4 Hostile Claims Audit Summary (65 Claims Stress-Tested)
Every claim in the *Glynn in Plain Sight* research packet was subjected to an automated and human **Hostile Claims Audit** (`Copy of Glynn_Phase4_Hostile_Claims_Audit.xlsx`), yielding **zero spreadsheet formula errors** across 16 reproducibility checks and classifying all **65 claims** into four transparent governance tiers:
- **`APPROVED` (13 Claims):** Fully reproduced from primary official sources with no scope caveats required.
- **`APPROVED WITH LIMITATION` (35 Claims):** Empirically reproduced but require explicit scope guardrails (e.g., `CLM-003` confirming 21 City Commission meetings while noting that PAC, DDA, URA, and Land Bank late-period censuses remain open; `CLM-004` noting that the City millage no-speaker record relies on indexed video rather than adopted minutes).
- **`HOLD` (15 Claims):** Held from public release pending primary source verification (e.g., `CLM-002` rejecting "evidence-closure" framing; the Reynolds Cottages `$100,000` funding request disposition awaiting primary minutes; and the december 2025 consent-agenda approval of MPC/IPC 6:00 PM calendars, where the reason for the 6:00 PM hour remains `UNRESOLVED`).
- **`DO NOT PUBLISH` (2 Claims):** Blocked permanently where rhetorical synthesis overstated legal open-meetings compliance or causal intent beyond the administrative record.

---

## 4. Non-Partisan Structural Recommendations

1. **GIS & Multi-Unit Address Standardization Audit (Targeting `501BWKS` & `402EGLYN` Mail-Bounce Bloat):**
   - Partner with the Glynn County GIS Department and Board of Elections to reconcile secondary unit designators (apartment/suite numbers) in older multifamily and scattered-site housing in Census Tract 8 (`501BWKS`), preventing routine official election mail from bouncing and triggering O.C.G.A. § 21-2-234 inactive status.
2. **Neighborhood "Affirm Your Address" MVP Clinics & Non-Partisan Guides (`501BWKS` & `500BWKN`):**
   - Demystify Georgia’s inactive status rules at Howard Coffin Park, Selden Park, and the College of Coastal Georgia campus—explicitly educating residents that **registered inactive voters remain 100% eligible to vote in person** upon affirming their current county address.
3. **Microtransit Integration with Early Voting (`502BWKC` → Gloucester Street BOER):**
   - Coordinate non-partisan public transit awareness linking the on-demand **Brunswick Breeze** microtransit service in Brunswick Central (`502BWKC`) directly to the downtown Gloucester Street early voting location and expand weekend advance voting hours across all three county sites.
4. **Evening / Hybrid Access Standards for Quasi-Judicial & Infrastructure Boards:**
   - Encourage daytime infrastructure, finance, and appeals bodies (`JWSC`, `BOA`, `COUNTY_FIN`, `GIDA`) to adopt standardized 6:00 PM public-hearing windows or remote synchronous public-comment options for agenda items directly impacting residential neighborhoods.
