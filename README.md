# Investigative Reliability (P08)

[**Run the model in your browser**](https://elevation9184.github.io/investigative-reliability/)

How much can two investigations diverge when they start with the same evidence?

P08 provides two independently adjustable investigative tracks for the same synthetic clinical record. It shows how recognising and weighting competing explanations, counting repeated findings, incorporating independent challenge and feeding confidence back into the process can change the result.

Designed as an interactive sensitivity-analysis and teaching tool, it explores the individual and combined effects of investigative behaviours.

## Try it

1. Select **Reset example**. The default tracks finish at **2.9%** (left) and **75.0%** (right), despite receiving identical evidence.
2. Select **High expertise, strong filtering (RHS)**. Confidence rises from 75.0% to **93.8%**. Greater expertise does not necessarily improve an investigation if competing explanations are systematically discounted.
3. Select **Make RHS identical to LHS**, then change one or more right-hand controls. The stage-by-stage chart shows where the paths diverge and how the effects accumulate.
4. To ask the reverse question, choose a **Drag track** and move a ringed point. Fix any settings you want to hold constant. The tool shows one way to approach the target, not the only way to get there.

## Research foundation

The model draws on three complementary papers:

- [Croskerry, Campbell and Petrie (2023) — The challenge of cognitive science for medical diagnosis](https://doi.org/10.1186/s41235-022-00460-z). The complexity and ambiguity of clinical inference.
- [Graber, Franklin and Gordon (2005) — Diagnostic error in internal medicine](https://doi.org/10.1001/archinte.165.13.1493). Faulty synthesis, premature closure and the interaction of contributing errors.
- [Redelmeier, Koehler, Liberman and Tversky (1995) — Probability judgment in medicine: discounting unspecified possibilities](https://doi.org/10.1177/0272989X9501500305). How discounting unspecified alternatives can inflate confidence in a preferred explanation.

The papers inform the mechanisms modelled, not their numerical calibration.

## What the numbers mean

The score is the assessed confidence in a specified hypothesis under the chosen assumptions. The full-information reference uses the stipulated independent evidence and challenge. It is not an observed clinical rate. Feedback can raise confidence without adding evidence and is deliberately **not** a Bayesian update.

This is an exploratory model, not a reconstruction of a real case, a clinical decision aid or a probability of guilt. Parameters are illustrative, not estimated from case data.

The objective is visibility, not optimisation: to explore how investigative behaviours interact, compound or compensate for one another.

See **Model assumptions and experimental boundaries** inside the model for equations and further detail.

## Running locally

The model is a single self-contained [HTML file](https://github.com/Elevation9184/investigative-reliability/blob/main/index.html) with no installation or external scripts. It also runs offline if you download and open it locally.

[MIT License](https://github.com/Elevation9184/investigative-reliability/blob/main/LICENSE).
