# Contributing

Thanks for taking an interest in Kubernetes Platform Intelligence.

## Before opening a change

- Read the [README](README.md), [architecture](docs/architecture.md), [verification notes](docs/evidence.md) and [security policy](SECURITY.md).
- Keep the operator observe-only.
- Do not add credentials, kubeconfigs, customer telemetry or production cluster identifiers.
- Keep claims and measurements reproducible; label planned work as planned.

## Local checks

From the repository root:

```bash
cd operator
pip install -r requirements.txt
python -m unittest discover -s tests -v
```

For Helm changes, run `helm lint charts/k8s-platform-intelligence` and render the chart with `helm template`. CI runs the repository's automated checks.

## Safety expectations

- Preserve observe-only behavior.
- Do not introduce node cordon, drain, workload mutation or automated remediation in this project.
- Treat Prometheus samples and Kubernetes metadata as external input.
- Keep service-account permissions scoped to the resources the operator needs.
- Add tests for missing, stale, noisy and malformed metric samples when changing prediction logic.

## Pull requests

Explain the problem, summarize the change, list tests run and note any operational or security implications. Include updated documentation when behavior or setup changes.
