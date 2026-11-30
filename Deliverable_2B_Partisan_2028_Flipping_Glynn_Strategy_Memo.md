# Moving the Needle in Coastal Georgia: A Multi-Cycle Data & Field Blueprint for Shifting Glynn County Toward 2028

**Author:** Jasmine Colbert — Political Data Strategist & Analytics Engineer  
**Stakeholder Lens:** Progressive Campaigns, Party Committees (Glynn County Democrats — Committee ID `13210`), and State c4 Tables  
**Analytical Horizon:** 2024 Presidential Baseline → 2026 Midterm AV/EV & Reactivation Diagnostics → 2028 Multi-Cycle Leftward Trajectory  
**Data Governance:** 100% Aggregate Precinct & Cohort Strategy (Zero PII)

---

## 1. Strategic Framing: The Multi-Cycle Case for Shifting Glynn by 2028

Flipping or fundamentally shifting a coastal Georgia county where the 2024 top-of-ticket Republican margin was roughly `62% to 37%` countywide does not happen in a single 60-day GOTV sprint. However, viewing Glynn County only through its countywide presidential topline masks **three critical structural realities** uncovered in our precinct-level data pipeline:

1. **Democratic Base Precincts Are Already Winning—or on a Razor’s Edge—and Bleed Votes to Administrative Inactivity:**
   - **St. Simons Central (`202SSIC`)** voted **`69.26%` Harris (`3,479` to `1,519`)**, yet carried `826` June inactives (`356` post-purge in Aug 2026) and `666` unvoted active registrants.
   - **Central Glynn (`302CGLYN`)**—the largest precinct in the county (`8,990` Aug 2026 registrants)—was won by Harris by **just `+184 votes` (`52.51%` to `46.62%`)**, while **5,052 registered voters did not cast a ballot** and **907 registrants sit on the inactive roll**.
   - **Jekyll Island (`104JI`)** was won by Harris by **just `+34 votes` (`52.34%` to `46.85%`)**, with `164` June inactives (`74` in Aug 2026).
2. **A 10.2-Percentage-Point Racial Early Voting Gap Emerged in the November 2026 Midterms:**
   - In our November 2026 AV/EV diagnostic (`23,907` accepted early/mail ballots countywide after stripping unreturned mail applications), **44.45% of active White registrants (`17,499` cast vs. `21,868` unvoted)** voted early, compared to **34.25% of active Black registrants (`3,819` cast vs. `7,332` unvoted)**—leaving **7,332 active Black voters** requiring final-push E-Day mobilization or multi-cycle relational follow-up.
3. **Three High-Density Mainland Precincts (`501BWKS`, `304BAL`, `402EGLYN`) Hold Enough Unvoted Active + Recoverable Inactive Voters to Shift County Commission & Legislative Margins:**
   - Across just six priority target precincts (`202SSIC`, `302CGLYN`, `104JI`, `501BWKS`, `304BAL`, `402EGLYN`), the 2024 cumulative partisan gap across `16,105` ballots cast was **only `185 votes` (`7,901` Harris vs. `8,086` Trump)**, while **`14,018` registered voters in those six precincts stayed home** and **`5,526` sat on the June inactive roll (`3,504` in Aug 2026)**.

---

## 2. The Three-Lever 2028 Trajectory Engine

Rather than relying on persuasion alone, our 2028 model combines **three empirical levers** tested during the 2026 midterm cycle:

```
[LEVER 1: Recoverable Inactive Reactivation]
  • Targets High (+3: Voted 2020 & 2024) and Medium (+2: Voted 2024 while Inactive) tiers
  • 1,053 August 2026 inactive registrants voted in 2024 (14.47% countywide; 17.50% in 500BWKN; 14.18% in 501BWKS)

[LEVER 2: Active Base Turnout & Midterm Drop-Off Recovery]
  • Closes the 10.2 pp Black vs. White Early Voting gap (7,332 active Black registrants unvoted pre-E-Day in Nov 2026)
  • Converts General-Only / No-Primary-History voters into consistent early voters

[LEVER 3: Secular Growth & New-Mover Registration Capture]
  • Captures young renters, CCGA students, and healthcare workers in 500BWKN (median inactive age 35), 304BAL, and 402EGLYN
```

---

## 3. Precinct-by-Precinct 2026 Diagnostics & 2028 Target Matrix

| Precinct Code | Precinct Name & Strategic Role | 2024 Harris / Trump (`Margin`) | 2024 Unvoted Registered | June → Aug 2026 Inactive Roll | Aug 2026 Inactives Who Voted in 2024 | Nov 2026 Total AV/EV Cast (`% Active`) | Nov 2026 Black EV Cast vs. Unvoted Active (`EV Rate`) | 2028 Shift / Flip Target & Field Prescription |
|---|---|---|---|---|---|---|---|---|
| **`202SSIC`** | **St. Simons Central**<br/>*(Secure Dem Base)* | `3,479` / `1,519`<br/>**(`+1,960` / `69.3%`)** | 666 | `826 → 356`<br/>(`5.81%`) | **82** (`23.03%`) | **3,435**<br/>(`59.50%`) | `19` EV / `35` Unvoted<br/>(`35.19%`) | **Secure 100+ High-Value Inactives:** High-turnout Dem stronghold. Automate absentee request alerts & NCOA address updates for 356 seasonal/retiree inactives. |
| **`302CGLYN`** | **Central Glynn**<br/>*(Lock Swing Margin)* | `1,638` / `1,454`<br/>**(`+184` / `52.5%`)** | **5,052** | `906 → 907`<br/>(`10.09%`) | **105** (`11.58%`) | **2,756**<br/>(`34.10%`) | `559` EV / **`1,158` Unvoted**<br/>(`32.56%`) | **Lock & Expand (+184+ Votes):** Largest precinct in Glynn. Mobilizing just 15% of the `1,158` unvoted active Black registrants + `105` engaged inactives doubles the Dem margin. |
| **`104JI`** | **Jekyll Island**<br/>*(Lock Micro-Margin)* | `326` / `292`<br/>**(`+34` / `52.3%`)** | 91 | `164 → 74`<br/>(`9.78%`) | **18** (`24.32%`) | **227**<br/>(`33.24%`) | `2` EV / `3` Unvoted<br/>(`40.00%`) | **Lock (+34+ Votes):** High-propensity older electorate (median inactive age 66). Direct VBM chase to 74 inactives and 31 non-primary general voters. |
| **`501BWKS`** | **Brunswick South**<br/>*(Urban Cure & Flip)* | `683` / `1,133`<br/>**(`-450` / `37.2%`)** | 1,213 | `1,127 → 663`<br/>(**`18.64%`**) | **94** (`14.18%`) | **951**<br/>(`32.86%`) | `462` EV / **`901` Unvoted**<br/>(`33.90%`) | **Close 225+ Vote Gap:** Highest inactive burden (`18.64%`) but lowest NCOA move rate (`44.95%`). Run on-site MVP address-cure clinics + mobilize `901` unvoted active Black voters. |
| **`304BAL`** | **Ballard**<br/>*(Growth Corridor Shift)* | `719` / `1,426`<br/>**(`-707` / `33.4%`)** | **4,011** | `1,379 → 949`<br/>(`13.51%`) | **129** (`13.59%`) | **2,202**<br/>(`36.24%`) | `600` EV / **`1,001` Unvoted**<br/>(`37.48%`) | **Close 354+ Vote Gap:** Massive unvoted active pool (`4,011` in 2024; `1,001` unvoted Black active in Nov 2026) + `129` engaged inactives. Priority door-to-door & new-mover registration turf. |
| **`402EGLYN`** | **East Glynn**<br/>*(Mixed-Class Hub Shift)* | `1,056` / `2,262`<br/>**(`-1,206` / `31.5%`)** | 2,985 | `1,124 → 1,145`<br/>(`16.02%`) | **154** (`13.45%`) | **2,043**<br/>(`34.03%`) | `573` EV / **`1,149` Unvoted**<br/>(`33.28%`) | **Close 603+ Vote Gap:** Largest raw August inactive roll (`1,145`) and `1,149` unvoted active Black registrants. Combine VBM mail-address cure with weekend relational canvassing. |
| **`500BWKN`** | **Brunswick North**<br/>*(Youth & Campus Hub)* | *60.5% Turnout*<br/>*(1,394 Cast)* | 910 | `551 → 400`<br/>(`15.75%`) | **70** (`17.50%`) | **646**<br/>(`30.20%`) | `281` EV / **`651` Unvoted**<br/>(`30.15%`) | **Campus & Healthcare Renter Surge:** Youngest inactive median age (`35`) & highest mainland inactive voting (`17.5%`). Deploy lease-cycle registration at CCGA & Altama apartment complexes. |
| **`502BWKC`** | **Brunswick Central**<br/>*(Deep Base Turnout)* | *49.1% Turnout*<br/>*(1,619 Cast)* | 1,678 | `753 → 367`<br/>(`10.09%`) | **28** (`7.63%`) | **973**<br/>(`29.75%`) | `583` EV / **`1,297` Unvoted**<br/>(`31.01%`) | **Structural Turnout Expansion:** Largest concentration of unvoted active Black registrants (`1,297` pre-E-Day) and lowest county turnout (`49.1%`). Deploy microtransit rides to polls + deep canvassing. |

---

## 4. Key Diagnostics from the November 2026 Midterm AV/EV Pipeline

### 4.1 Why Fixing the `source_Application_Status = 'A'` Bug Changed Field Strategy
Before our SQL audit (`Copy of Glynn convo ongoing!.md`), automated AV/EV tracking queries counted any record with `source_Application_Status = 'A'` (Approved Mail Application) as a cast ballot. Removing that condition exposed the **true ballot-chase universe**: voters who requested and were approved for an absentee ballot by mail but had **not yet returned it (`date_ballot_received IS NULL`)**. In close precincts like `302CGLYN` and `402EGLYN`, isolating unreturned mail applications creates an immediate, high-conversion phone/text chase list in the final 10 days of an election.

### 4.2 Primary Voting Profile vs. General Election Potential (`glynn_primary_vs_gen`)
Across the **23,907 accepted AV/EV voters** in our November 2026 Glynn County summary:
- **Democratic Primary History Voters (`D`):** `5,693` early/mail ballots cast (`23.81%` of AV/EV pool).
- **Republican Primary History Voters (`R`):** `14,347` early/mail ballots cast (`60.01%` of AV/EV pool).
- **General-Only / No Primary History Voters:** `3,551` early/mail ballots cast (`14.85%` of AV/EV pool), plus `316` Non-Partisan (`N`) primary voters.
- **Strategic Implication:** Relying strictly on past Democratic primary voters caps progressive share in Glynn County below `25%`. Reaching `42%–48%+` countywide—and winning `302CGLYN`, `501BWKS`, `500BWKN`, and `502BWKC`—requires mobilizing the **General-Only / No-Primary-History Black and under-45 electorate** that skips May primaries and disproportionately votes late or drops off in midterms.

---

## 5. Differentiated 2028 Field & Budget Allocation Blueprint

Instead of running a uniform door-knocking script across all 14 precincts, field investments for the 2027–2028 cycle should be segmented by each precinct's empirical diagnosis:

1. **Tier 1 — "Address Cure & Early-Vote Shuttle" Turfs (`501BWKS` South, `502BWKC` Central, `402EGLYN` East Glynn):**
   - **Target Universe:** `3,347` unvoted active Black registrants (from the Nov 2026 pre-E-Day cut across these three precincts) + `276` Engaged Inactives (`voted_2024 = 1`).
   - **Tactic:** Door-to-door address verification ("Are you still at this apartment/unit? Let’s check your My Voter Page status on the spot") paired with organized weekend early-voting shuttles to the Gloucester Street and Ballard Park advance voting sites.
2. **Tier 2 — "Margin Lock & Ballot Chase" Turfs (`302CGLYN` Central Glynn, `202SSIC` St. Simons Central, `104JI` Jekyll Island):**
   - **Target Universe:** `1,158` unvoted active Black registrants in `302CGLYN`, `205` Engaged Inactives across the three precincts, and all unreturned VBM applicants (`source_Application_Status = 'A'` and `date_ballot_received IS NULL`).
   - **Tactic:** High-efficiency relational phone/SMS ballot chase + targeted persuasion canvassing among `No Primary History` independent households in `302CGLYN`.
3. **Tier 3 — "Lease-Cycle & Growth Corridor Registration" Turfs (`500BWKN` North, `304BAL` Ballard):**
   - **Target Universe:** CCGA campus housing, Altama Avenue multifamily complexes, and new subdivisions in Ballard (`1,652` unvoted active Black registrants + `199` Engaged Inactives).
   - **Tactic:** Annual September/October and January/February move-in registration drives timed to academic and apartment lease cycles.
