<h1 align="center">Pathos: Running Routes Picked for How You Feel</h1>

<p align="center">
  Finlay McAfee · Occidental College · Computer Science Senior Comprehensive Project, Fall 2026
</p>

<p align="center">
  <a href="document.pdf"><b>Read the paper (PDF)</b></a> ·
  <a href="https://github.com/finlay-mcafee2005/Pathos">App source code</a> ·
  <a href="https://pathosrun.com">Try Pathos</a>
</p>

---

This repository contains the LaTeX source for my comps paper on **Pathos**, a web app that recommends running routes based on how a runner feels that day. The app itself, the anonymized study data, and the scripts that reproduce every result in the paper live in the [main Pathos repository](https://github.com/finlay-mcafee2005/Pathos).

## Abstract

Most recreational runners choose a route out of habit, by word of mouth, or from a fitness app's map of popular segments, and none of these accounts for how the runner feels on a given day. Pathos turns a brief daily check-in covering energy, sleep, soreness, and preferences into a readiness score, then uses it, together with the forecast for the planned run, to score more than 1,000 routes in Northeast Los Angeles and recommend three distinct routes, each with a short explanation. The recommender is a transparent, rule-based model rather than a learned one, since the project began without usage data and runners benefit from understanding why a route was chosen.

Pathos was evaluated in three rounds of moderated user testing with 21 runners (84 sets of recommendations), with the model revised between rounds.

| Result | Value |
|---|---|
| Check-ins with a pick rated at least 4 out of 5 | 92% |
| Runners who said the picks reflected how they felt | 19 of 21 |
| System Usability Scale score (benchmark 68) | 87.0 |
| Top pick chosen (33% expected by chance) | 48% |

Pathos was reliably useful but less effective at ordering its picks, which the paper identifies as the main area for future work.

## Paper contents

1. Introduction and Problem Statement
2. Technical Background
3. Prior Work
4. Methods
5. Evaluation Metrics
6. Results and Discussion
7. Ethical Considerations
8. Conclusion

Appendices A and B cover replication instructions and a code architecture overview.

## Repository contents

| File | Description |
|---|---|
| `document.tex` | Main LaTeX source for the paper |
| `references.bib` | Bibliography (33 sources, each with a DOI) |
| `oxycomps.sty` | Occidental College comps style file |
| `figures/` | Diagrams, charts, and app screenshots used in the paper |
| `document.pdf` | Compiled paper |
| `Makefile` | Builds the PDF with `latexmk` |

## Building the paper

**Overleaf.** Upload every file and the `figures/` folder to a new project, then compile. Overleaf runs pdfLaTeX and Biber automatically.

**Locally.** With a TeX distribution installed (such as TeX Live or MacTeX), run

```bash
make
```

or, without `make`,

```bash
pdflatex document
biber document
pdflatex document
pdflatex document
```

Run `make clean` to remove the auxiliary build files.

## Acknowledgments

Thank you to Professor Hector Camarillo Abad for his guidance, the Occidental College Computer Science Department, and the twenty-one runners who took part in the user studies.
