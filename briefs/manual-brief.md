# Four-Part Brief – Output 2: Manual

## 1. Outcome

A practical, step-by-step IFRS 18 implementation manual for Saher Distributors Limited's finance team. It should take the team from today (December 2026) to the first IFRS 18 annual financial statements for the year ending 30 June 2028.

The Manual must contain the seven elements the assignment requires (ICAP, 2026, p. 8):
1. A transition timetable.
2. A table mapping each line item to its IFRS 18 category.
3. Worked steps for restating the comparative year (FY2027).
4. Worked steps for the new notes: the IFRS 18.C3 reconciliation, the expenses-by-nature note (IFRS 18.83), the MPM note (IFRS 18.122–123), and aggregation and labels.
5. The cash flow statement changes under the amended IAS 7.
6. What changes in the quarterly (IAS 34) reports.
7. A practical checklist and a glossary.

Each step must say what to do, who does it (a suggested role), when, and which rule requires it.

**Done when:** the Manual is 3,000–4,500 words; contains all seven elements; uses exactly the same figures, terms and conclusions as the final paper; reconciles every calculation; cites a paragraph or page for every statement about IFRS 18, IAS 7, IAS 34, SECP or ICAP; ends with a reference list and a Could Not Verify list; and passes every pass-or-fail check below.

## 2. Context

**Reader.** Saher's finance team: the financial controller, the financial reporting manager, accountants, the tax team, treasury and the ERP team. They know IAS 1 and Saher's ledgers, but not IFRS 18. The Manual is a working tool. It is not an analysis paper and does not repeat the paper's arguments.

**Earlier output it must agree with.** `paper/ifrs18-paper.md` (final, approved, commit `ba79733`; Word version `546fd65`). The Manual uses the paper's figures, terms, category decisions, timings and open points. It may add procedural detail, but it must not contradict the paper.

**Values fixed by the paper.** The Manual must use these exactly:

| Item | Value |
|---|---|
| First IFRS 18 year / comparative year | FY2028 (1 Jul 2027 – 30 Jun 2028) / FY2027 |
| First IFRS 18 interim | Quarter to 30 Sep 2027 |
| Operating profit: IAS 1 → IFRS 18 | 1,845 → 1,665 |
| Profit before financing and income taxes | 1,920 |
| Profit before taxation / profit for the year | 1,510 / 1,060 (unchanged) |
| Investing / financing totals | 255 / (410) |
| EBITDA Basis A / Basis B | 2,145 (5.23x) / 1,965 (4.79x); headroom 505 / 325 |
| Cash flows: operating / investing / financing | +220 / +175 / −395 |
| WPPF and WWF (70) | Operating; WPPF is in the employee-benefits note |
| Adjusted profit after tax | Not determined (tax effect unknown) |
| Tags | [Req] / [Analysis] / [Assumption] / [Rec] |

**Which source wins:**
1. On technical rules: the text of IFRS 18, IAS 7 and IAS 34 (IFRS Foundation 2026 issued editions), then SECP S.R.O. 2444(I)/2025, then ICAP publications. Audit-firm guidance is only a second source.
2. On Saher's facts and figures: the assignment (ICAP, 2026, pp. 5–7) as already applied in the paper.
3. **If a standard and the paper disagree,** Claude stops and asks me. It doesn't silently depart from the paper. A fix goes into both documents.
4. **If the sources are silent** (for example on Saher's ERP, publication deadlines or quarterly figures), the Manual says so, adds the item to the Could Not Verify list, and uses blank or "to be completed" fields instead of invented content.

**New research the Manual will need beyond the paper**, all to be verified against the official text before it is cited:
- the IAS 34 amendments made by IFRS 18, for the quarterly section;
- the IFRS 18 Appendix A definitions, for the glossary;
- the IFRS 18 paragraphs on aggregation and labels, and on the C3 and C5 reconciliations.

## 3. Format

- **File:** `manual/ifrs18-manual.md` (Markdown). The Word version is made only after I approve the Markdown.
- **Length:** 3,000–4,500 words of written content. The count follows the same convention as the paper: it excludes tables, the References and the Could Not Verify list, and the Manual states this. Tables are a core part of a manual, so all needed tables are kept.
- **Structure:**
  1. Purpose, scope and how to use this Manual
  2. Key facts at a glance (the fixed values above)
  3. Transition timetable (table: phase, task, owner, deadline, source), in line with the paper's Section 10 timings
  4. Line-item mapping to IFRS 18 categories (table), plus a decision procedure for new or unusual items, with a "Saher GL code: to be completed" column
  5. Worked steps: restating the comparative year (FY2027)
  6. Worked steps: the new notes
  7. Cash flow statement changes (IAS 7)
  8. Quarterly reports (IAS 34)
  9. EBITDA, covenant and MPM controls: short procedures that point to the paper
  10. Practical checklist (tick-box, by phase, with owner and reference)
  11. Glossary
  12. References (title, author or body, date, URL, as the assignment requires on p. 12)
  13. Could Not Verify list
- **Citations:** the same style as the paper, for example [Req: IFRS 18.C3]. Every rule has a paragraph or page. Saher-specific analysis cites the rule it applies.

## 4. Constraints

**Rules from the assignment (p. 11):**
- "Cite a source I can open, with a paragraph or page, for every statement about IFRS 18, IAS 7, SECP or ICAP. Never invent a source, a quote, an S.R.O. number or a paragraph number. If you cannot find a source, say so."
- "Saher Distributors Limited is fictional. Use only the figures I give you."

**Further constraints:**
1. **No new figures.** Use only the assignment's figures as applied in the paper. Don't create FY2027 or quarterly amounts, GL codes, ERP names, dates for Saher's results releases or loan terms.
2. **Worked example on FY2026.** The worked steps use the FY2026 figures as an illustration of the method, labelled as such, exactly as the paper does. FY2027 figures don't exist yet.
3. **Same terms as the paper.** No synonyms for defined terms: for example "profit before financing and income taxes", not "EBIT".
4. **No contradicting the paper.** Any departure from the paper's conclusions needs my approval first.
5. **Labelled statements.** Separate requirements [Req], Saher application [Analysis], assumptions [Assumption] and recommendations [Rec].
6. **Covenant.** Don't assume the IFRS 18 change alters the loan's covenant definition.
7. **Gaps.** Mark gaps and assumptions instead of filling them.
8. **Ask first.** Ask me before any major accounting judgement that the sources or the paper don't support.
9. **Roles, not names.** Owners are suggested roles. Saher's organisation chart isn't given.
10. **No real data.** Keep real or personal data out of the public repository.
11. **No Word file yet.** Don't create the .docx until I approve the Markdown.

**Claude may decide alone:** wording, the order of steps within a section, table layout, and checklist granularity.

## Pass-or-Fail Checks

1. All seven required elements are present.
2. Every figure matches the paper. A cross-check table of each Manual figure against its paper section is produced at review.
3. Terms and category decisions are the same as the paper's (WPPF/WWF, gain on disposal, FX loss, associate, lease interest).
4. The restated statement and the C3 reconciliation reconcile: profit 1,060 and PBT 1,510 under both bases; 1,665 + 255 − 410 − 450 = 1,060.
5. The cash-flow effects net to zero: +220 + 175 − 395.
6. No invented figures, dates, GL codes or contract terms.
7. Every IFRS 18, IAS 7, IAS 34, SECP and ICAP statement has a paragraph or page citation to a source that can be opened.
8. There is a reference list (title, body, date, URL) and a Could Not Verify list.
9. Every step has an action, an owner, timing and a source.
10. The word count is 3,000–4,500 on the stated convention.

## Graded Areas – Score Each Out of 10

1. **Technical accuracy.** A 10 means every procedure is correct under IFRS 18, IAS 7 and IAS 34, requirements are separated from recommendations, and nothing is overstated.
2. **Consistency with the paper.** A 10 means every figure, term, category, date and open point matches the paper, shown by the cross-check table.
3. **Practical usability for the finance team.** A 10 means a team member could carry out the transition from the Manual alone: clear steps, owners, timings, templates, the checklist and the glossary.
4. **Research quality and citations.** A 10 means every rule is pinpointed to a primary source that can be opened, nothing is fabricated, and the Could Not Verify list is complete.
5. **Completeness and clarity.** A 10 means all seven elements are covered in enough depth, the Manual is within the word range, and it is well structured without repeating the paper.

## Final Quality Requirement

- Claude grades each area with evidence, then improves the draft over several rounds, aiming for at least 9.5 in every area with every check passing.
- An independent ChatGPT review follows. ChatGPT gets the brief and the draft, not Claude's grades.
- Claude then responds to each finding, re-runs the checks and gives final grades.
- Any area below 9.5 is named, with the gap written down for my acceptance.
- Grades and responses are kept in `manual/ifrs18-manual-review.md`, as was done for the paper.
- Commit after each round.
