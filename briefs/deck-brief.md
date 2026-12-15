# Four-Part Brief – Output 3: Deck

## 1. Outcome

A 12–18 slide PowerPoint deck for Saher Distributors Limited's audit committee, which supports a presentation of about 20 minutes. It should tell the committee:
- what IFRS 18 changes, and when it applies to Saher;
- what it means for Saher's reported numbers, the loan covenant and the investor measures;
- what the finance team is doing about it, and the risks and open items;
- the decisions and next steps the committee is asked to support.

It should be a governance briefing, not a technical lecture: one message per slide, figures shown visually, and the detail left to the paper and the Manual.

**Done when:** the deck has 12–18 slides; every figure, term, date and conclusion matches the final paper and Manual; every slide that states a fact about IFRS 18, IAS 7, IAS 34, SECP or ICAP has a source line with a paragraph or page; it ends with an open-items slide and a sources slide; speaker notes support a talk of about 20 minutes; and it passes every pass-or-fail check below.

## 2. Context

**Reader.** The members of the audit committee. They are financially literate non-executives, focused on oversight, risk, the audit and decisions. They aren't IFRS 18 specialists and won't read the paper or the Manual in the meeting.

**Earlier outputs it must agree with.** All three are final and committed:
- `paper/ifrs18-paper.md` (`ba79733`): the source for figures, analysis and conclusions.
- `manual/ifrs18-manual.md` (`4d51527`): the source for the timetable, procedures, controls and quarterly reporting.
- The Word versions of both (`546fd65`, `eec3eab`).

The deck creates no new analysis.

**Which source wins:**
1. **Figures and conclusions:** the paper. **Procedures, timings, controls and quarterly reporting:** the Manual. The Manual is more detailed than the paper in three places: the quarterly reconciliation periods, the reversals in the expenses-by-nature note, and whether the Sindh laws apply to Saher. Where that's relevant, the deck uses the Manual's wording.
2. **Technical rules:** the text of IFRS 18, IAS 7 and IAS 34, then SECP S.R.O. 2444(I)/2025, then ICAP publications. These are cited as they were already verified for the paper and the Manual.
3. **Conflicts:** if the paper and the Manual disagree, or a standard disagrees with either, Claude stops and asks me.
4. **Silence:** if the sources are silent, the deck says so on the open-items slide. It doesn't fill the gap.

**Figures that must appear as in the paper:**
- operating profit 1,845 → 1,665;
- profit before financing and income taxes 1,920;
- profit before taxation 1,510 and profit for the year 1,060, both unchanged;
- EBITDA Basis A 2,145 (cover 5.23x, headroom 505) and Basis B 1,965 (cover 4.79x, headroom 325);
- cash flows +220 / +175 / −395;
- WPPF and WWF (70) in operating;
- Adjusted profit after tax not determined;
- FY2027 is the comparative year, FY2028 the first IFRS 18 year, and the quarter to 30 Sep 2027 the first IFRS 18 interim report.

## 3. Format

- **File:** `deck/ifrs18-deck.pptx`, built directly as PowerPoint. There is no Markdown draft, as the assignment specifies.
- **Size and design:** 16:9 widescreen, with a clean, neutral design of my own. No ICAP, SECP or IFRS Foundation logos or branding, and no logo for Saher, which is fictional.
- **Length:** 12–18 slides, including the title slide and the sources slide, with speaker notes on every slide (about 2,200–2,800 words in total, roughly 20 minutes at a normal speaking pace).
- **Slides:**
  1. Title
  2. Purpose of this briefing and what we ask of the committee
  3. What IFRS 18 changes, in one slide (five categories, new subtotals, MPMs, new notes)
  4. When: IASB effective date, SECP S.R.O., and Saher's timeline (FY2027 comparative, FY2028, Q1 FY2028)
  5. The restated statement of profit or loss, as a chart from 1,845 to 1,665 (profit unchanged)
  6. Where each line goes: a summary of the mapping
  7. WPPF and WWF: classification settled, whether the Sindh laws apply still open
  8. Loan covenant: Basis A vs Basis B, which depends on the loan wording
  9. Investor measures (MPMs): EBITDA and Adjusted profit after tax, and the realignment option
  10. Cash flow statement changes
  11. Quarterly reports: what changes from Q1 FY2028
  12. New disclosures, and the controls the finance team will apply
  13. Implementation timetable (the Manual's phases)
  14. Key risks and open items (these double as the could-not-verify list)
  15. Decisions requested and next steps
  16. Sources
  - Optional appendix (no more than 2 slides, within the 18): the IAS 1 to IFRS 18 reconciliation table and a short glossary.
- **Citations:**
  - Each slide that states a fact has a short source line at the bottom, for example "Source: IFRS 18.69, C1; SECP S.R.O. 2444(I)/2025, p. 1; paper §6".
  - Slide 16 lists the sources in the same style as the paper and the Manual: title, body, date, URL.
  - Saher-specific analysis cites the paper or Manual section it comes from.
- **Could-not-verify list:** slide 14, plus the speaker notes on that slide.
- **Review record:** `deck/ifrs18-deck-review.md` (grades, checks and changes).

## 4. Constraints

**Rules from the assignment (p. 11):**
- "Cite a source I can open, with a paragraph or page, for every statement about IFRS 18, IAS 7, SECP or ICAP. Never invent a source, a quote, an S.R.O. number or a paragraph number. If you cannot find a source, say so."
- "Saher Distributors Limited is fictional. Use only the figures I give you."

**Further constraints:**
1. **No new material.** No new figures, dates, deadlines, loan terms or conclusions. Charts may only show figures that are already in the paper or the Manual.
2. **Consistency.** Use the same terms as the paper and the Manual (for example "profit before financing and income taxes"), and keep the open points open: the loan wording, whether the Sindh laws apply, whether the briefings are written or oral, the tax effect, and the function splits.
3. **Covenant.** Don't suggest that IFRS 18 automatically changes the covenant.
4. **Labels.** Keep requirements, analysis and recommendations distinguishable: a "Recommendation" label on recommendation slides, and source lines on requirement slides.
5. **Legibility.** Body text at least 18 pt, tables and source lines at least 12 pt, and no text overflowing its box.
6. **Rendering check.** Before grading, every slide is exported as an image and looked at.
7. **No real data.** Keep real or personal data out of the public repository.
8. **Ask first.** Ask me before adding a slide topic that isn't in the paper or the Manual, or before going past 18 slides.

**Claude may decide alone:** layout, colours, chart type, wording of headlines, and the order of slides within the flow above.

## Pass-or-Fail Checks

1. 12–18 slides.
2. Every figure in the deck (text, tables, charts and notes) matches the paper or the Manual. This is checked by a script that extracts all the deck's text.
3. The restated numbers reconcile: 1,845 − 180 = 1,665; 1,665 + 255 = 1,920; 1,920 − 410 = 1,510; 1,510 − 450 = 1,060. The cash flows net to zero.
4. Every slide that states a fact has a source line with a paragraph or page, and there is a sources slide.
5. No invented figures, dates or contract terms. The covenant is shown as depending on the loan agreement.
6. There is an open-items slide that serves as the could-not-verify list.
7. A decisions and next-steps slide states what is asked of the committee.
8. Every slide has speaker notes, adding up to about 20 minutes.
9. No text overflows and no font is below the minimum size, as checked on the rendered images.
10. The file is saved as `deck/ifrs18-deck.pptx`.

## Graded Areas – Score Each Out of 10

1. **Accuracy and consistency.** A 10 means every figure, date, term and conclusion matches the paper and the Manual, with open points kept open.
2. **Fit for the audit committee.** A 10 means the deck focuses on what the committee oversees (impact, risk, controls, audit and decisions) in plain language, and is right for 20 minutes.
3. **Citations and source lines.** A 10 means every factual slide has a pinpoint primary source, and the sources slide is complete and consistent.
4. **Visual design and clarity.** A 10 means one message per slide, a headline that states the point, clear charts and tables, a consistent style, and legible text with nothing cut off.
5. **Completeness and flow.** A 10 means it covers what is changing and when, the impact on Saher, the risks, and the decisions and next steps, in a logical order, with speaker notes that carry the talk.

## Final Quality Requirement

- Claude renders every slide, grades each area with evidence, improves the deck, and grades it again, aiming for at least 9.5 in every area with every check passing.
- Any area below 9.5 is named, with the gap written down for my acceptance.
- Grades are kept in `deck/ifrs18-deck-review.md`.
- Commit after each round.
- The assignment requires an independent ChatGPT review for the paper and the Manual only (p. 11, step 3); one may be added for the deck as an optional extra.
