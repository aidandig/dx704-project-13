# Potentially Hazardous City Service Requests — 2025 Review

## 1. Executive summary

A screening of the 2,000 service requests recorded from January 1 through December 31, 2025 identified 208 requests (10.4%) whose descriptions contain predefined potential-hazard signals. The clearest geographic concentration is Old Port (D04): 64 flagged requests and 7.62 per 10,000 recorded residents, the highest district rate. Ground, opening, and road-defect descriptions account for 132 of the 208 flags. Intake handling also merits review: 109 flags were not assigned High priority, including 15 marked Unassigned, and 31 were filed as General Inquiry or Other. These are text-screening results—not verified hazards or proof of a service failure—and should be used to target validation and improve consistent triage.

## 2. Quantitative results

**Finding 1 — Old Port is the strongest observed district concentration, including after a population adjustment.** Of 208 flagged requests, 64 (30.8%) were recorded in Old Port (D04); Eastbank (D02) was next with 39 (18.8%). Old Port recorded **7.62 flagged requests per 10,000 residents**, compared with 4.33 in Eastbank and 2.06 in West Commons, the lowest rate. The Old Port rate is about 1.76 times Eastbank's. These are descriptive differences, not a statistical test or evidence that district conditions caused the reports.

![Potential hazard flags per 10,000 residents by district](charts/district_hazard_rate.png)

**Finding 2 — Road/opening defects dominate the text-screened hazards.** The single-theme classification found 132 Ground/opening/road defect flags (63.5% of all flags), 31 Electrical/overhead instability (14.9%), 29 Sharp/hazardous material (13.9%), and 16 Flooding/access blockage/fallen tree (7.7%). In Old Port specifically, the 64 flags comprised 32 ground/opening/road defects, 16 electrical/overhead instability, 11 sharp/hazardous material, and 5 flooding/access blockage/fallen-tree descriptions.

![Potential hazard themes](charts/hazard_themes.png)

**Finding 3 — More than half of flags were not assigned High priority.** Of the 208 flagged requests, 99 (47.6%) were High, 94 (45.2%) Routine, and 15 (7.2%) Unassigned. Thus **109 (52.4%)** were not High. Across all requests, 23.5% of High-priority requests met the text-screen rule, versus 6.5% of Routine and 11.1% of Unassigned requests. The description screen is not a validated severity assessment; these results indicate a triage consistency question for review, not proof that an individual priority was wrong.

![Recorded intake priority among potential hazard flags](charts/flagged_priority.png)

**Finding 4 — Some flagged descriptions entered broad intake categories.** The flagged requests included 114 in Road Maintenance and 21 in Drainage, but also 16 in General Inquiry and 15 in Other. The latter two categories together account for **31 requests (14.9% of flags)**. This could reflect appropriate routing in some cases, but it is a measurable opportunity to check whether safety-relevant descriptions are being categorized and routed consistently.

![Potential hazard flags by recorded intake category](charts/flagged_intake_category.png)

**Record and status context.** The database contains 2,000 requests and 1,986 distinct incident IDs across the eight districts. The screening matched 208 requests representing 207 distinct incident IDs, so request counts should not be read as counts of unique physical hazards. Of the flagged requests, 22 were closed with a Duplicate reason and 4 remained Open; six requests overall were Open and had no close date. A Duplicate closure may be appropriate consolidation, but it does not independently establish that the underlying issue was resolved.

## 3. Method and reproducibility

The analysis covers requests with creation dates in 2025. A request was counted as a **potential-hazard flag** when its description matched at least one of these text-pattern groups:

- **Ground/opening/road defect:** terms describing sinkholes, a collapsed sidewalk, a widening or bicycle-wheel-sized hole, an open hole or exposed trench opening, a lifted drainage cover, loss of vehicle control on broken pavement, or water spraying through a hole.
- **Electrical/overhead instability:** exposed or apparently energized cable, sparks, electrical lines caught in a tree, a loose signal arm, or a loose object swinging overhead.
- **Flooding/access blockage/fallen tree:** flooding that sends people into moving traffic or floods an entrance, water covering steps, a heavy fallen branch blocking an exit, or a toppled tree involving electrical lines.
- **Sharp/hazardous material:** exposed sharp glass or fragments, sharp scrap or curb concrete, medical sharps, or hazardous-marked containers in a public walkway.

To reduce obvious false positives, descriptions containing explicit qualifications such as “no traffic hazard is visible,” “no leak or exposed equipment,” “no water escaping or visible danger,” “risk is controlled,” or wording that the area is secured, closed off, or inaccessible were excluded from the screen. Each matched request was assigned to one theme using the order listed above (first matching group wins). The district rate is flagged **requests** divided by the district's recorded population, multiplied by 10,000. This transparent keyword rule supports reproducibility, but is not equivalent to a validated hazard classification or manual case review.

## 4. Caveats

- **Uncertain labels and text screening:** A description can mention a risk that is already controlled, use ambiguous wording, or omit key details. The rule can both miss hazards expressed in unlisted language and include non-hazards that happen to match a phrase. Intake category and priority are recorded system labels, not independent confirmation of severity or correct handling.
- **Missing data:** No request descriptions, districts, intake categories, or priorities were missing in the 2,000-request table. However, six requests lacked a close date and were Open. No close date/status field can tell us whether a reported condition was physically verified, repaired, or still present; address-level location and asset identifiers are not part of the examined request fields.
- **District population differences:** District rates use the population values recorded in the database, which helps make raw counts more comparable but does not account for road mileage, infrastructure condition, daytime population, reporting access, or residents' propensity to submit requests. A high rate is not by itself a measure of underlying hazard prevalence.
- **Incomplete requests and repeat reports:** Service requests are reports, not an inventory of all incidents. Unreported conditions are absent, while multiple submissions and duplicate closures can affect request totals. The 208 flagged requests correspond to 207 incident IDs; validation and deduplication could change the apparent concentration.
- **Scope and causality:** This is a single year's request data. The patterns identify where to check next; they do not show what caused a report, establish a district's physical risk, or demonstrate that a particular intake label caused delay or harm.

## 5. Recommended investigation

**Conduct a targeted Old Port validation of the 32 ground/opening/road-defect flags and 16 electrical/overhead-instability flags.** Match each report to its location and asset record where available, confirm whether the condition existed and what action followed, and review the original descriptions alongside priority and intake-category decisions. Include the Routine and Unassigned flags in that review, then use the results to refine a consistent safety-cue and routing checklist for intake staff. This investigation is justified by the concentration in the records; it should test, rather than assume, whether Old Port has more underlying hazards or whether reporting, classification, or other differences explain the pattern.