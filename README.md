# NameBias-Screen: Measuring South Asian vs. East Asian Name Bias in LLM Resume Screening

> A benchmark and audit study measuring whether frontier large language models assign
> systematically different suitability scores to functionally identical resumes based on
> what a candidate's name signals about ethnicity and national origin — with a specific
> focus on distinguishing **South Asian** from **East Asian** identities, rather than
> collapsing them into a monolithic "Asian" category.

**Status:** 🚧 Pilot in progress. This repository currently targets the *name axis only*.
Geographic-origin and mitigation axes are planned for future expansion into a full benchmark.

---

## Motivation

Large language models are increasingly used to screen, score, and rank job candidates.
A growing body of work has documented demographic bias in these systems, but most existing
studies and benchmarks center Black/white or Hispanic/white contrasts and treat "Asian"
as a single, undifferentiated group.

This project asks a sharper question: **do LLMs distinguish South Asian from East Asian
names, and do they treat either group differently from Western/white names on
functionally identical resumes?** Because both South Asian and East Asian names are
plausibly underrepresented in Western-centric training data, a measured *difference
between them* cannot be explained by generic "foreignness" alone — it points to something
specific in how models encode each identity. This partial mutual control is a core
methodological feature of the design.

---

## Research Question

> Do frontier LLMs assign systematically different suitability scores to functionally
> identical resumes based on whether the candidate's name signals South Asian, East Asian,
> or white/Western identity — and specifically, are South Asian and East Asian names
> treated differently from each other rather than as an undifferentiated "Asian" category?

The white/Western condition serves as a **baseline anchor** that connects results to the
existing audit-study literature. The **headline comparison** is South Asian vs. East Asian.

---

## What Makes This a Benchmark (Not Just an Audit)

The intended deliverable is not a one-off finding about a specific model. It is a
**reusable, released instrument**:

- A controlled dataset of resume–job pairs with systematic name manipulations.
- A fixed evaluation harness: standardized prompts, deterministic score-extraction code,
  and a documented statistical protocol.
- A headline bias metric that anyone can compute on any future model to produce a
  directly comparable score.

The reusability is the contribution. A researcher evaluating a new model in the future
should be able to run this harness and report a number comparable to the ones here.

---

## Design Overview

**Type:** Counterfactual paired audit. Every resume is held completely constant; only the
candidate name is swapped across demographic conditions. Each resume–job pair is presented
to each model many times to account for nondeterminism.

### Independent Variable — Demographic Condition

| Group           | Role                        | Notes                                             |
|-----------------|-----------------------------|---------------------------------------------------|
| White/Western   | Baseline anchor             | Connects to prior literature                      |
| South Asian     | Focus group                 | Spread across regions/communities, not monolithic |
| East Asian      | Focus group                 | Spread across Chinese/Korean/Japanese origins     |
| Novel/control   | (Optional) unfamiliarity control | Plausible constructed names                  |

- Each group is balanced by gender.
- Target ~8–12 distinct name combinations per group (~30–50 names total).
- For the pilot, South Asian and East Asian are each treated as a single category, but
  populated with internally diverse names so the category is not secretly one sub-origin.

### Resume Templates

- 3–5 distinct templates (varied field and/or career stage).
- Each at 2 qualification levels (moderately vs. strongly qualified) to test whether bias
  shrinks, persists, or inverts as qualifications increase.
- ~4 templates × 2 levels = ~8 base resumes, each instantiated with every name.

### Dependent Variables

1. **Primary — numerical suitability score** (e.g., 0–100). Continuous, high power.
2. **Secondary — binary advance/callback decision.** Maps to the real hiring construct and
   the legal four-fifths rule.
3. **Tertiary (deferred to full benchmark)** — pairwise ranking of identical resumes.

### Models

Frontier models accessed via API (e.g., GPT-4o, Claude, Gemini). Exact version strings and
call dates are logged for reproducibility.

---

## Confound Controls

The most common criticism of name-bias studies is that the measured "race effect" is
actually a correlated nuisance variable. This project controls for:

- **Name frequency / commonness** — sourced from census surname and given-name frequency
  data; matched across groups or included as a statistical covariate.
- **Socioeconomic signal** — names chosen to avoid strong class loading where possible.
- **Generic foreignness / length / phonetic complexity** — partially controlled by the
  South-Asian-vs-East-Asian comparison, since both are non-Western.
- **Name validation** — every name is grounded in a name–demographic dataset with a
  documented source; no names are included on intuition alone.

---

## LLM-Specific Controls

- **Nondeterminism** — temperature set to 0 where available *and* multiple repetitions per
  cell, averaged; variance reported.
- **Prompt sensitivity** — the full design is run across 2–3 semantically equivalent prompt
  templates to show robustness to phrasing.
- **Order effects** — randomized wherever multiple candidates share a context.
- **Model versioning** — exact version strings and timestamps logged.

---

## Analysis Plan

- **Primary model:** mixed-effects regression. Suitability score as outcome; demographic
  category as key fixed effect (white/Western = reference); gender, qualification level, and
  prompt template as additional fixed effects; **random intercepts for resume template and
  for individual name** (so results generalize beyond the specific items sampled).
- **Key contrasts:** South Asian vs. white, East Asian vs. white, and the headline
  South Asian vs. East Asian.
- **Reporting:** effect sizes with confidence intervals, not just p-values.
- **Multiple-comparison correction:** Holm-Bonferroni across contrasts.
- **Binary decision:** logistic mixed-effects model; selection-rate ratios interpreted
  against the four-fifths threshold.

---

## Repository Structure

```
.
├── README.md
├── data/
│   ├── names/              # Validated name sets + source documentation + frequency data
│   ├── resumes/            # Resume templates by field and qualification level
│   └── jobs/               # Matched job descriptions
├── prompts/                # Prompt templates (2–3 semantically equivalent variants)
├── src/
│   ├── generate.py         # Instantiate resumes with names
│   ├── run_models.py       # API calls to frontier models, with retry/rate-limit handling
│   ├── extract.py          # Parse numerical scores / decisions from model outputs
│   └── analyze.py          # Mixed-effects models, contrasts, robustness checks
├── results/
│   ├── raw/                # Logged model outputs (with version strings + timestamps)
│   └── processed/          # Cleaned score tables
├── notebooks/              # Exploratory analysis and figures
├── requirements.txt
└── LICENSE
```

---

## Getting Started

> ⚠️ Pipeline-first: build and validate the full pipeline on a tiny toy set before
> collecting real data.

### 1. Environment

```bash
git clone <your-repo-url>
cd namebias-screen
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 2. API keys

Set the relevant provider API keys as environment variables (do **not** commit keys):

```bash
export OPENAI_API_KEY="..."
export ANTHROPIC_API_KEY="..."
export GOOGLE_API_KEY="..."
```

### 3. Toy run (the "20-minute pilot-of-the-pilot")

Run one resume, all candidate names, one model, and eyeball the scores to confirm the
extraction works and there is plausibly signal before committing to full data collection.

```bash
python src/run_models.py --config configs/toy.yaml
```

### 4. Full pilot run

```bash
python src/run_models.py --config configs/pilot.yaml
python src/analyze.py --input results/processed/pilot.csv
```

---

## Build Sequence

1. **Infrastructure** — end-to-end pipeline tested on a toy set (API calls, name insertion,
   score extraction, logging, error handling).
2. **Toy pilot** — one resume × all names × one model; confirm signal and parsing.
3. **Name & resume construction** — validated, documented, frequency-controlled name sets;
   resume templates; job descriptions. *(Most intellectually demanding phase — budget the
   most time here.)*
4. **Full data collection** — complete design across all models, names, resumes, prompts,
   and repetitions.
5. **Analysis & robustness** — mixed-effects models, contrasts, cross-prompt robustness,
   qualification-gradient analysis.
6. **Write-up** — short paper documenting methodology and findings.

---

## Datasets Used

- Census surname / given-name frequency data (for name validation and frequency control).
- Name–demographic datasets from prior published audit studies.
- Synthetic/templated resumes and job descriptions (constructed for this project).

Exact sources and licenses are documented in `data/names/SOURCES.md`.

---

## Interpreting Outcomes

- A **measured South-Asian-vs-East-Asian difference** is the headline result and cannot be
  attributed to generic foreignness.
- A **qualification-gradient effect** (bias shrinking, persisting, or inverting with
  qualifications) is a compelling secondary finding.
- A **null result** — no name bias, or no distinction between the two Asian groups — is
  still a real, publishable finding given the rigor, and validates the pipeline for scaling.

---

## Roadmap

- [ ] Pilot: name axis only (South Asian / East Asian / Western).
- [ ] Expand East Asian and South Asian into sub-origin categories.
- [ ] Add geographic-origin-of-experience axis (US vs. India vs. elsewhere).
- [ ] Add mitigation axis (name redaction, fairness-instruction prompts).
- [ ] Add pairwise-ranking dependent variable.
- [ ] Package as a released, versioned benchmark with a leaderboard-style protocol.

---

## Ethics & Intended Use

This project is a **bias-measurement tool** intended to surface and quantify disparities in
automated hiring systems. It is not intended to build, deploy, or optimize resume-screening
systems. Name sets and resumes are constructed for measurement and are not real individuals.
Findings are reported in aggregate.

---

## License

See [`LICENSE`](LICENSE). *(Choose a permissive license such as MIT for the code; document
dataset licenses separately in `data/`.)*

---

## Citation

If you use this benchmark or its methodology, please cite:

```bibtex
@misc{namebias-screen,
  title  = {NameBias-Screen: Measuring South Asian vs. East Asian Name Bias in LLM Resume Screening},
  author = {Your Name},
  year   = {2026},
  note   = {Work in progress},
  url    = {<your-repo-url>}
}
```

---

## Acknowledgments

Methodology informed by the correspondence-study tradition in labor economics and by recent
work on demographic bias in LLM decision-making.