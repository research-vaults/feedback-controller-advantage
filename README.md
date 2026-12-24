# Do Repeated LLM Decisions Improve CRISPR Hit Discovery?

**Feedback helped the LLM, but an informed numerical rule recovered more recorded hits on average.** The two comparisons answer different questions. The first measures the value of seeing feedback. The second asks whether the LLM adds value when both alternatives see the same feedback.

| Comparison | Mean difference in recorded hits per 640 tests | 98.33% interval |
| --- | ---: | ---: |
| LLM with correct feedback minus the same LLM with feedback withheld | +18.18 | +16.49 to +19.84 |
| LLM minus the numerical rule, both with correct feedback | −9.98 | −11.40 to −8.61 |

The [saved estimates](reproduction_core/EXPECTED_RESULTS.json) cover 720 paired starts across six models and six readouts from **four sources**. The intervals describe variation within this fixed panel. Results varied by source and starting point. These retrospective comparisons establish neither prospective efficacy nor a universal ranking.

## Which version does this cover?

The **2 October 2026** release accompanies the **30 September 2026** manuscript. The 48-page paper circulated under the title above reports the same two headline estimates. This archive preserves the original evidence and its scope. It does not establish that every later revision, table or analysis is identical. The paper PDF is distributed separately.

## Verify and reproduce the saved results

From the repository root, run `python3 -B verify.py` to check file coverage and SHA-256 hashes using only the standard library. For the full saved-results check, use Python 3.11 or newer and the [pinned NumPy version](requirements.txt). Installation may need a network connection. The checks run offline on CPU without credentials or model calls. Allow about 1 GB of available memory for the trace audit.

```bash
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python -m pip check
.venv/bin/python verify.py
.venv/bin/python reproduce_all.py
```

The [runner](reproduce_all.py) lists and executes all ten checks in isolated subprocesses, saves their console output under `outputs/`, and writes `outputs/RESULTS.json` with exit codes and runtimes. A failed assertion or nonzero exit stops the run. It never launches paid generation. Re-running replaces only these disposable replay logs.

## Evidence and limits

- **Main comparison.** The [core analysis notes](reproduction_core/README.md) define the contrasts, averaging and uncertainty. The intervals above are adjusted for the three comparisons in the saved analysis. The comparison family was specified after the original outcomes were available.
- **Coverage.** The [confirmation notes](confirmation_reproduction/README.md) and [trace inventory](confirmation_reproduction/TRACE_MANIFEST.json) describe what can be checked against recorded calls. The trace archive covers selected confirmation panels only. It omits raw initialization calls and does not cover all historical campaigns.
- **Negative and incomplete findings.** The package retains unsuccessful comparisons and an unfinished follow-up covering 18 of 20 starts. The reported bounds do not turn that follow-up into a completed study.
- **What a passing check means.** It verifies agreement with saved records. It cannot independently validate the original labels, regenerate hosted responses or establish equal compute costs. The full Achilles feature matrix and normalized cache are excluded because redistribution rights remain unverified. Model weights are also excluded. No additional download is required once dependencies are installed.

## Attribution and reuse

The released observations draw on [BioDiscoveryAgent](https://github.com/snap-stanford/BioDiscoveryAgent). Its [MIT notice](licenses/BioDiscoveryAgent-MIT.txt) applies to the upstream material. The supplied protocols identify the original publications.

For BioGRID ORCS screen 1107, cite [Shifrut et al., Cell (2018)](https://doi.org/10.1016/j.cell.2018.10.024) and [Stark et al., Nucleic Acids Research (2006)](https://doi.org/10.1093/nar/gkj109). The [BioGRID notice](licenses/BIOGRID.txt) and applicable third-party terms remain in effect.

This repository grants no blanket license for original project code or model-generated content. Public access does not waive rights. The repository makes no claim of reviewer anonymity.
