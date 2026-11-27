# Reproducibility

A released experiment should provide:

- A stable experiment identifier and versioned source revision.
- Question, hypothesis, baselines, workload, controls and correctness criteria.
- Hardware or cloud environment, OS, dependency versions, settings and resource limits.
- Dataset source or deterministic generator, licence and random seeds.
- Commands to reproduce the experiment, expected outputs and prerequisites.
- Raw measurements, units, run identifiers, timestamps, failures and relevant logs; processed data and chart-generation code.
- Architecture diagrams, interpretation, uncertainty and limitations.
- Artifact hashes and an explanation of anything unavailable.

Readers should use the exact release commit when reproducing results. Shared cloud environments may vary; report such differences instead of treating measurements on unlike machines as equivalent. Do not run a workload on systems you do not have permission to use. Check any external service's costs and terms before reproducing.
