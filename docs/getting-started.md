# Getting started

[Back to the list](../README.md) · [Evaluation guide](evaluation.md)

For someone who writes Python and knows some computer vision, but has not worked with point clouds or multi-date data. Everything here uses public data and tools, and the first three steps need no GPU.

Each step ends with something to show and a question to answer. If you cannot answer the question, stay on that step.

## Step 1 — Look at the same place twice

Open two dates of a small scene from [MultiChange3D](https://github.com/3DOM-FBK/multichange3d), such as "Open space", in [CloudCompare](https://github.com/CloudCompare/CloudCompare). Colour each date differently and rotate the view.

Find and screenshot:

- three real changes;
- three places that look changed but are not. Say why each one fools you: fewer points, a hidden surface, a small shift, or vegetation.

**Question.** If nothing at all had changed, would the two clouds be identical? List every reason they would not.

## Step 2 — Write three baselines

| Baseline | Idea | What it cannot see |
|---|---|---|
| Height difference | Keep the highest point per cell and subtract | Anything below the top surface; empty cells |
| Cloud-to-cloud (C2C) | Distance from each point to its nearest neighbour in the other date | The difference between a removed surface and an unscanned one |
| M3C2 | Distance along the local surface normal, with a confidence interval | Movement along the surface |

Write the first two yourself with NumPy and SciPy. Use [py4dgeo](https://github.com/3dgeo-heidelberg/py4dgeo) for M3C2, and compare your C2C with CloudCompare's.

The [E-TRAINEE lesson on 3D change analysis](https://3dgeo-heidelberg.github.io/etrainee_heidelberg_2025/module3/03_3d_change_analysis/03_3d_change_analysis.html) explains all three. Its data and helper scripts are elsewhere in the course.

Three details that catch everyone:

- **Direction matters.** Points that were removed exist only in the first date, so searching from the second never visits them.
- **An empty cell is not zero.** Store it as missing.
- **Row *i* in one cloud has nothing to do with row *i* in the other.**

**Question.** Swap the two dates. Which results change, and why?

## Step 3 — Raise a false alarm on purpose

Take one date only, so the true answer is "no change" everywhere.

1. Split it at random into two halves and run your baselines between them.
2. Shift one half by a small known distance and run them again.
3. Thin one half, or cut a region out of it, and run them again.

Plot the false-alarm rate against the size of each disturbance.

**Question.** Which disturbance hurts each baseline most? Which of your false alarms from Step 1 does this explain?

## Step 4 — Train one model, then move it

Choose one track.

| Track | Model | Train on | Then test on |
|---|---|---|---|
| Images | U-Net from the [reality check](https://github.com/isaaccorley/a-change-detection-reality-check) | LEVIR-CD | WHU-CD, original split |
| Point clouds | [Siamese KPConv variants](https://github.com/IdeGelis/torch-points3d-SiamKPConvVariants) | Urb3DCD | A real scene from MultiChange3D |
| No training | [DynamicEarth](https://github.com/likyoo/DynamicEarth) pipelines | – | LEVIR-CD and S2Looking |

Older 3D repositories pin old CUDA and PyTorch versions. If one will not install within two days, choose another and write down why.

**Question.** How far does the score fall on the second dataset? Look at 20 errors and sort them by cause before you suggest a fix.

## Step 5 — Choose a question

A workable question names one source of false change and one test that could prove you wrong. To find one:

1. Take the largest group of errors from Step 4.
2. Look in the [paper list](../README.md#papers) for work that treats that cause as noise.
3. Try its simplest version on your errors. If it fails, you have a question. If it works, you have saved months.

Then write the claim, the split and the stopping rule using the [Evaluation guide](evaluation.md) before running anything.

## Reading order

Eight papers, chosen to disagree with each other.

1. [Qin 2016](https://doi.org/10.1016/j.isprsjprs.2016.09.013) — the map of the field before deep learning.
2. [Lague 2013](https://doi.org/10.1016/j.isprsjprs.2013.04.009) — M3C2, and why a distance needs an uncertainty.
3. [Xiao 2015](https://doi.org/10.1016/j.isprsjprs.2015.04.011) — occlusion, handled with occupancy.
4. [de Gélis 2021](https://doi.org/10.3390/rs13132629) — six methods on the same simulated city.
5. [Corley 2024](https://arxiv.org/abs/2402.06994) — how much of recent progress survives a fair test.
6. [Li 2025](https://arxiv.org/abs/2501.12931) — what happens when models leave their dataset.
7. [Wang 2026](https://doi.org/10.5194/isprs-annals-xi-2-2026-639-2026) — the same test in 3D, across sensors.
8. [Galappaththige 2026](https://arxiv.org/abs/2605.07203) — the unchanged-scene problem, restated for Gaussian splatting.

For each one, write a single line: *what does this paper treat as noise?*
