# Evaluation guide

[Back to the list](../README.md) · [Getting started](getting-started.md)

How to show that a method found change, rather than a difference in how the scene was recorded. The last section is a checklist you can copy.

## 1. State a claim that can fail

> Under **[conditions]**, **[method]** beats **[the strongest simple baseline]** on **[metric]** by **[amount]**, because **[mechanism]**. I will drop the claim if **[observation]**.

Write it before the experiment. If you cannot fill in the last blank, the claim is not ready.

## 2. Split by place, not by sample

- Keep every date, crop and viewing direction of one place on the same side of the split.
- Check for duplicates between sides. A reused split of WHU-CD had about 85% of its test set in training ([Corley 2024](https://arxiv.org/abs/2402.06994)).
- Check that evaluation loads the test set. The SHREC 2021 street-scene paper was [retracted](https://doi.org/10.1016/j.cag.2024.104127) because testing ran on training data.
- Two datasets from one city may share streets. Compare their coordinates before calling the result "cross-dataset".
- If the city and the sensor both change, you have measured their joint effect. Say so.

## 3. Climb the baseline ladder

Run the cheap rungs first. If a method cannot clear one, stop and find out why.

| Rung | 2D | 2.5D and 3D | 4D |
|---|---|---|---|
| Trivial | Predict "no change" | Predict "no change"; score by point density | Predict "no change" |
| Simple | Image difference | Height difference; C2C | First against last date |
| Established | U-Net on the stacked pair | M3C2 with its detection limit | M3C2 series, BFAST or CCDC |
| No labels | AnyChange or an open-vocabulary pipeline | Optimal transport, DC3DCD, MUCD | 4D objects-by-change |
| Supervised | A current model, retrained by you | Siamese KPConv, PGN3DCD | A model for your sensor |

Include both height difference and C2C in 3D work. One fixes the horizontal position and the other searches freely, so they can fail in different places.

## 4. Rule out the boring explanations

| Control | Question it answers | How |
|---|---|---|
| **No change** | Does it raise alarms when nothing happened? | Compare two surveys of an unchanged site. Failing that, split one survey in two, and say it is only a proxy |
| **Known disturbance** | Which nuisance breaks it? | Apply a known shift, thinning or gap; plot false alarms against strength |
| **Same operating point** | Is it better, or only stricter? | Move the baseline's threshold until false-alarm rates match, then compare recall and IoU |
| **Trivial cue** | Is it only separating ground from buildings, or vegetation from the rest? | Remove the cue with a label-free filter and test again |
| **Random choice** | If the method selects regions or branches, does the selection matter? | Select the same proportion at random, many times |
| **Both directions** | Does it find additions but miss removals? | Report each date separately; never only the mean |

If a control uses ground truth, call it a diagnostic and keep it out of the method.

## 5. Report metrics that can be read

- **Per class.** Give IoU for the change classes. Overall accuracy looks high whenever change is rare.
- **Prevalence.** State the share of changed samples beside every average precision; without it, AP cannot be compared.
- **A fixed point.** Add the false-alarm rate at a stated recall, such as 80%.
- **Threshold source.** Say where the threshold came from. Never choose it on the test set.
- **Coverage.** If a method may answer "not enough evidence", report how often it does, the error on what remains, and the result at full coverage. The third label is not new: [Xu 2015](https://doi.org/10.3390/rs71215867) used "unknown" for buildings with missing data.
- **Cost.** Time, memory and hardware, including anything computed only to make a selection.

## 6. Count the right samples

- The independent unit is a scene, tile or site. Millions of points from one street are not millions of samples.
- With few independent scenes, list the result for each one instead of testing significance.
- Repeat training with several seeds and give the spread. In [Corley 2024](https://arxiv.org/abs/2402.06994), the F1 of BIT had a standard deviation of 2.7 points over 10 seeds.
- Say how many variants you tried. Confirm the winner on data that played no part in choosing it.

## 7. Name the supervision honestly

| Term | Meaning |
|---|---|
| Training-free | No parameter is updated for this task. Name any frozen pretrained model |
| Self-supervised or unsupervised | Parameters are trained, without change labels |
| Weakly supervised | Trained with partial or indirect change labels |
| Supervised | Trained with change labels |

Papers disagree on these words. DC3DCD's authors call it unsupervised because a person only names the final clusters, while [MUCD](https://doi.org/10.1609/aaai.v39i8.32918) lists it as weakly supervised. Describe what labels were used, at which stage, and let readers judge. Choosing a threshold with labels counts as using labels.

## Checklist

```markdown
### Before running
- [ ] Claim, with the observation that would make me drop it
- [ ] Dataset name, version, licence and split file
- [ ] Split is by place; duplicates and overlap checked
- [ ] Baselines chosen, including the simplest one
- [ ] Metric, threshold rule and number of seeds fixed

### Controls
- [ ] No change
- [ ] Known disturbance
- [ ] Same operating point
- [ ] Trivial cue removed
- [ ] Random choice (if the method selects)
- [ ] Both directions

### In the paper
- [ ] Change prevalence and per-class IoU
- [ ] Results per scene, with seed spread
- [ ] At least one dataset not used for training or tuning
- [ ] Coverage, if the method can abstain
- [ ] Labels used, at every stage
- [ ] Number of variants tried
- [ ] Failure cases
- [ ] Code, split files and one command that reproduces a main number
```
