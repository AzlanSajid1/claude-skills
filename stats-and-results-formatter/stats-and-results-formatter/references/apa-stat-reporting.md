# APA 7th Statistical Reporting Conventions & LaTeX Templates

Reference file for `stats-and-results-formatter`. Read the section matching the test type in hand before producing output — don't reconstruct these from memory, the subscript/df/column conventions are easy to get subtly wrong.

## Table of contents
1. [Universal formatting rules](#universal-formatting-rules)
2. [t-tests](#t-tests)
3. [One-way ANOVA](#one-way-anova)
4. [Factorial ANOVA](#factorial-anova)
5. [Simple & multiple linear regression](#linear-regression)
6. [Logistic regression](#logistic-regression)
7. [Correlation](#correlation)
8. [Chi-square](#chi-square)
9. [Classification metrics (ML)](#classification-metrics)
10. [Effect size magnitude benchmarks](#effect-size-benchmarks)
11. [IEEE-style differences](#ieee-style-differences)

---

## Universal formatting rules

| Quantity | Decimal places | Leading zero? | Example |
|---|---|---|---|
| p-value | 3 (or `< .001`) | No | `p = .043`, `p < .001` |
| t, F, χ², z | 2 | Yes if can exceed 1 | `t(28) = 2.87` |
| r, d, η², R², β (standardized) | 2 | No | `r = .45`, `d = 0.69` |
| Means, SDs, raw B coefficients | 2 (or match source precision) | Yes | `M = 78.20` |
| Percentages | 1 | Yes | `62.4%` |
| df | integer, in parentheses after symbol | — | `F(2, 57)` |

**Never write `p = 0.000`.** Convert to `p < .001`. If p is between .001 and .05, report the exact 3-decimal value, not a threshold.

**Statistical symbols are always italicized in LaTeX**: `$M$`, `$SD$`, `$t$`, `$F$`, `$p$`, `$d$`, `$r$`, `$R^2$`, `$N$`, `$n$`, `$\chi^2$`, `$\beta$`, `$B$`, `$SE$`. Use `\textit{}` only for words that aren't already covered by standard math symbols.

**Exact vs. thresholded p**: report the exact value to 3 decimals unless it's below .001, in which case use `< .001`. Don't round `.0009` up to `.001` and report it as an exact value — that crosses the threshold, use `< .001`.

**Significance stars** (when a table uses them instead of a p column): `*p < .05`, `**p < .01`, `***p < .001`. Always define these in a table note — never leave bare asterisks.

**Every APA table needs**: a numbered title above the table (e.g., "Table 1"), an italicized descriptive caption, `\toprule`/`\midrule`/`\bottomrule` (booktabs) rather than full grid lines, and a "Note." line below explaining abbreviations and significance markers.

---

## t-tests

**Independent samples**: report as $t(df) = X.XX$, $p = .XXX$, $d = X.XX$, where $df = n_1 + n_2 - 2$.

**Paired samples**: $t(df) = X.XX$, $p = .XXX$, $d_z = X.XX$, where $df = n - 1$ (n = number of pairs).

**One-sample**: $t(df) = X.XX$, $p = .XXX$, where $df = n - 1$.

Cohen's d (independent, pooled SD):
```
d = (M1 - M2) / SD_pooled
SD_pooled = sqrt(((n1-1)*SD1^2 + (n2-1)*SD2^2) / (n1+n2-2))
```
Cohen's d from t and df (when means/SDs unavailable): `d = 2t / sqrt(df)` (independent, equal-ish n).

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{[Descriptive title, e.g. Group Comparison on Outcome Variable]}
\label{tab:ttest-[short-key]}
\begin{tabular}{lccccc}
\toprule
Group & $M$ & $SD$ & $n$ & $t(df)$ & $p$ \\
\midrule
[Group 1] & X.XX & X.XX & XX & \multirow{2}{*}{X.XX} & \multirow{2}{*}{.XXX} \\
[Group 2] & X.XX & X.XX & XX & & \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. $d = $ X.XX ([magnitude], Cohen, 1988).
\end{tablenotes}
\end{table}
```

### APA prose template
"An independent-samples $t$-test indicated that [Group 1] ($M = X.XX$, $SD = X.XX$) [scored higher/lower/did not differ] than [Group 2] ($M = X.XX$, $SD = X.XX$), $t(df) = X.XX$, $p = .XXX$, $d = X.XX$."

---

## One-way ANOVA

Report as: $F(df_{between}, df_{within}) = X.XX$, $p = .XXX$, $\eta^2 = .XX$ (or $\eta_p^2$ for partial eta-squared in factorial designs — see below).

$df_{between} = k - 1$ (k = number of groups); $df_{within} = N - k$ (N = total sample size).

If significant, always follow with post-hoc results (e.g., Tukey HSD) naming which specific pairs differ — a significant omnibus F alone doesn't say which groups differ.

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{One-Way ANOVA Results for [DV] by [IV]}
\label{tab:anova-[short-key]}
\begin{tabular}{lccccc}
\toprule
Source & SS & df & MS & $F$ & $p$ \\
\midrule
Between groups & XX.XX & X & XX.XX & X.XX & .XXX \\
Within groups & XX.XX & XX & XX.XX & & \\
Total & XX.XX & XX & & & \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. $\eta^2 = $ X.XX.
\end{tablenotes}
\end{table}
```

### APA prose template
"A one-way ANOVA revealed a [significant/non-significant] effect of [IV] on [DV], $F(df_1, df_2) = X.XX$, $p = .XXX$, $\eta^2 = .XX$. Post hoc comparisons using the Tukey HSD test indicated that [Group A] ($M = X.XX$) differed significantly from [Group B] ($M = X.XX$), $p = .XXX$."

---

## Factorial ANOVA

Report each main effect and the interaction separately, each with its own F, df, p, and **partial eta-squared** ($\eta_p^2$, not plain $\eta^2$, once there's more than one factor).

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{Factorial ANOVA Results for [DV]}
\label{tab:anova-factorial-[short-key]}
\begin{tabular}{lccccc}
\toprule
Source & $SS$ & $df$ & $MS$ & $F$ & $\eta_p^2$ \\
\midrule
[Factor A] & XX.XX & X & XX.XX & X.XX$^{*}$ & .XX \\
[Factor B] & XX.XX & X & XX.XX & X.XX$^{*}$ & .XX \\
[A $\times$ B] & XX.XX & X & XX.XX & X.XX & .XX \\
Error & XX.XX & XX & XX.XX & & \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. $^{*}p < .05$.
\end{tablenotes}
\end{table}
```

### APA prose template
"A two-way ANOVA revealed a significant main effect of [Factor A], $F(df_1, df_2) = X.XX$, $p = .XXX$, $\eta_p^2 = .XX$, and a significant [or non-significant] main effect of [Factor B], $F(df_1, df_2) = X.XX$, $p = .XXX$, $\eta_p^2 = .XX$. The interaction between [Factor A] and [Factor B] was [significant/non-significant], $F(df_1, df_2) = X.XX$, $p = .XXX$, $\eta_p^2 = .XX$."

---

## Linear regression

For multi-predictor models, always report both $R^2$ and adjusted $R^2$. Report the overall model F-test, then each coefficient with its SE, standardized β, t, p, and (ideally) a 95% CI on B.

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{Regression Results Predicting [DV]}
\label{tab:regression-[short-key]}
\begin{tabular}{lccccc}
\toprule
Predictor & $B$ & $SE$ & $\beta$ & $t$ & $p$ \\
\midrule
Constant & X.XX & X.XX & --- & X.XX & .XXX \\
[Predictor 1] & X.XX & X.XX & .XX & X.XX & .XXX \\
[Predictor 2] & X.XX & X.XX & .XX & X.XX & .XXX \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. $R^2 = $ .XX, Adjusted $R^2 = $ .XX, $F(df_1, df_2) = $ X.XX, $p = $ .XXX.
\end{tablenotes}
\end{table}
```

### APA prose template
"A multiple linear regression was conducted to predict [DV] from [predictor list]. The overall model was [significant/non-significant], $F(df_1, df_2) = X.XX$, $p = .XXX$, $R^2 = .XX$, adjusted $R^2 = .XX$. [Predictor 1] was a significant positive/negative predictor of [DV] ($B = X.XX$, $SE = X.XX$, $\beta = .XX$, $p = .XXX$), while [Predictor 2] was not a significant predictor ($p = .XXX$)."

Equation form (for reporting the fitted model itself):
```latex
\begin{equation}
\hat{Y} = b_0 + b_1 X_1 + b_2 X_2 + \varepsilon
\end{equation}
```

---

## Logistic regression

Report coefficients on the log-odds scale (B) alongside the odds ratio $e^B$ (often labeled OR or Exp(B)), with a 95% CI on the odds ratio — the CI is essential here since OR is not symmetric like a raw coefficient.

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{Logistic Regression Predicting [Outcome]}
\label{tab:logreg-[short-key]}
\begin{tabular}{lcccc}
\toprule
Predictor & $B$ & $SE$ & $p$ & OR [95\% CI] \\
\midrule
Constant & X.XX & X.XX & .XXX & --- \\
[Predictor 1] & X.XX & X.XX & .XXX & X.XX [X.XX, X.XX] \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. OR = odds ratio. Model $\chi^2(df) = $ X.XX, $p = $ .XXX. Nagelkerke $R^2 = $ .XX.
\end{tablenotes}
\end{table}
```

### APA prose template
"A logistic regression was performed to predict [outcome] from [predictors]. The model was statistically significant, $\chi^2(df) = X.XX$, $p = .XXX$. [Predictor 1] was associated with a significant increase in the odds of [outcome], $B = X.XX$, $p = .XXX$, $OR = X.XX$, 95% CI $[X.XX, X.XX]$."

---

## Correlation

Report as $r(df) = X.XX$, $p = .XXX$, where $df = N - 2$. For a correlation matrix table, use a lower-triangular layout (standard convention — don't fill the full symmetric matrix).

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{Correlations Among Study Variables}
\label{tab:correlation-matrix}
\begin{tabular}{lccc}
\toprule
Variable & 1 & 2 & 3 \\
\midrule
1. [Var 1] & --- & & \\
2. [Var 2] & .XX$^{*}$ & --- & \\
3. [Var 3] & .XX & .XX$^{**}$ & --- \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. $^{*}p < .05$. $^{**}p < .01$.
\end{tablenotes}
\end{table}
```

### APA prose template
"[Variable 1] was significantly [positively/negatively] correlated with [Variable 2], $r(df) = .XX$, $p = .XXX$."

---

## Chi-square

Report as $\chi^2(df, N = XX) = X.XX$, $p = .XXX$. Include Cramér's V as the effect size for tables larger than 2×2, or the phi coefficient for 2×2 tables.

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{Chi-Square Test of Independence: [Variable A] by [Variable B]}
\label{tab:chisq-[short-key]}
\begin{tabular}{lccc}
\toprule
 & [Category 1] & [Category 2] & Total \\
\midrule
[Group A] & XX (XX.X\%) & XX (XX.X\%) & XX \\
[Group B] & XX (XX.X\%) & XX (XX.X\%) & XX \\
\bottomrule
\end{tabular}
\begin{tablenotes}
\footnotesize
\item Note. $\chi^2(df, N = $ XXX$) = $ X.XX, $p = $ .XXX, Cram\'er's $V = $ .XX.
\end{tablenotes}
\end{table}
```

### APA prose template
"A chi-square test of independence showed a significant association between [Variable A] and [Variable B], $\chi^2(df, N = XXX) = X.XX$, $p = .XXX$, Cramér's $V = .XX$."

---

## Classification metrics

For sklearn-style `classification_report` output: keep precision, recall, and F1 per class distinct, then report macro and weighted averages separately. Never describe "accuracy" as if it were precision or recall. Weighted F1 is **not** the arithmetic mean of per-class F1 scores unless classes are balanced — don't average it yourself, use the value scikit-learn already computed.

### LaTeX template
```latex
\begin{table}[h]
\centering
\caption{Classification Performance by Class}
\label{tab:classification-report}
\begin{tabular}{lcccc}
\toprule
Class & Precision & Recall & $F_1$ & Support \\
\midrule
[Class 0] & .XX & .XX & .XX & XXX \\
[Class 1] & .XX & .XX & .XX & XXX \\
\midrule
Accuracy & \multicolumn{3}{c}{.XX} & XXX \\
Macro avg & .XX & .XX & .XX & XXX \\
Weighted avg & .XX & .XX & .XX & XXX \\
\bottomrule
\end{tabular}
\end{table}
```

### Prose template
"The model achieved an overall accuracy of XX.X% (N = XXX). Performance varied by class: [Class 0] achieved a precision of .XX and recall of .XX ($F_1 = .XX$), while [Class 1] achieved a precision of .XX and recall of .XX ($F_1 = .XX$). The macro-averaged $F_1$ score was .XX and the weighted-averaged $F_1$ score was .XX."

---

## Effect size benchmarks

Use these only as conventional labels in prose (e.g., "a medium effect"), and always report the numeric value alongside the label — never the label alone.

| Effect size | Small | Medium | Large |
|---|---|---|---|
| Cohen's $d$ | 0.20 | 0.50 | 0.80 |
| Pearson's $r$ | .10 | .30 | .50 |
| $\eta^2$ / $\eta_p^2$ | .01 | .06 | .14 |
| Cramér's $V$ (df=1) | .10 | .30 | .50 |
| $f^2$ (regression) | .02 | .15 | .35 |

---

## IEEE-style differences

If the user asks for IEEE rather than APA:
- Table caption goes **above** the table (`\caption` before `\begin{tabular}`), not below as in APA.
- Captions are typically terser, often without a full "Note." line — significance markers can be defined inline in the caption instead of a separate tablenotes block.
- IEEE more commonly reports results in-line in the text with minimal narrative scaffolding (fewer full sentences like "A one-way ANOVA revealed..."), favoring direct statements: "Model A outperformed Model B ($p < .01$)."
- Numbering convention is typically "Table I", "Table II" (Roman numerals) rather than "Table 1", "Table 2".
