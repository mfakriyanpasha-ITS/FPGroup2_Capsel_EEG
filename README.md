# Evaluating EEG-Based Eye-State Classification for Microsleep Early Warning: A Temporal Leakage Audit

**Group 2 · Selected Topics in Data Science · Institut Teknologi Sepuluh Nopember**

[Executed notebook](EEG_Temporal_Leakage_Audit_Integrated.ipynb) · [Slide guide](SLIDE_GUIDE.md) · [Run summary](EXECUTION_SUMMARY.md) · [Offline auditor](auditor/USAGE.md)

A random forest classified open and closed eyes with **92.9% balanced accuracy** when individual samples were shuffled. The same model scored **48.1%** when we kept nearby observations away from the test blocks. A classifier using only the row number reached 99.8% on shuffled samples. The timing of this recording can explain surprisingly high scores without any EEG input.

![Balanced accuracy of three models on shuffled, purged and forward splits](figures/slides/slide17.png)

## What can the EEG recording tell us?

One participant provided 117 seconds of EEG and video-based eye labels. The video labels show 12 voluntary eye closures. Four complete closures lasted less than one second. The final closure was still in progress when the recording ended, 0.16 seconds after it began. The dataset contains no expert sleep annotations, driving task or response measurements.

| Question | Experiment | Result |
|---|---|---|
| How well do individual samples generalise over time? | All 14 channels, 200-tree random forest, five folds | 92.9% shuffled, 48.1% purged, 47.5% forward. All three scores are mean balanced accuracy. |
| Can forehead signals identify the current eye state? | Logistic regression on one-second AF3 and AF4 features, four later blocks | 69.8% pooled balanced accuracy. The model got 53 of 80 seconds right and misclassified 23 of 48 open seconds. |
| Can the same channels anticipate closure? | Separate model using a fully open second to predict any closure during the next second | One hit, six misses and eight false warnings in 40 eligible cases. Sensitivity was 14.3% and precision was 11.1%. |
| Can we assess a microsleep warning? | The outcome required for this test is absent | A new study would need independently labelled events and a separate set of drivers and sessions. |

![Seven eye-closure events and nine issued warnings](figures/slides/slide20.png)

Balanced accuracy averages recall for the two classes. The one-second analyses use different inputs, targets and test periods from the row-level comparison. We explored channel groups on the same test blocks. The forehead result needs confirmation in independent recordings. A next-second target provides no guaranteed warning time.

We used forward–reverse filtering for descriptive analyses. The row classifiers and the current-state and onset models in §5.2A use inputs without this filter. A separate offline sensitivity check in §5.2 uses filtered band power and a 300-tree random forest.

## Explore the evidence

- The [Integrated notebook](EEG_Temporal_Leakage_Audit_Integrated.ipynb) contains the analysis and all saved outputs. See §4 for signal features, §5.1 for split designs, §5.2A for current state and onset, and §§6–7 for limitations and next steps.
- The [slide guide](SLIDE_GUIDE.md) links each of the 25 slides to the relevant section, results or original chart. The [slide graphics](figures/slides/) are PNGs generated from their [source tables](outputs/tables/). The notebook regenerates them with [Matplotlib](tools/slide_charts.py).
- [Accuracy Auditor.html](Accuracy%20Auditor.html) runs locally after download. Tier 1 checks predictions in the browser. The Tier 2 results shown there are examples produced by the [Python module](auditor/temporal_leakage_auditor.py). See the [auditor guide](auditor/USAGE.md) for input formats and limitations.
- [Evidence manifest](outputs/evidence_manifest.json) records the data, environment, file hashes, measurements and registered checks. The [three source notebooks](sources/original_notebooks/) are archived as supplied for provenance. They predate the integrated analysis.

## Verify or reproduce

Extract the entire directory. Run the commands from the folder containing this README. The saved notebook can be read immediately. To check its results with Python 3.10 or newer, use the standard library checker.

```shell
python tools/check_consistency.py
```

For full execution, use a clean environment. The release was run with Python 3.14.5 on Windows 11. These PowerShell commands avoid changing your script execution policy.

```powershell
py -3.14 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe tools\run_fresh_kernel.py
.\.venv\Scripts\python.exe tools\check_consistency.py
```

On macOS or Linux, create the environment with `python3.14 -m venv .venv` and substitute `.venv/bin/python` for the Windows executable. The runner starts a fresh kernel, executes all code cells, regenerates tables and figures, and replaces the notebook only after the run passes. The analysis reads local data. The full run took about seven minutes on the test machine. Runtime and image encoding can vary across systems.

## Dataset and attribution

Oliver Roesler (2013), [EEG Eye State](https://doi.org/10.24432/C57G7J), UCI Machine Learning Repository, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The included [CSV](data/eeg-headset.csv) uses `1` for open and `2` for closed. The notebook maps them to `0` and `1`. Column `P` corresponds to P7. The original CSV is preserved. We interpolate four extreme rows in memory. The notebook lists the studies, manuals and reporting used for the introduction and interpretation.
