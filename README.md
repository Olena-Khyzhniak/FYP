# AI Q-Migrate

**AI-Driven Workload Analysis and Intelligent Resource Recommendation: an Explainable AI application for classical, IBM Z and hybrid quantum-classical computing**

| | |
|---|---|
| **Student** | Olena Khyzhniak (20106012) |
| **Supervisor** | John Rellis |
| **Programme** | BSc (Honours) in Applied Computing (Cloud Computing Stream) |
| **Institution** | South East Technological University (SETU), Waterford, Ireland |
| **Status** | Implementation is in progress. |

---

## What is AI Q-Migrate?

Organisations often run workloads with very different resource demands on the same general-purpose infrastructure, without a systematic check of which computing platform suits each workload best. AI Q-Migrate is an application that will help to answer this question.

It runs workloads on a Kubernetes cluster, collects real-time metrics with Prometheus and Grafana, and sends those metrics to IBM Granite (through IBM watsonx.ai). Granite classifies each workload and recommends a platform:

- **Classical** computing,
- **IBM Z** (transaction-intensive, I/O-heavy workloads),
- **Hybrid quantum-classical** computing (computationally complex, quantum-amenable problems).

Every recommendation comes with a natural-language explanation of which metrics influenced it, so the user sees not only what is recommended but why.

The approach is **prompt based**. No model is trained: Granite receives a structured prompt containing runtime metrics, workload characteristics and classification criteria derived from the research in the project report.

**Target users:** DevOps engineers, cloud architects and infrastructure specialists who manage Kubernetes-based workloads.

---

## Research question

> Can IBM Granite, accessed through watsonx.ai, accurately classify Kubernetes workloads using real-time Prometheus metrics and generate consistent, explainable platform recommendations across classical, IBM Z, and hybrid quantum-classical environments?

**Hypothesis:** an LLM given structured, standardised workload metrics can identify workload characteristics and produce platform recommendations that are consistent with established workload classification criteria.

---

## Architecture

AI Q-Migrate is organised in three layers, so that each can be changed independently:

1. **Monitoring layer:** Prometheus and Grafana.
2. **Analysis layer:** the Q-Migrate analysis service, which reads the metrics, builds the prompt and calls IBM Granite through watsonx.ai.
3. **Presentation layer:** a React web interface where the user selects a workload and views the classification, the recommendation and the explanation.

The cluster is a two-node MicroK8s cluster on AWS (two Amazon EC2 t3.large instances, 2 vCPU and 8 GiB of memory each).

| Node | Runs |
|---|---|
| Master node (`cicd-master`) | Kubernetes control plane, Prometheus and Grafana, the Q-Migrate analysis service, the Q-Migrate web interface |
| Worker node (`cicd-worker`) | The three workloads, each as a separate Deployment |

Only the user, Route 53 and IBM watsonx.ai are outside the cluster. Monitoring runs on the master node so that it does not compete with the workloads being measured.

### Workloads

| Workload | Type | Expected classification |
|---|---|---|
| React web application | Stateless, request-response | Classical |
| PostgreSQL with pgbench | Transaction-intensive, I/O-heavy | IBM Z class |
| Quantum Route (QAOA on the Qiskit Aer simulator) | Hybrid quantum-classical | Hybrid quantum-classical |

Direct IBM Z hardware and a real QPU are not available for this project. PostgreSQL stands for the IBM Z workload class, and Quantum Route runs on a classical simulator, so it represents the hybrid class rather than genuine quantum execution. Quantum Route is based on the open-source project by Tamizharasan (2026).

---

## Methodology

The project follows a constructive, experimental and quantitative approach. For each workload:

1. Deploy the workload and record the initial resource consumption.
2. Run it under a defined load profile and collect metrics from Prometheus.
3. Send the metrics and workload characteristics to Granite.
4. Record the recommended platform and the explanation.
5. Repeat each run three times and compare the results.

Three experiments are planned: a baseline run, a variable-load run, and an AI classification run.

**Evaluation criteria:** classification accuracy, consistency, explainability, relevance, and response time.

**Main risks:** cluster capacity, the CPU-heavy Qiskit simulation, the consistency of LLM output, and generalisation beyond the tested workloads. The results are framed as a proof of concept, not as a universal benchmark.

---

## Technologies

| Area | Technology |
|---|---|
| Orchestration | MicroK8s (two nodes) |
| Cloud | AWS EC2, Amazon ECR, Route 53 |
| Ingress and TLS | ingress-nginx, cert-manager |
| Packaging | Docker, Helm |
| Monitoring | Prometheus, Grafana (kube-prometheus-stack) |
| Service mesh | Istio (minimal profile, sidecar injection in the `demo-app` namespace) |
| CI/CD | GitHub, GitHub Actions |
| AI | IBM watsonx.ai, IBM Granite |
| Quantum | Qiskit, Aer simulator, QAOA (Quantum Route) |
| Workloads | React (served by Nginx), PostgreSQL, pgbench |

PostgreSQL will be deployed with a Helm chart based on the official PostgreSQL image, because Bitnami now publishes its versioned images only in an archive repository that is no longer maintained.

---


### Foundation already in place (term project)

The cloud foundation was built in the term project https://github.com/Olena-Khyzhniak/CI-CD and will be reused and extended:

- a two-node MicroK8s cluster on AWS EC2 (`cicd-master` and `cicd-worker`);
- a React application served by Nginx, available at https://olenaonline.eu through Route 53 and an NGINX ingress controller, with HTTPS certificates managed by cert-manager;
- a CI/CD pipeline with GitHub Actions: a pushed tag starting with `v` builds the Docker image, pushes it to Amazon ECR and deploys it to the cluster with a rolling update;
- a Horizontal Pod Autoscaler (2 to 6 replicas), a ConfigMap and a Secret;
- Istio (minimal profile) with sidecar injection in the `demo-app` namespace; strict mutual TLS is not enforced yet and is a planned hardening step;
- kube-prometheus-stack, with Grafana at https://grafana.olenaonline.eu.

Prometheus and Grafana are installed. Configuring them for the new workloads is planned.

---

## Repository layout

| Path | Content |
|---|---|
| `app/`, `Dockerfile` | The React application and its container image |
| `k8s/` | Kubernetes manifests |
| `monitoring/` | Prometheus and Grafana configuration (Helm values) |
| `scripts/` | Cluster and node setup scripts |
| `.github/workflows/ci-cd.yaml` | CI/CD pipeline (runs on tags that start with `v`) |
| `docs/CI-CD-README.md` | README of the original CI-CD repository, kept for reference |

The history of the original CI-CD repository has been merged into this repository.

---

## Development approach

- **Agile:** an adapted Scrum approach for a solo project, with the supervisor in a hybrid Scrum Master and Product Owner role. Work is tracked on a Kanban-style [GitHub Projects board](https://github.com/users/Olena-Khyzhniak/projects/2/views/2).
- **Issues as documentation:** research findings, design decisions and infrastructure diagnoses are recorded in GitHub Issues. For example, issues #19 and #21 document how cross-node pod networking on AWS was diagnosed and fixed.
- **Infrastructure as Code:** deployment configuration is stored in this repository, so that the environment can be rebuilt consistently.
- **Human in the loop:** AI-generated suggestions are treated as starting points and are tested against the real system before they are accepted.

---

## Acknowledgement of AI use

Generative AI tools, including IBM Bob and OpenAI ChatGPT, were used to support research, drafting and refinement of content, in accordance with SETU's Academic Integrity Policy. All final decisions, analysis and conclusions are the author's own.

---

## Documentation

The full project report (Semester 1) contains the literature overview, the scope decisions, the classification metrics, the methodology, the risk analysis and the references. All technical terms are defined in the report.
