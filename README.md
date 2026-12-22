<div align="center">
  <img src="./control-plane.svg" alt="kubectl describe engineer naveen-gopalakrishna-patil" width="100%" />
</div>

<h2 align="center">Naveen Gopalakrishna Patil</h2>

<p align="center">
  <strong>Software Engineer · Cloud-Native &amp; Backend Engineering · AI/ML · Open Source</strong><br />
  <sub>B.E. CSE (AI &amp; ML), Ramaiah Institute of Technology, Bengaluru · 7th Semester · 9.53 CGPA</sub>
</p>

<p align="center">
  <a href="https://github.com/NaveenGP2005"><img src="https://img.shields.io/badge/GitHub-NaveenGP2005-181717?style=flat-square&logo=github" alt="GitHub"/></a>
  <a href="https://github.com/NaveenGP2005/codeforces-submissions"><img src="https://img.shields.io/badge/Codeforces-Specialist%20(1471)-03A89E?style=flat-square&logo=codeforces&logoColor=white" alt="Codeforces"/></a>
  <a href="https://www.linkedin.com/in/naveengpatil/"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"/></a>
  <a href="mailto:naveengpatil26@gmail.com"><img src="https://img.shields.io/badge/Email-Say%20Hi-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email"/></a>
</p>

---

### What I Actually Do (Minus the Buzzword Soup)

I like opening the hood of systems until the "magic" stops being magic. Most of my time goes into the messy seams between layers—where Kubernetes pods OOMKill, Kafka consumers hit poison pills, OpenAI streaming responses drop their last chunk on EOF, or a reporting window forgets Daylight Saving Time exists.

I don't fit cleanly into a single box: I build cloud-native infrastructure, backend services, data pipelines, and applied AI systems—and I care just as much about **regression tests, guardrails, and failure modes** as the happy path.

<details>
<summary><strong>Choose your fast-track tour (Recruiter · Engineer · Chaos Mode)</strong></summary>
<br />

- **Recruiter (15-second scan):** 4 verified merged open-source PRs across 2 external repos · built a local `kind` + Kafka + Argo CD self-healing platform (`KubePulse`), an AWS EKS Terraform + CI/CD platform (`VProfile`), and a Snowflake/dbt/LangGraph financial lakehouse (`Aegis`) · Unisys Innovation Program 2026 1st Runner-Up (₹2,00,000) · Codeforces Specialist (1471) · 9.53 CGPA.
- **Staff / Backend Engineer:** Skip straight to [Open-Source Receipts](#-open-source-contributions-4-merged-prs) and [KubePulse](#1-kubepulse--kafka-backed-kubernetes-incident-correlator--gitops-auto-remediator). Yes, the Kafka topics are co-partitioned with TLS + SCRAM-SHA-512 + DLQ isolation, and no, the LLM is not allowed to touch `kubectl`.
- **Fellow Overthinker:** Check out PR `#221`, where finishing streaming choice `1` could accidentally clobber choice `10`. You will appreciate the pain.

</details>

---

### Engineering Focus

| Dimension | What I Build & Care About |
| :--- | :--- |
| **Cloud-Native & Distributed Systems** | Infrastructure as Code, Kubernetes orchestration & troubleshooting, event-driven pipelines (Kafka), observability, and GitOps workflows with deterministic safety rails. |
| **Backend & Software Engineering** | Multi-tier APIs and services, debugging unfamiliar codebases, handling subtle edge cases (streaming, timezones, auth), and writing regression suites that stick. |
| **Data & Applied AI Engineering** | Medallion lakehouses, distributed batch transforms, and practical agentic RAG workflows anchored in structured SQL rather than disconnected toy chatbots. |
| **Open-Source Engineering** | Reading maintainer conventions, designing cross-provider abstractions, iterating through heavy review cycles, and shipping tested fixes upstream. |

---

### Selected Engineering Projects

#### 1. [KubePulse](https://github.com/NaveenGP2005/KubePulse) — Kafka-Backed Kubernetes Incident Correlator & GitOps Auto-Remediator
*Local Kubernetes (`kind`) · Apache Kafka (KRaft, Strimzi, Avro, Schema Registry) · Fluent Bit · Prometheus & Alertmanager · Grafana · Argo CD · Python · Groq / OpenAI-compatible LLMs · Helm · Trivy · kubeconform*

> **The premise:** Letting an LLM run `kubectl patch` directly on a cluster is how you turn a single OOMKill into a résumé-generating event. KubePulse fixes that.

- **Architecture:** Captures real cluster failures in a local `kind` cluster across three live telemetry streams—Kubernetes events, Fluent Bit error logs, and Alertmanager alerts—funneled into co-partitioned Kafka topics (with TLS, SCRAM-SHA-512, least-privilege ACLs, compacted state recovery, and Dead Letter Queues).
- **Safe Automation:** Deduplicates noisy alerts into structured Avro incidents, runs pre-LLM duplicate-remediation checks, passes LLM root-cause proposals through **five deterministic guardrails**, and opens a **GitHub Pull Request** that **Argo CD** reconciles on merge.
- **Verified locally:** Demonstrated end-to-end recovery on an actual `OOMKilled` workload (zero restarts on repeat memory allocation post-merge) plus **6 automated GameDay scenarios** covering Kafka TLS/ACLs, schema compatibility, partition assignment, poison-pill DLQ isolation, broker failure recovery, and Argo CD self-healing.

---

#### 2. VProfile Cloud-Native GitOps Platform — [Infrastructure (`GitOps-iac`)](https://github.com/NaveenGP2005/GitOps-iac) + [App & CI/CD (`GitOps-action-SrcCode`)](https://github.com/NaveenGP2005/GitOps-action-SrcCode)
*AWS (VPC, EKS, ECR, S3, IAM) · Terraform · GitHub Actions · Docker · Kubernetes · Helm 3 · Java 11 (Spring MVC / Security) · Tomcat · MySQL · Memcached · RabbitMQ · Nginx Ingress · SonarQube Cloud · Ansible*

> **Two repos, one system:** An Infrastructure-as-Code and automated delivery workflow provisioning AWS infrastructure on one side and shipping a multi-tier Java stack into it on the other *(IaC & CI/CD project—not claiming a 24/7 running AWS bill)*.

- **Infrastructure (`GitOps-iac`):** Terraform + GitHub Actions workflow defining a 3-AZ AWS VPC (6 public/private subnets), managed Amazon EKS node groups, S3 remote state backend, automated `plan` on staging PRs, `apply` on `main`, and a deliberate single-NAT-Gateway design to keep cloud costs sane.
- **Application & Delivery (`GitOps-action-SrcCode`):** Multi-tier Java Spring MVC app backed by MySQL, Memcached, RabbitMQ, and Nginx Ingress. GitHub Actions runs Maven tests, Checkstyle, and SonarQube Cloud analysis → builds multi-stage Docker images → pushes to ECR → refreshes dynamic EKS image-pull secrets → deploys via parameterized Helm charts with Kubernetes `InitContainers` checking service readiness.

---

#### 3. [Real-Time Stock Market Data Lakehouse & Aegis AI Analyst](https://github.com/NaveenGP2005/stockMarket-data-eng)
*Python · Finnhub API · AWS S3 · PySpark · Parquet · Snowflake · dbt · Power BI · LangGraph · ChromaDB · Ollama (`Gemma 2 2B`, `nomic-embed-text`) · Streamlit · Docker · Kubernetes*

> **Why it exists:** A data pipeline and an AI agent sharing one roof—so financial answers are backed by queried Gold-layer tables and news context instead of LLM vibes.

- **Data Lakehouse:** Ingests market feeds from Finnhub into raw AWS S3 JSON → cleans and applies static schemas in PySpark to partitioned Parquet → loads into Snowflake via external stages → transforms through **dbt Bronze / Silver / Gold** layers for KPIs, candlesticks, and volatility into Power BI.
- **Aegis AI Analyst (Local Agentic RAG):** LangGraph + Streamlit agent running locally with Ollama and ChromaDB. Detects intent and extracts tickers, routes across structured/unstructured/hybrid queries, generates SQL against Snowflake's Gold layer with **automated SQL error self-correction**, retrieves financial news embeddings, and synthesizes Markdown reports.

---

#### 4. [AR Library Book Finder](https://github.com/NaveenGP2005/ARVR-Indoor-Navigation-Book-Finder)
*Unity 3D · C# · AR Foundation · Google ARCore · Unity AI Navigation (NavMesh) · Android*

- Android augmented-reality indoor navigation app that anchors a virtual library floor plan onto a physical image marker and computes dynamic shortest-path guidance to the target book shelf using Unity NavMesh, complete with 3D destination markers and arrival detection.

---

### Open-Source Contributions (4 Merged PRs)

Jumping into unfamiliar repositories, untangling edge cases, and writing tests before maintainers have to ask is my favorite way to sharpen real-world engineering judgment.

| PR | Repository | Status | What I Built / Fixed |
| :--- | :--- | :---: | :--- |
| **[#122](https://github.com/runtimeconditions/extensions/pull/122)** | `runtimeconditions/extensions` | **MERGED** *(Dec 22, 2026)* | Authored the vendor-neutral `rc.object_storage 0.1.0` extension across S3-compatible storage, GCS, and Azure Blob (`read`, `write`, `delete`, `list`). Resolved architectural overlap with `aws.s3`, iterated through 36 review comments, and verified 300+ local tests across schema, emitter, registry, and Go suites. |
| **[#221](https://github.com/gaurjin/omna-plugin/pull/221)** | `gaurjin/omna-plugin` | **MERGED** *(Dec 21, 2026)* | Fixed OpenAI Chat Completions streaming dropping buffered tool-call arguments on `finish_reason`, `[DONE]`, and unexpected EOF; fixed choice-prefix collision (`choice 1` vs `choice 10`) while preserving secret-blocking. Added 10 regression + 2 integration tests (`2,338` full-suite passed). |
| **[#210](https://github.com/gaurjin/omna-plugin/pull/210)** | `gaurjin/omna-plugin` | **MERGED** *(Dec 19, 2026)* | Floored `N`-day reporting windows to local midnight with DST-transition handling and aligned `omna report --days` with `omna log --since`. Added 9 timezone/boundary regression tests (`2,220` full-suite passed). |
| **[#201](https://github.com/gaurjin/omna-plugin/pull/201)** | `gaurjin/omna-plugin` | **MERGED** *(Dec 16, 2026)* | Expanded test-only security regression coverage with 6 tests for poisoned-page tool-call secret restoration, mid-placeholder SSE splits across Anthropic/OpenAI, and cross-request secret isolation. |

---

### Core Stack

*Technologies grounded in my projects and contributions—not a checklist of everything I've ever `pip install`ed.*

| Layer | Tools & Technologies |
| :--- | :--- |
| **Languages** | `C++` · `Python` · `Java` · `JavaScript` · `SQL` · `C` |
| **Cloud, IaC & GitOps** | `AWS (EKS, ECR, S3, VPC, IAM)` · `Docker` · `Kubernetes` · `Terraform` · `Helm` · `Argo CD` · `GitHub Actions` · `Jenkins` · `Ansible` · `Linux` |
| **Distributed & Observability** | `Apache Kafka (KRaft, Strimzi)` · `Avro` · `Schema Registry` · `Prometheus` · `Grafana` · `Fluent Bit` · `Alertmanager` |
| **Backend & Data** | `Spring MVC / Boot` · `Node.js / Express` · `MySQL` · `MongoDB` · `RabbitMQ` · `Memcached` · `PySpark` · `Snowflake` · `dbt` · `Power BI` |
| **AI & ML** | `PyTorch` · `TensorFlow` · `Scikit-learn` · `OpenCV` · `YOLO` · `LangGraph` · `ChromaDB` · `Ollama` · `RAG` |

---

### Competitive Programming & Algorithmic Practice

*Note: My submission repositories below are automated coding logs, not software portfolio projects—kept public as proof of consistent problem-solving mileage.*

- **Preferred Language:** `C++` *(if a solution is going to TLE, it should at least TLE efficiently)*
- **Codeforces:** **Specialist** · Peak Rating **1471** · [`codeforces-submissions`](https://github.com/NaveenGP2005/codeforces-submissions) *(545 commits)*
- **Interview Prep:** **~300 LeetCode** solved · **NeetCode 150** completed · [`neetcode-submissions-u7hlqt6v`](https://github.com/NaveenGP2005/neetcode-submissions-u7hlqt6v)

---

### Achievements & Technical Community

- **Unisys Innovation Program 2026:** **1st Runner-Up** (*ResoScan* · ₹2,00,000 prize)
- **Smart India Hackathon:** Semi-finalist / College-level Top-7 team
- **Research:** Accepted paper presentation on an evaluation pipeline comparing generated vs. target image attributes
- **Full-Circle Plot Twist:** Invited back to serve as a **hackathon judge** after competing in hackathons
- **Leadership:** Founding Core Member, **AWS Cloud Club RIT** (`@AWSCC-RIT`) · Secretary, **IEEE Xtreme** · Executive Committee Member, **IEEE CIS**

---

### Currently Digging Deeper Into

```yaml
learning_queue:
  internals: ["Linux & OS fundamentals", "Docker/container internals", "Kubernetes architecture & debugging"]
  distributed: ["Apache Kafka internals", "event-driven failure modes", "Prometheus & Grafana observability"]
  delivery: ["production-oriented CI/CD", "Terraform & AWS networking", "Helm chart engineering"]
  philosophy: "understand why the abstraction leaks before trusting it"
