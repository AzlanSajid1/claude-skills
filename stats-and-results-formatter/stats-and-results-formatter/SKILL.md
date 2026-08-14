---
name: stats-and-results-formatter
description: Converts raw statistical output from Python (scipy, statsmodels, scikit-learn) or R (lm, aov, t.test, glm) into publication-ready APA 7th / IEEE style LaTeX tables, Markdown tables, and academic narrative prose for Overleaf or research reports. Use whenever the user pastes console output, a CSV, or a transcript containing p-values, t/F/chi-square statistics, degrees of freedom, confidence intervals, regression coefficients, R², effect sizes (Cohen's d, eta-squared, odds ratios), or classification metrics and wants a table, equation, or "results" paragraph. Also trigger for "write up these results," "make a LaTeX table for my thesis/FYP/report," "format this ANOVA/t-test/regression output," "check if I'm reporting significance correctly," or mentions of Overleaf, APA style, IEEE format, or a results/findings section. Produce actual formatted table/equation blocks, not just plain prose.
---

# Stats & Results Formatter

## Why this skill exists

Raw output from `scipy.stats`, `statsmodels`, `sklearn`, or R's `summary()` is built for a programmer to debug, not for a reader to interpret. It buries the numbers that matter (test statistic, df, p, effect size, CI) inside verbose console formatting, uses `0.000` where APA requires `< .001`, and never states which comparisons were actually significant. Turning that into a defensible results section requires two separate skills — statistical literacy (did I read this output correctly?) and typesetting (does this look like it belongs in a journal?). This skill does both, in order, so a wrong reading of the numbers never gets typeset into a confident-looking table.

## When to use this skill

Trigger on any of these, even if the user doesn't name the skill or use the word "format":
- Pasted console/terminal output containing statistical results (t-tests, ANOVA, regression summaries, chi-square, correlation matrices, classification reports)
- A request to build a LaTeX table, results paragraph, or equation block for a thesis, FYP, lab report, or paper
- A request to "check" or "audit" whether p-values / significance / effect sizes are being reported correctly
- Mentions of Overleaf, APA, IEEE, "results section," or "write this up"

Don't trigger for simple one-line lookups the user could answer themselves (e.g., "what's the APA symbol for p-value?") — just answer those directly. This skill is for actual conversion/audit work on real output.

## Workflow

Always run **Phase 1 before Phase 2**. Never go straight to formatting — a beautifully typeset table with a misread p-value is worse than no table, because it looks authoritative. If the user only pastes output and says nothing else, assume they want the full pipeline (audit → format) and tell them briefly what you found in the audit before showing the table.

---

## Phase 1: Significance Audit

Before formatting anything, parse the raw output and extract every statistical quantity present. For each one, actively check for the failure modes below rather than passively trusting the numbers as printed — these are the errors that make it into real papers and get caught (or missed) at defense/review time.

### Extraction checklist

Pull out, per test/model:
- Test type (independent/paired t-test, one-way/two-way/repeated ANOVA, simple/multiple/logistic regression, chi-square, correlation, etc.)
- Test statistic (t, F, χ², z) and its sign
- Degrees of freedom — note whether it's a single df (t-test, chi-square) or a pair (F: df_between, df_within / df_numerator, df_denominator)
- Exact p-value as computed
- Effect size if present or derivable (Cohen's d, Hedges' g, η², partial η², R², adjusted R², odds ratio, r)
- Confidence interval bounds and confidence level (95% unless stated otherwise)
- Sample size(s) / N per group
- For regression: coefficient (B/β), standard error, and whether coefficients are standardized

If an effect size is missing but derivable from what's given (e.g., Cohen's d from group means + pooled SD, or from t and df), compute it and flag that you derived it rather than found it directly, so the user can double check the source numbers.

### Checks to actively run

1. **p-value formatting traps.** Python/R often print `p = 0.000` or `p = 1.2e-08` — never report `p = 0.000`, since p is never exactly zero; convert to `p < .001`. Scientific notation should also be converted to APA form (`p < .001`), not left as `1.2e-08`.
2. **Significance vs. threshold mismatch.** Cross-check the stated or implied significance claim against the actual p-value and the stated alpha (default α = .05 if not specified). Flag any case where prose in the source (or the user's draft) calls something "significant" when p > α, or "non-significant"/"trending" when p < α.
3. **Leading zero.** APA style drops the leading zero for p, r, and other statistics that cannot exceed 1 (`p = .03`, not `p = 0.03`). Note this as a formatting rule, not a math error — don't flag it as an "audit issue" in your findings, just apply it silently in Phase 2.
4. **df consistency.** For ANOVA, confirm df_between + df_within = df_total - 1 (or N - 1 depending on design) using N if it's available. For t-tests, confirm df matches N1 + N2 - 2 (independent) or N - 1 (paired/one-sample). If they don't reconcile, flag it rather than silently correcting it — the discrepancy might mean a filtered/dropped-row dataset, which is worth the user knowing about.
5. **CI/point-estimate sanity.** The CI should straddle or align with the reported estimate; for a significant result at α=.05 with a 95% CI, the CI should not contain the null value (0 for differences/coefficients, 1 for odds ratios). Flag mismatches — these usually mean the CI and p-value came from different models or a copy-paste error.
6. **Effect size interpretation.** Don't let a large sample's statistically significant but tiny effect (e.g., d = 0.08) get described as "a strong effect" — statistical significance and practical/effect-size magnitude are different claims. Use standard Cohen's benchmarks (see reference file) when characterizing magnitude in prose, and note explicitly when a result is significant but small.
7. **Multiple comparisons.** If the output includes several tests run on the same data (e.g., multiple pairwise post-hocs, multiple regression predictors treated as independent hypothesis tests), note whether a correction (Bonferroni, Holm, FDR) was applied. If not, mention this as a methodological note rather than silently ignoring it — don't fix it unasked, just flag it.
8. **R² / adjusted R² confusion.** In multiple regression, report adjusted R² alongside R² once more than one predictor is present; flag if only unadjusted R² is given for a multi-predictor model, since it inflates apparent fit.
9. **Classification-metric conflation.** For sklearn-style `classification_report` output, don't let "accuracy" stand in for "precision" or "recall" in the writeup — extract each metric separately per class plus the macro/weighted averages, and don't average an average (weighted F1 is not the mean of per-class F1 unless classes are balanced).

### Reporting the audit

Give the user a short, scannable summary before the tables — a few bullet points is enough for clean output, more if you found real issues:
- What was parsed (test type, key quantities found)
- Any issues caught (mislabeled significance, missing effect size, df mismatch, etc.) — state what's wrong and what the correct reading is
- Anything you derived rather than found directly (e.g., "Cohen's d computed from t and df since it wasn't in the output")

If everything checks out cleanly, say so briefly and move on — don't manufacture caveats for output that's actually fine.

---

## Phase 2: LaTeX / Markdown Formatting

Once the audit is done and the numbers are trustworthy, convert to the requested output. Default to **LaTeX** if the user mentions Overleaf, a thesis, FYP, or paper; default to **Markdown** if they mention a README, notebook, or don't specify a destination. Offer the other format briefly if it seems useful, but don't dump both unless asked.

### General formatting rules (apply always)

- Round to 2 decimal places for most statistics, 3 for p-values, per APA 7th (see `references/apa-stat-reporting.md` for exact per-statistic rules — read that file before producing output if you're unsure of a convention, rather than guessing).
- Italicize statistical symbols in LaTeX with `$t$`, `$F$`, `$p$`, `$R^2$`, `$d$`, etc. — never leave them as plain text `t` or `p` inside a table or sentence.
- Every LaTeX table needs a `\caption`, a `\label{tab:...}` using a short kebab-case key derived from the content, and should use `booktabs` (`\toprule`, `\midrule`, `\bottomrule`) rather than default grid lines — this is the standard academic look and what `\usepackage{booktabs}` in Overleaf expects.
- Always include a table note (`\footnotesize` row or `\begin{tablenotes}`) stating significance markers used, e.g. `*p < .05. **p < .01. ***p < .001.` — never leave asterisks in a table unexplained.
- For narrative prose, follow the exact APA sentence templates in the reference file rather than improvising phrasing — reviewers and supervisors expect the standard cadence (e.g., "A one-way ANOVA revealed a significant effect of..., F(df1, df2) = ..., p = ..., η² = ...").

### Output structure

For each result, produce up to three blocks depending on what's useful for the context (don't force all three if the user only wants one):

1. **LaTeX table** — ready to paste into Overleaf, using the templates in `references/apa-stat-reporting.md` matched to the test type (t-test, ANOVA, regression, correlation matrix, classification report).
2. **Markdown table** — same content, GitHub-flavored Markdown, for notebooks/READMEs.
3. **APA narrative sentence(s)** — the results written as prose, following APA 7th conventions, suitable for dropping straight into a results section.

Read `references/apa-stat-reporting.md` before writing the LaTeX/Markdown/prose whenever the test type is ANOVA, regression, logistic regression, correlation, or anything beyond a simple t-test — the exact notation (subscripts, which df go where, how to present a regression table with SE/β/CI columns) is easy to get subtly wrong from memory, and the reference file has copy-paste-ready templates for each.

### Example (independent-samples t-test)

Given raw scipy output:
```
Ttest_indResult(statistic=2.87, pvalue=0.0043)
Group A: M=78.2, SD=6.1, n=30
Group B: M=73.5, SD=7.4, n=30
```

Phase 1 audit: t and p present; df not printed — compute df = n1+n2-2 = 58; p = .0043 rounds to p = .004 (not < .001, since it's above that threshold — don't over-round into the wrong bucket); Cohen's d not given, compute from means/SDs/pooled SD.

Phase 2 output:

LaTeX:
```latex
\begin{table}[h]
\centering
\caption{Independent Samples $t$-test Comparing Group A and Group B}
\label{tab:ttest-group-comparison}
\begin{tabular}{lccccc}
\toprule
Group & $M$ & $SD$ & $n$ & $t(58)$ & $p$ \\
\midrule
A & 78.2 & 6.1 & 30 & \multirow{2}{*}{2.87} & \multirow{2}{*}{.004} \\
B & 73.5 & 7.4 & 30 & & \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. $d = 0.69$ (medium effect, Cohen, 1988).
\end{tablenotes}
\end{table}
```

APA prose: "An independent-samples $t$-test indicated that Group A ($M = 78.2$, $SD = 6.1$) scored significantly higher than Group B ($M = 73.5$, $SD = 7.4$), $t(58) = 2.87$, $p = .004$, $d = 0.69$."

---

## Handling messy or ambiguous input

- If the input is a screenshot description or partial paste missing key numbers (e.g., p-value given but not the test statistic), ask for the missing piece rather than inventing it — never fabricate a statistic to complete a table.
- If multiple tests are pasted at once (e.g., a full `statsmodels` regression summary with 6 predictors, or an ANOVA with several post-hoc pairs), produce one consolidated table rather than one table per row — that's the actual publication convention.
- If the source is R output (e.g., `summary(lm(...))`, `aov()` table), the parsing logic is the same as Python — R just labels columns differently (`Estimate`/`Std. Error`/`t value`/`Pr(>|t|)` for `lm`, `Df`/`Sum Sq`/`Mean Sq`/`F value`/`Pr(>F)` for `aov`). Map these to the same audit checklist.
- If asked for IEEE style specifically instead of APA, keep the same audit rigor from Phase 1, but adjust Phase 2 output: IEEE tables typically drop APA's tablenotes-significance-marker convention in favor of a simple caption above the table (not below, unlike APA/Overleaf defaults) and prefer `\begin{table}` with `\caption` placed before `\begin{tabular}`. Flag this difference briefly rather than silently applying APA table placement to an IEEE request.

## Reference

`references/apa-stat-reporting.md` contains the full notation rules and copy-paste LaTeX templates for: $t$-tests, one-way and factorial ANOVA, simple and multiple linear regression, logistic regression, correlation, chi-square, and classification-metric tables. Read it before producing formatted output for any test type beyond the basic t-test example above — it's the source of truth for exact APA notation, not this file.
