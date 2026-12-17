# Sai Ram

**AI infrastructure engineer: vLLM and GPU serving on Kubernetes**

On a consulting engagement I designed a vLLM serving stack on AWS EKS. Moving eligible workloads to
Spot GPUs with graceful interruption handling cut inference compute cost by about 40%. I added
autoscaling and Prometheus monitoring. In a separate lab, I traced most of a replica's 7m40s
startup to pulling a 9.1 GB serving image.

**Work with me:** I start with one model service and measure response time, errors, idle GPU time
and compute cost. Then I test one change in staging, such as scaling down at quiet hours or moving
to Spot GPUs, and check that it can be rolled back. [Email me](mailto:sai@vjsairam.com) with the
model, what it runs on and what you want to improve.

## Measured work

### [AI inference cost optimization](https://github.com/vjsairam/ai-inference-cost-optimization)

Managed model API vs self-hosted vLLM on EKS vs a policy-routed hybrid, on the same frozen
task sets. Results from the August 2026 runs (costs are inference-service cost per correct
task, not full platform TCO):

- **Classification:** the private 7B model was more accurate (94.3% vs 77.8% correct) and about
  40 times cheaper per correct answer ($0.0000505 vs $0.00214). The managed run used a 64-token
  answer cap, and GPU cost covers only the benchmark request span.
- **Structured extraction:** the managed premium model won clearly on quality (99.9% vs 40.7%).
- **Hybrid routing** got 88.9% correct at $0.00071 per correct task across mixed quality tiers.
- **Failure drills:** a deleted vLLM pod recovered in 2m45s, and 150 of 150 requests hit by
  injected provider faults failed over with no client-visible errors.
- **Autoscaling with KEDA** on two pre-provisioned GPU nodes: scale decision about 10s after
  load arrived; the second replica was ready after a 7m40s pod-plus-model cold start. Node
  provisioning was not measured.

### [inferaudit](https://github.com/vjsairam/inferaudit)

A read-only Go CLI and kubectl plugin that reviews how models are served on a Kubernetes cluster.
It breaks down startup time from kubelet events and flags replica, probe, image-pinning and
access-control risks in an HTML report.

### [Terraform MCP analyzer](https://github.com/vjsairam/terraform-mcp-analyzer)

Terraform upgrade analysis exposed as an MCP server, written in Go.

## Open source

Selected merged contributions:

- [NVIDIA k8s-device-plugin](https://github.com/NVIDIA/k8s-device-plugin/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged):
  release Helm charts published to ghcr.io as OCI artifacts, and a fix to the chart repo check.
- [llm-d router](https://github.com/llm-d/llm-d-router/pull/3414): an end-to-end test for rolling out
  a new model version by traffic weight, using simulator pods.
- [LLMKube](https://github.com/defilantech/LLMKube/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged): two fixes
  for its Metal agent, one so services stop pointing at a pod that does not exist.
- [KEDA](https://github.com/kedacore/keda/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged): removal of
  deprecated scaler settings for the 2.22 release, with the matching
  [docs changes](https://github.com/kedacore/keda-docs/pulls?q=is%3Apr+author%3Avjsairam+is%3Amerged).

## What I work on

- Inference architecture: managed, private or hybrid, decided on cost per correct result
- GPU and Kubernetes model serving: vLLM on EKS, KServe, Karpenter, KEDA
- Reliability and failure testing for AI services
- AI FinOps: GPU utilisation, capacity planning, unit economics
- Platform engineering: AWS, Terraform, ArgoCD, observability, security

15 years in infrastructure and platform engineering, including regulated environments.
CKA and CKS certified.

**Contact:** [sai@vjsairam.com](mailto:sai@vjsairam.com) · [vjsairam.com](https://vjsairam.com)
