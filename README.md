<p align="center">
  <img alt="Khalanga Heraldic Crest" src="./style/logos/khalanga-crest.png" width="190" />
</p>

<h1 align="center">ASSA Subject A211 — Financial Mathematics</h1>

<p align="center">
  <strong>Khalanga Actuarial Series</strong> · Intermediate Technical Study Notes, Proofs, Python Labs &amp; Beamer Slides · <strong>Actuarial Society of South Africa (ASSA)</strong>
</p>

<p align="center">
  <a href="https://thabangtheactuarycoder.github.io/ASSA-A211-Financial-Mathematics/"><img src="https://img.shields.io/badge/Course%20Notes%20%26%20Slides-Read%20Online-C31330?style=flat-square" alt="Read Online" /></a>
  <img src="https://img.shields.io/badge/ASSA%20Syllabus-2027%20A211-4E5A7A?style=flat-square" alt="ASSA 2027 Syllabus" />
  <img src="https://img.shields.io/badge/Stack-Python%20%7C%20Quarto%20%7C%20LaTeX-1B7A78?style=flat-square" alt="Python Quarto LaTeX" />
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-C98A2B?style=flat-square" alt="MIT License" /></a>
</p>

<p align="center">
  <em>&ldquo;All models are wrong, but some are useful.&rdquo;</em> &mdash; George E. P. Box
</p>

---

Comprehensive study notes, formal derivations, worked exam-style examples, Python visualisations, and LaTeX Beamer lecture slides for **ASSA Subject A211 — Financial Mathematics**, aligned 100% to the **2027 Intermediate Technical Syllabus** (Part I: Theory of Interest Rates 50%; Part II: Equation of Value & Applications 50%).

- **Interactive Study Notes (GitHub Pages):** https://thabangtheactuarycoder.github.io/ASSA-A211-Financial-Mathematics/
- **Compiled Lecture Slides (PDF):** [`pdf/`](./pdf/)
- **LaTeX Slide Sources:** [`slides/`](./slides/)
- **Quarto Book Sources:** [`notes/`](./notes/)

## Syllabus Alignment & Lecture Suite

| Deck | Part | Syllabus Objectives | Core Topics | Slides PDF |
| :--- | :--- | :--- | :--- | :---: |
| `L01_Cashflow_Models_Interest_Rates` | Part I: Theory of Interest Rates | 1.1 – 1.4 | Generalised cashflow models, simple/compound interest & discount, $i, d, i^{(p)}, d^{(p)}, \delta(t)$, real vs. money rates | [PDF](./pdf/L01_Cashflow_Models_Interest_Rates.pdf) |
| `L02_Annuities_Compound_Interest_Functions` | Part I: Theory of Interest Rates | 1.5 – 1.6 | General cashflow streams, level/deferred/$p$-thly/continuous/increasing annuities & perpetuities | [PDF](./pdf/L02_Annuities_Compound_Interest_Functions.pdf) |
| `L03_Term_Structure_Interest_Rates` | Part I: Theory of Interest Rates | 1.7 | Yield-curve theories, discrete & continuous spot/forward rates, bootstrapping, par yield & YTM | [PDF](./pdf/L03_Term_Structure_Interest_Rates.pdf) |
| `L04_Duration_Convexity_Immunisation` | Part I: Theory of Interest Rates | 1.8 | Macaulay & modified duration, convexity, Taylor sensitivity, Redington's immunisation conditions | [PDF](./pdf/L04_Duration_Convexity_Immunisation.pdf) |
| `L05_Equations_of_Value_Loans` | Part II: Equation of Value | 2.1, 2.2.1 | Certain & uncertain equations of value, existence/uniqueness, flat rate vs. APR, loan schedules | [PDF](./pdf/L05_Equations_of_Value_Loans.pdf) |
| `L06_Bonds_Fixed_Interest_Taxation` | Part II: Equation of Value | 2.2.2 – 2.2.4 | Makeham's formula, running & redemption yield, income tax & CGT, optional redemption bounds, index-linked bonds | [PDF](./pdf/L06_Bonds_Fixed_Interest_Taxation.pdf) |
| `L07_Equities_Property_Inflation` | Part II: Equation of Value | 2.2.5 | Ordinary shares (Gordon & variable growth), property rent reviews, real vs. nominal valuation | [PDF](./pdf/L07_Equities_Property_Inflation.pdf) |
| `L08_Project_Appraisal` | Part II: Equation of Value | 2.3 | NPV, accumulated profit (equal & unequal borrow/lend rates), IRR, payback & discounted payback | [PDF](./pdf/L08_Project_Appraisal.pdf) |
| `L09_Past_Paper_Mastery_2019_2026` | Part III: Past-Paper Mastery | 2019–2026 ASSA Exams & 2019 CM1 Ch. 2–14 | Crosswalk, 10 Examiner's Report golden rules, and high-difficulty 2025–2026 ASSA walkthroughs | [PDF](./pdf/L09_Past_Paper_Mastery_2019_2026.pdf) |
| `L10_MCQ_Directional_Patterns` | Part III: MCQ & Objective Mastery | Full Syllabus (Zero-Partial-Credit) | 8 universal MCQ distractor traps, ASSA "No Further Calculations" directional laws, interactive drills | [PDF](./pdf/L10_MCQ_Directional_Patterns.pdf) |

## Building Locally

### Lecture Slides (LaTeX Beamer)

```bash
make all
```

### Online Study Notes (Quarto Book)

```bash
cd notes
quarto render
```

Pushing to `main` automatically publishes the Quarto Book and slide PDFs via GitHub Actions (`.github/workflows/publish-book.yml`).

## Branding & Styling

Custom **Khalanga × ASSA** theme lives in [`style/khalanga-assa-beamer.sty`](./style/khalanga-assa-beamer.sty) and [`notes/theme/`](./notes/theme/), pairing the **Khalanga Heraldic Crest** (`style/logos/khalanga-crest.png`) with the ASSA colour palette (ASSA Crimson `#C31330`, Dark Crimson `#8F0D22`, ASSA Slate `#4E5A7A`, Deep Slate `#2B3448`, Teal `#1B7A78`, and Gold `#C98A2B`).

## License

Released under the [MIT License](./LICENSE) © 2026–2027 Thabang Bongani Junior Baloyi (*Khalanga Actuarial Series*).
