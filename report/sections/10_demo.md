## 10 Demo

The demo is a single static web page for the question a student asks: can I take this course? The student picks one of six sample transcripts or starts from a blank one, edits grades, class standing and non-course conditions such as permissions, and picks a course. The page shows the catalog sentence and our formula for it, answers yes or not yet with a plain-English list of the routes, marks each course code in the sentence as held, missing or not used by the parser, and lists the courses the student can take now (Figure 3). It shows LoRA + grammar on the main model at N = 259, seed 0, the best of the three seeds, and can switch to the LoRA, few-shot and `rules_v1` formulas.

It runs in the browser with no model loaded and no API calls. It reads saved formulas, does not parse new sentences live, and is not an official eligibility check. The page is `app/nlp_demo/simple.html`, published on the `gh-pages` branch at https://madhur2003.github.io/umd-prereq-parser/.

![Figure 3](../figs/demo_page.png)

**Figure 3.** The demo page for BSCI437 (test sentence S0147) with Jordan, a sample first-year student. The sentence asks for BSCI222 or department permission; Jordan has neither, so both are marked missing and the verdict lists them as the two options. The LoRA + grammar formula, seed 0, matches the gold label.
