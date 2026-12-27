# Sai Ram

**AI infrastructure and Kubernetes platform engineer**

I help teams serve AI models on Kubernetes, reduce GPU costs and test changes before they reach customers. I have 15 years in infrastructure and platform engineering, including work in regulated environments. I hold the CKA and CKS certifications.

On a consulting engagement, I designed a vLLM serving stack on Amazon EKS, with Karpenter for GPU capacity, Terraform for provisioning and ArgoCD for delivery. Moving eligible workloads to Spot GPUs with graceful interruption handling cut inference compute costs by about 40%.

[Email me](mailto:sai@vjsairam.com) about an inference cost assessment or an EKS upgrade. [View my portfolio](https://vjsairam.com).

## Engineering case studies

| Question | What I tested | Evidence |
| --- | --- | --- |
| [Can we switch off a spare GPU?](https://github.com/vjsairam/ai-inference-cost-optimization) | Under sustained load, KEDA requested a second replica in about 10 seconds. On an already provisioned GPU node, the replica took another 7 minutes 40 seconds to become ready. | [EKS benchmark](https://github.com/vjsairam/ai-inference-cost-optimization/tree/main/results/published/20260823T141339Z-8d3374c4-t5-autoscale) |
| [Which EKS upgrades should go first?](https://github.com/vjsairam/eks-upgrade-readiness-lab) | I modeled support costs and tested a Helm release on Kubernetes 1.34, 1.35 and 1.36. The app returned HTTP 200 with the wrong order. A response check caught the regression and verified recovery. | [Sample assessment](https://github.com/vjsairam/eks-upgrade-readiness-lab/blob/main/evidence/assessment.md) |
| [Did the renewed certificate reach clients?](https://github.com/vjsairam/crypto-agility-platform-lab) | After cert-manager renewed a certificate, NGINX still served the old one. I detected the mismatch over HTTPS and verified the replacement, rollback and recovery. | [Release history](https://github.com/vjsairam/crypto-agility-platform-lab/blob/main/evidence/report.md) |
| [Can a gateway introduce hybrid TLS safely?](https://github.com/vjsairam/kubernetes-hybrid-tls-migration-lab) | A TLS 1.3 canary, promotion and rollback passed 1,600 application requests. A separate control showed why hybrid-only clients need a compatible recovery endpoint. | [Compatibility matrix](https://github.com/vjsairam/kubernetes-hybrid-tls-migration-lab/blob/main/evidence/report.md) |

The inference benchmark ran on AWS. The upgrade, certificate and TLS rehearsals ran in disposable local Kubernetes clusters.

## How I compare inference options

I measure cost per correct task alongside latency, errors and data policy. In the [August 2026 comparison](https://github.com/vjsairam/ai-inference-cost-optimization/blob/main/docs/decision-brief.md), the result depended on the workload.

- **Classification.** The private 7B model scored 94.3% against 77.8% for the managed model. Neither reached the 95% premium quality threshold. The managed run had a 64-token output cap.
- **Structured extraction.** The managed model scored 99.9% against 40.7% for the private model.

For classification, the private model cost **$0.0000505 per correct answer** against **$0.00214** for the managed model. The GPU calculation covers the benchmark window. Keeping a GPU idle between requests changes the economics.

I also built [inferaudit](https://github.com/vjsairam/inferaudit), a read-only Go CLI and kubectl plugin that breaks down model startup time and flags deployment risks, and a [Terraform upgrade analyzer](https://github.com/vjsairam/terraform-mcp-analyzer) exposed as an MCP server.

## Open source

- [NVIDIA Kubernetes device plugin](https://github.com/NVIDIA/k8s-device-plugin/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged) · Helm chart publishing to GHCR and a chart repository check.
- [llm-d router](https://github.com/llm-d/llm-d-router/pull/3414) · End-to-end testing for a traffic-weighted model rollout using simulator pods.
- [KEDA](https://github.com/kedacore/keda/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged) · Removal of deprecated scaler settings and matching [documentation](https://github.com/kedacore/keda-docs/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged).
- [LLMKube](https://github.com/defilantech/LLMKube/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged) · Metal agent fixes, including a service pointing at a missing pod.
