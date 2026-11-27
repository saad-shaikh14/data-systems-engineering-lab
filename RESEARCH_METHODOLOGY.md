# Research methodology

1. Formulate a specific engineering question. Explain why it matters and what existing research establishes.
2. Define a testable hypothesis, meaningful baselines, workload and controls. Choose metrics and correctness checks before collecting measurements.
3. Record environment, exact software versions, configuration, dataset provenance and rights, seeds, hardware and resource limits. Separate synthetic data from observed production data.
4. Execute the defined workload and record actual raw evidence, including failed and anomalous runs. Document warm-up, caching, concurrency and number of independent trials where relevant.
5. Recompute statistics and charts from raw evidence. Explain variability, practical effect size, confounders and limitations. Never extrapolate beyond the available evidence without identifying the inference.
6. Verify source links, claims, data rights, correctness, reproducibility and confidentiality before release. Preserve negative findings.
7. Release a versioned package with instructions and a catalogue entry. Correct material errors transparently.

External technical analysis can use published evidence without claiming an original benchmark. Architecture diagrams distinguish documented components from illustrative designs. Security-related research must use authorised, controlled environments.
