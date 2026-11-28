# Research: HEC Framework on Generative AI

This note summarizes the Higher Education Commission (HEC) *Framework on Use of Generative AI (GenAI) Tools in Higher Education Institutes (HEIs), 2026* and shows how Socratic AI follows it.

Source: HEC, Islamabad. *Framework on Use of Generative AI (GenAI) Tools in Higher Education Institutes (HEIs)*, 2026.

---

## 1. What the framework says

The framework takes a balanced position. It does not ban AI. It separates **misuse** from **responsible use**.

- **Misuse** is using AI to avoid learning in foundational courses, to misrepresent authorship, or to break explicit course rules (Section 5).
- **Responsible use** is documented, disclosed use with a learning purpose. The framework encourages it (Section 8).

### Key points for this project

| Topic | What the framework requires | Section |
|---|---|---|
| Assessment must measure learning | Assessments should "accurately reflect student learning and understanding" | 3 (i), 4 (i) |
| No punishment on detection alone | Detection is not enough for misconduct. Adverse action needs corroborating evidence of intent to misrepresent | 4 (ix), 10 (iv) |
| Disclosure is not penalized | Disclosing AI use should not count against the student | 4 (ix) |
| Assessment resilience | Assessments should still measure learning when students have AI. Suggested methods include oral examinations, in-class work and portfolios | 7 (N-A) |
| Foundational courses need stricter control | First-year and core courses need tighter rules than research settings | 4 (viii) |
| Explainability | If AI affects decisions about students, the institution must be able to explain how | 7 (F) |
| Data privacy | Student data must be protected, anonymized for AI use, and not shared with third parties without consent | 7 (D), 9 |
| Accessibility | AI policies must not disadvantage students with disabilities | 4 (vi), 7 (E) |
| Human decision-makers | Final decisions on cases rest with committees (DSC or UMCC), not tools | 7 (G), 10 (iv) |

### Misuses the framework names (undergraduate level)

Shortcut learning, impersonation, manipulating automated grading, cheating in assessments, fake citations and bypassing plagiarism tools (Section 5A).

### AI roles the framework encourages

Possibility engine, **Socratic opponent**, **personal tutor**, **study buddy**, writing coach and motivator (Section 8A and Appendix 1).

---

## 2. Where the framework is weak on enforcement

The framework tells institutions what to protect but gives little practical help on how to check learning at scale. Two observations:

1. **Detection is allowed but not trusted.** Section 10 (iv) permits AI-detection tools, then says a detection result alone cannot justify action. Teachers are left to find "corroborating evidence" without a clear method.
2. **Oral checks are recommended but hard to run.** Section 7 (N-A) suggests oral examinations. A teacher with a large class cannot hold one for every assignment.

This gap is what Socratic AI is built to fill.

---

## 3. How Socratic AI aligns

| HEC requirement | How Socratic AI responds |
|---|---|
| Assessment reflects real learning | After submitting, the student answers 3 timed questions about their own work (a short viva) |
| Oral examinations (N-A) | The viva is automated, so every submission can get one |
| No action on detection alone | No AI-text detector is used. Flags are plain sentences with a replay of the moment, and the teacher decides |
| Evidence of intent | An append-only record of edits, runs and time away from the page gives corroborating evidence |
| Socratic opponent, personal tutor, study buddy | The AI mentor Ustaad gives hints and questions, never answers or solution code |
| Fairness and equity | Understanding is graded, not grammar. Roman Urdu answers count fully |
| Explainability | Every flag states its reason in plain words and links to the evidence |
| Data privacy | Student code runs in the browser. Database tables are locked to the server. Real accounts are separate from the sample institution |
| Accessibility | Works in any browser, and lectures, quizzes and Ustaad work on a phone |
| Human decision-makers | The teacher reviews each report and records the decision |

---

## 4. Limits and open questions

- The framework says institutions should verify data protection when using cloud AI (Section 7 D, Section 9). Socratic AI uses hosted models, so an institution deploying it should check data residency and consent rules.
- Identity checks (someone else doing both the work and the viva while logged in as the student) are outside what this tool covers. High-stakes exams still belong in a supervised lab.
- The framework is reviewed every six months (Section 2), so this mapping should be revisited as it changes.

---

## 5. References

- Higher Education Commission, Pakistan. *Framework on Use of Generative AI (GenAI) Tools in Higher Education Institutes (HEIs)*, 2026.
- Stanford HAI. *AI Detectors Are Biased Against Non-Native English Writers* (Liang et al., 2023): <https://hai.stanford.edu/news/ai-detectors-biased-against-non-native-english-writers>
- UNESCO (2023). *ChatGPT and Artificial Intelligence in Higher Education* (cited by the HEC framework, Appendix 1).
