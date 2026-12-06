# Security Policy

## Supported scope

This repository is an experimental, observe-only Kubernetes operator. It is not a production monitoring guarantee or an automated remediation system. Security reports are welcome for the current default branch.

## Reporting a vulnerability

Please do not publish exploitable details, credentials, cluster identifiers or customer data in a public issue. Use GitHub's private vulnerability reporting feature for this repository if it is enabled. Otherwise, contact the repository maintainer through the email address on the GitHub profile and include a concise description, affected path or component, impact and safe reproduction steps.

Do not include live kubeconfigs, cloud credentials, tokens, private keys or real customer telemetry.

## Security boundaries

- The operator is intended to observe metrics and emit Kubernetes Warning Events only.
- Review service-account permissions, namespace scope and the Helm chart before installation.
- Treat Prometheus responses and Kubernetes metadata as external input.
- Do not add node cordon, drain, workload mutation or other remediation behavior without a separate threat model, policy review and explicit opt-in.
- Test against disposable clusters and synthetic workloads.

## Disclosure

Please allow reasonable time for investigation and a fix before sharing vulnerability details publicly. This project has no formal security response SLA.
