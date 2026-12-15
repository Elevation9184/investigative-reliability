# Investigative Reliability (P08)

**[Run the model in your browser](https://elevation9184.github.io/investigative-reliability/)**

How much can two investigations diverge when they start with the same evidence? P08 gives two independently adjustable tracks for the same synthetic clinical record. It shows how weighting competing explanations, counting repeated findings, taking independent challenge on board, and feeding confidence back into the process can change the result.

## Try it

1. Select **Reset example**. The default tracks finish at **2.9%** (left) and **75.0%** (right), despite seeing the same findings.
2. Select **Make RHS identical to LHS**, then change one right-hand control. The stage-by-stage chart shows where the paths first diverge.
3. To ask the reverse question, choose a **Drag track** and move a ringed point. Fix any settings you want to hold constant. The tool shows one way to approach the target, not the only way to get there.

## What the numbers mean

The score is the assessed confidence in a specified hypothesis under the chosen assumptions. The full-information reference uses the stipulated independent evidence and challenge. It is not an observed clinical rate. Feedback can raise confidence without adding evidence, and is deliberately **not** a Bayesian update.

This is an exploratory model, not a reconstruction of a real case, a clinical decision aid, or a probability of guilt. Parameters are illustrative, not estimated from case data. See **Model assumptions and experimental boundaries** inside the model for equations and research references.

The model is a single self-contained [HTML file](index.html) with no installation or external scripts. It also runs offline if you download and open it locally.

[MIT License](LICENSE).
