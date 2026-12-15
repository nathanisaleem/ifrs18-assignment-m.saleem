# Deck Review Record – Output 3

Deck: `deck/ifrs18-deck.pptx` (16:9, 17 slides). Brief: `briefs/deck-brief.md` (commit `35784c1`).
Sources: final paper (`ba79733`) and final Manual (`4d51527`).

## 1. Grade history

| Graded area | Round 1 |
|---|---:|
| Accuracy and consistency | 9.5 |
| Fit for the audit committee | 9.4 |
| Citations and source lines | 9.2 |
| Visual design and clarity | 9.2 |
| Completeness and flow | 9.5 |

## 2. Round 1 (Draft 1)

**How it was built.** A pptxgenjs script with its own theme (teal, amber and slate; Cambria headings, Calibri body), two layouts (light content, dark title), sections and speaker notes on every slide. Every slide was exported through PowerPoint as an image and inspected. The first render showed six layout faults, which were fixed and re-rendered:
- figures split from "Rs" and dates split across lines (non-breaking spaces added);
- a broken table header ("Reconciliatio-ns") on slide 11;
- a note overlapping the table on slide 11;
- the total line touching the cards on slide 6;
- titles centred (now left-aligned);
- a large gap on slide 9.

**Slides.**
1. Title
2. Purpose and asks
3. What IFRS 18 changes
4. When it applies
5. Restated statement of profit or loss (chart)
6. Where each line goes
7. WPPF and WWF
8. Loan covenant
9. Investor measures (MPMs)
10. Cash flows (chart)
11. Quarterly reports
12. New disclosures and controls
13. Implementation timetable
14. Key risks and open items
15. Decisions requested
16. Sources
17. Appendix: C3 reconciliation

### Pass-or-fail checks

| # | Check | Result | Evidence |
|---|---|---|---|
| 1 | 12–18 slides | Pass | 17 slides, including one appendix slide |
| 2 | Every figure matches the paper or Manual | Pass | Script extracted all slide, table and notes text: 140 distinct numbers; every one is in the paper or Manual except paragraph numbers (e.g. 122–123) and "slide 15" |
| 3 | Restated numbers reconcile; cash flows net to zero | Pass | 1,845 − 180 = 1,665; 1,665 + 255 = 1,920; 1,920 − 410 = 1,510; 1,510 − 450 = 1,060; +220 + 175 − 395 = 0 |
| 4 | Source line on every factual slide; sources slide | Pass | Slides 2–15 and 17 have source lines; slide 16 lists sources |
| 5 | No invented figures, dates or terms; covenant depends on the loan | Pass | Slide 8: "IFRS 18 does not change the contract by itself"; title says "depending on the loan wording" |
| 6 | Open-items slide | Pass | Slide 14, from paper §13 and Manual §13 |
| 7 | Decisions and next steps slide | Pass | Slide 15, five asks, labelled "Recommendation" |
| 8 | Speaker notes on every slide, about 20 minutes | Pass | Notes on all 17 slides; 2,299 words (within 2,200–2,800) |
| 9 | No overflow; minimum font sizes | Pass | All 17 renders inspected after fixes; smallest text 12 pt (source lines and title-slide footnote); body text 16–18 pt in cards and tables |
| 10 | File name | Pass | `deck/ifrs18-deck.pptx` |

### Evidence for the Round 1 grades

**Accuracy and consistency – 9.5.** Every figure and term matches the paper and Manual; open points (loan wording, Sindh Act applicability, written or oral briefings, tax effect, function splits) stay open.

**Fit for the audit committee – 9.4.** Governance focus, plain headlines that state the point, five clear asks. Some slides (7, 12) still carry more text than a committee slide needs.

**Citations and source lines – 9.2.** Pinpoint sources on every factual slide. The sources slide shortens several URLs to the domain (ifrs.org, icap.org.pk, srb.gos.pk) and omits IAS 8, IAS 28 and IAS 36 from the IFRS Foundation entry.

**Visual design and clarity – 9.2.** Consistent theme, native charts, one message per slide. Slides 7, 9 and 12 leave uneven white space at the bottom; there are no icons; some body text in cards is 16 pt rather than 18 pt.

**Completeness and flow – 9.5.** It follows the approved flow: change, timing, impact, preparation, risks, decisions. The speaker notes carry the talk.

### To fix in Round 2

1. Sources slide: full URLs with access dates, and the complete list of standards cited.
2. Balance white space on slides 7, 9 and 12; trim text on slides 7 and 12.
3. Raise body text in cards to 18 pt where it fits.
4. Consider simple icons in the badges for visual rhythm.
