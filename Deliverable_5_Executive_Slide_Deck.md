# Glynn County Electoral & Civic Systems Portfolio (2020–2028) — Executive Presentation Deck

## Glynn County Electoral & Civic Systems Portfolio (2020–2028)
**One Longitudinal Data Engine | Two Analytical Lenses (Non-Partisan Civic Audit & 2028 Progressive Trajectory)**

- Author: Jasmine Colbert — Political Data Researcher, Analytics Engineer & Strategist
- Tier 0 Verified Baseline: 68,944 Registered Voters | 61,665 Active | 7,279 Inactive (10.56% Burden) | 29,686 NCOA Flagged
- Longitudinal Spine: Reconciles 2020 (20 VTDs) → 2024 (17 Precincts) → 2026 Current (14 Precincts) across 6 Exact Comparison Groups
- Dual Capability Showcase: 501(c)(3) Systems & Hostile Audit Rigor + 501(c)(4) Multi-Cycle Voter Reactivation & Turnout Engineering
- Data Governance: 100% Aggregate & Anonymized Architecture — Zero PII / Zero Raw Voter Identifiers Exposed

---

## Slide 2: The Engineering Problem — Why Static Voter Dumps Fail
**Pivoting from Point-in-Time Lists to Longitudinal State-Transition Snapshots in BigQuery**

- Static voter exports cannot distinguish between organic voter reactivation and odd-year Secretary of State list purges.
- Our Multi-Version Canonical Query embeds snapshot_date and extract_version across person, person_election_voted, and NCOA tables.
- June 2026 Snapshot (73,893 reg / 10,198 inactive / 13.80% burden) → Aug 2026 Tier 0 (68,944 reg / 7,279 inactive / 10.56% burden).
- Captured a 2,919-record administrative list-maintenance transition prior to fall GOTV, preventing wasted field turf cuts.
- Universal Phoenix / Democratic Data Exchange schema: Parameterized to scale across all 159 Georgia counties in one execution.

---

## Slide 3: Critical Production SQL Fix — The AV/EV Ballot-Chase Discovery
**Eliminating source_Application_Status = 'A' Inflation Across 30+ BigQuery Reporting Views**

- Bug Diagnosed: Standard AV/EV queries counted source_Application_Status = 'A' (Approved Mail Application) as a cast vote.
- Impact: Inflated early vote totals by treating unreturned absentee ballots as completed votes.
- Engineering Fix: Restricted cast votes strictly to date_ballot_received IS NOT NULL OR ballot_return_status IN ('OK','ACCEPTED').
- Result in Nov 2026 Midterms: Verified 23,907 true early/mail votes cast in Glynn County.
- Strategic Unlock: Isolated the exact universe of approved-but-unreturned mail ballot applicants for final-10-day phone/SMS chase.

---

## Slide 4: Polygon-Verified Precinct Crosswalk (2020 → 2024 → Current)
**Eliminating Areal Interpolation Error After January 2026 Precinct Consolidations (BRK, ARCO, CST)**

- Glynn County redrew precinct lines from 20 reporting units (2020) to 17 (2024) to 14 current analytical precincts (Jan 2026).
- Rather than guessing fractional voter splits, we built 6 Exact Polygon Comparison Groups (CG01–CG06) matching 100% of SOVC totals.
- Clean Individual Precincts: 500BWKN (Brunswick North), 501BWKS (Brunswick South), 502BWKC (Brunswick Central), and 104JI (Jekyll Island).
- GIS Address Verification: Retained a disputed 0.934 km² overlap (2943 First Baptist → 2024 THE) after verifying 156 mapped addresses inside.
- Countywide Presidential Turnout Trajectory: 68.12% (42,202 / 61,952 in 2020) → 72.24% (44,219 / 61,214 in 2024) = +4.12 pp growth.

---

## Slide 5: Lens 1 (Non-Partisan) — Four Distinct Mechanisms of Voter Inactivity
**Why 'Inactive Status' Means Different Things Across Mainland Brunswick vs. Barrier Islands**

- 1. Brunswick South (501BWKS): Highest inactive burden (18.64% Aug / 26.49% June) but LOWEST NCOA move rate (44.95%) & +2.64 pp turnout growth → Mail-bounce & no-contact aging among stable residents.
- 2. Brunswick Central (502BWKC): Average inactive burden (10.09%) but LOWEST turnout in Glynn (49.11%) & lowest inactive voting (7.63%) → Acute socioeconomic & transit friction, not list bloat.
- 3. Brunswick North (500BWKN): High burden (15.75%), YOUNGEST inactive median age (35 yrs), & highest mainland inactive voting (17.50%) → CCGA student & healthcare apartment mobility.
- 4. St. Simons Island (201SSIN / 203SSIS): Low burden (6.52% / 7.28%), 87.04% composite turnout, & >71% NCOA flags → Affluent seasonal, retiree, and second-home postal forwarding.

---

## Slide 6: Lens 1 (Non-Partisan) — Civic Access & Meeting Timing Baseline
**Auditing 174 Dated Meeting Records Across 16 Governing, Planning, Utility & Housing Bodies**

- Confirmed Baseline Census: 164 confirmed meetings and 10 cancellations between Oct 6, 2025 and Oct 5, 2026.
- Core Timing Statistic: 81 of 164 confirmed meetings (49.39%) were scheduled or recorded before 6:00 PM.
- 100% Daytime/Workday (<5 PM) Bodies: Finance Committee (12/12), Board of Appeals (11/11), JWSC Water/Sewer (13/13), GIDA (9/9), Airport (11/11).
- 100% Adjacent-Workday (5:00–5:59 PM): City Planning & Appeals Commission (7/7); URA (75% adjacent, 25% daytime).
- Mandatory Methodological Caveat: 49.4% is a meeting-frequency statistic only; 21 rows use video archive timestamps where scheduled start times were unavailable.

---

## Slide 7: Lens 1 Governance — The Phase 4 Hostile Claims Audit
**Stress-Testing 65 Project Claims for Reproducibility, Scope Limits, and Primary Evidence**

- Every quantitative & qualitative assertion was audited against 85 primary sources (S01–S85) and 16 spreadsheet reproducibility checks (0 errors).
- 13 Claims APPROVED: Fully reproduced from official SOVC, GIS, or meeting minutes without qualification.
- 35 Claims APPROVED WITH LIMITATION: Validated with mandatory scope guardrails (e.g., City Commission late-period closure vs. other boards).
- 15 Claims placed on HOLD: Transparently held pending primary evidence (e.g., Reynolds Cottages $100K disposition; MPC/IPC 6:00 PM hour rationale).
- 2 Claims marked DO NOT PUBLISH: Blocked where synthesis overstated open-meetings legal causality beyond the documentary record.

---

## Slide 8: Lens 2 (Partisan 2028) — The Multi-Cycle Leftward Trajectory Case
**Moving the Needle in Coastal Georgia Without Relying on Single-Cycle Persuasion Miracles**

- Across 6 priority target precincts (202SSIC, 302CGLYN, 104JI, 501BWKS, 304BAL, 402EGLYN), the cumulative 2024 partisan gap was just 185 votes (7,901 Harris vs. 8,086 Trump).
- In those same 6 precincts, 14,018 registered voters did not cast a ballot in 2024 and 3,504 sit on the August 2026 inactive roll (5,526 in June).
- Three Blue/Swing Anchors to Lock: 202SSIC (69.3% Harris, +1,960), 302CGLYN (52.5% Harris, +184 margin with 5,052 unvoted), 104JI (52.3% Harris, +34).
- Three High-Opportunity Shift Precincts: 501BWKS (need 225+ votes), 304BAL (need 354+ votes; 4,011 unvoted), 402EGLYN (need 603+ votes; 1,145 Aug inactives).
- Urban Turnout Engines: 500BWKN (youngest electorate, 17.5% inactive voting) and 502BWKC (1,297 unvoted active Black registrants in Nov 2026).

---

## Slide 9: November 2026 Midterm AV/EV & Racial Turnout Diagnostics
**Pinpointing the 10.2 pp Black vs. White Early Voting Gap and General-Only Voter Pool**

- Nov 2026 Early Voting Cut: 44.45% of active White registrants voted early (17,499 cast vs. 21,868 unvoted) vs. 34.25% of active Black registrants (3,819 cast vs. 7,332 unvoted).
- 7,332 active Black registrants remained unvoted entering Election Day — heavily concentrated in 502BWKC (1,297), 302CGLYN (1,158), 402EGLYN (1,149), 304BAL (1,001), and 501BWKS (901).
- Primary Profile Breakdown of 23,907 AV/EV Voters: 60.0% Republican Primary (14,347), 23.8% Democratic Primary (5,693), 14.9% General-Only / No Primary History (3,551).
- Strategic Takeaway: Progressive growth above 24% requires mobilizing General-Only / No-Primary-History Black and under-45 voters who skip May primaries.

---

## Slide 10: The 3-Lever 2028 Shift & Flip Simulator
**Combining Inactive Reactivation, Active Base Drop-Off Recovery, and Growth-Corridor Registration**

- Lever 1 — Recoverable Inactive Reactivation: Target the 1,053 August 2026 inactive registrants who voted in 2024 (+3 Persistent & +2 Engaged tiers).
- Lever 2 — Active Base Midterm Drop-Off Recovery: Convert 20%–35% of the 7,332 unvoted active Black registrants and General-Only voters into early voters.
- Lever 3 — Secular Growth & Lease-Cycle Registration: Capture young professionals, CCGA students, and healthcare renters in 500BWKN, 304BAL, and 402EGLYN.
- Combined Impact: Secures 302CGLYN (+500+ margin), flips 501BWKS and 304BAL, and shifts countywide & commission district margins by +4.5 to +7.0 points toward 2028.

---

## Slide 11: Differentiated Precinct Field & Civic Prescriptions
**Matching Neighborhood Interventions to Empirical Root Causes**

- Brunswick South (501BWKS): Address-Affirmation MVP Clinics at Howard Coffin/Selden Park + GIS secondary-unit address cleanup to stop mail-bounce inactivity.
- Brunswick Central (502BWKC): Microtransit rides to polls (Brunswick Breeze → Gloucester St BOER) + deep relational organizing with churches & tenant associations.
- Brunswick North (500BWKN): Lease-cycle voter registration & address-affirmation QR kiosks at CCGA campus and Altama Avenue apartment complexes.
- Central Glynn (302CGLYN), Ballard (304BAL) & East Glynn (402EGLYN): High-density weekend door canvassing + VBM ballot chase for unreturned mail applications.
- St. Simons Central (202SSIC) & Jekyll (104JI): Automated NCOA absentee request reminders for seasonal/retiree Democratic base voters.

---

## Slide 12: Portfolio Deliverable Suite & 159-County Scalability
**Production-Ready Assets for Local Stakeholders, State Tables, and Data Hiring Managers**

- Deliverable 1: Interactive 3-Lens Web Portfolio App (Technical Spine | Non-Partisan Civic Study | Partisan 2028 Shift Simulator).
- Deliverable 2A & 2B: Standalone Executive Briefs (Non-Partisan 'Glynn in Plain Sight' Report + Partisan 'Moving the Needle 2028' Strategy Memo).
- Deliverable 3: 6-Tab Master Reconciled Portfolio Workbook (.xlsx & Google Sheet).
- Deliverable 4: SQL & Analytics Engineering Playbook (BigQuery Longitudinal Queries, AV/EV Bug Fix & Hostile Audit Scripts).
- Ready to Scale: Swap county_name = 'GLYNN' to deploy across any of Georgia's 159 counties or national state-table environments.

---
