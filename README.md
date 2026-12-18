# ![Spicy Shark](./spicy-shark.png)

We build and operate AI systems from bare metal to applications. We run GPU clusters and Kubernetes, automate releases and build data pipelines, search engines and web applications.

[300+ merged pull requests across 100+ upstream repositories](https://spicyshark.co/open-source/) · [Research](#research) · [Consulting](https://spicyshark.co/upstream-fixes/) · [Contact](mailto:hello@spicyshark.co)

## Engineering results

- **320× faster network policy sync** in the [kube-router benchmark](https://github.com/cloudnativelabs/kube-router/pull/2192). Removing a repeated scan of firewall rules cut median sync time from 153 ms to 0.48 ms with 80 pods and 1 MiB of rules.
- **Under two minutes to restore multiple PostgreSQL backups** in an isolated drill. An earlier attempt exposed a missing extension, so we corrected the recovery image and added per-database checks. The timing excludes live service cutover.
- **1M+ searchable job listings** on [Bojy](https://bojy.org/). The platform brings listings from employer career pages into a single catalog and ranks them against a candidate’s profile.

## Security contributions

- **[SGLang](https://github.com/sgl-project/sglang/security/advisories/GHSA-f4vj-wx52-xw47) · Critical, CVSS 9.8.** We were one of several independent reporters of an unsafe `torch.load` fallback that let a crafted checkpoint run code (CVE-2026-15976). The fix shipped in 0.5.23, and the advisory credits us as a **reporter**.
- **[LMCache](https://github.com/LMCache/LMCache/security/advisories/GHSA-hhqh-8jpj-27rf) · Critical, CVSS 9.8.** We independently reported the same issue as another researcher and received **finder** credit. The fix shipped in 0.5.8.
- **[urllib3](https://github.com/urllib3/urllib3/security/advisories/GHSA-8qhf-47q9-4g2j) · High, CVSS 8.2.** We contributed the [fix for CVE-2026-141413](https://github.com/urllib3/urllib3/pull/5315), released in 2.8.1. The advisory credits us as the **remediation developer**.

Our [public disclosure log](https://spicyshark.co/security/) also covers reports involving Kubeflow Hub, Infinity and MLServer.

## Research

### [Collisions in Ordered-Factorization Profiles](https://github.com/spicysharkco/ordered-factorization-profiles) · Number theory preprint

**Can you recover a number’s prime exponents by counting the ways to factor it?** The full sequence of counts determines the exponents. We study how much information survives when you keep only the first few counts.

[![Each bar represents one exponent. Both lists have 17 entries and sum to 790, the first weight at which five counts can coincide for different patterns of equal length and weight.](./depth-five.svg)](https://github.com/spicysharkco/ordered-factorization-profiles#the-790-example)

Each bar is one exponent. The two patterns share no exponent, yet their first five counts agree, including a **76-digit** fifth count. Both patterns sum to **790**. Our [Python verifier](https://github.com/spicysharkco/ordered-factorization-profiles#verify-the-finite-results) checks that this is the smallest possible total for such a match between distinct patterns of equal length and weight.

[Abstract and background](https://github.com/spicysharkco/ordered-factorization-profiles#abstract) · [Read the paper](https://github.com/spicysharkco/ordered-factorization-profiles/blob/main/paper.pdf) · [Check the example](https://github.com/spicysharkco/ordered-factorization-profiles#the-790-example) · [Code and certificates](https://github.com/spicysharkco/ordered-factorization-profiles/releases/tag/v1.6)

### Applied research

We compare [model quantization strategies](https://spicyshark.co/research/) at a fixed file size and study synthetic training data with a [20,000-image vision benchmark](https://github.com/spicysharkco/chess-sim2real-benchmark).

## Selected contributions

### AI infrastructure and inference

- **[Hugging Face TEI](https://github.com/huggingface/text-embeddings-inference/pull/952)** — Added backpressure so a full queue no longer crashes the embedding server. In our [CPU load test](https://spicyshark.co/2026/11/16/text-embeddings-inference-health-checks-full-backend-queue.html), the original process exited within 11 seconds. The patched server completed the 75-second run.
- **[KAI Scheduler](https://github.com/kai-scheduler/KAI-Scheduler/pull/2439)** — Fixed a naming collision that hid GPU demand. In the regression test, the scheduler requested all three GPUs the workloads needed, up from one.
- **[llm-d](https://github.com/llm-d/llm-d-router/pull/3476)** — Corrected a [block-size mismatch](https://spicyshark.co/2026/11/23/llm-d-router-autotuned-lru-router-blocks.html) that could make the router overestimate GPU cache capacity by 4×.
- **[AIBrix](https://github.com/vllm-project/aibrix/pull/3126)** — Made fresh and cached downloads of a Hugging Face LoRA adapter resolve to the same directory.
- **[Ray Serve](https://github.com/ray-project/ray/pull/67117)** — Stopped Python from recursively inspecting deployment handles. In the reported case, attribute lookups fell from 2,001 to 2.
- **[llmfit](https://github.com/AlexsJones/llmfit/pull/1169)** — Fixed context window estimates for mixture-of-experts models by counting only the experts resident on the GPU.

### Kubernetes and networking

- **[k3s](https://github.com/k3s-io/k3s/pull/14811)** — Fixed a data race and a goroutine leak when both directions of a proxy connection failed together.
- **[Linkerd](https://github.com/linkerd/linkerd2/pull/15734)** — Made new pods respect the namespace setting for native sidecars.
- **[Cluster API](https://github.com/kubernetes-sigs/cluster-api/pull/14375)** — Stopped comparing the running kubelet version with an empty target when a machine had no version set.
- **[Flannel](https://github.com/flannel-io/flannel/pull/2610)** — Restored route updates when only one address changed on a dual-stack node.
- **[MetalLB](https://github.com/metallb/metallb/pull/3161)** — Stopped a load balancer from repeatedly adding and dropping a second IP address.
- **[ExternalDNS](https://github.com/kubernetes-sigs/external-dns/pull/6805)** — Avoided serializing and encrypting entire TXT records when only their names were needed.

### Storage, databases and observability

- **[Litestream](https://github.com/benbjohnson/litestream/pull/1576)** — Fixed WebDAV restores that selected SQLite backups by upload time instead of the timestamp in the backup.
- **[MinIO Go SDK](https://github.com/minio/minio-go/pull/2334)** — Made streaming uploads fail consistently when the input exceeds its declared size.
- **[Kine](https://github.com/k3s-io/kine/pull/800)** — Made compaction retry in a fresh transaction after a MariaDB write conflict.
- **[Redis Python client](https://github.com/redis/redis-py/pull/4439)** — Broke a reference cycle that retained an earlier connection error after cluster startup succeeded.
- **[Psycopg](https://github.com/psycopg/psycopg/pull/1446)** — Preserved microsecond precision when Python reads long PostgreSQL intervals.
- **[SQL Exporter](https://github.com/burningalchemist/sql_exporter/pull/1120)** — Kept the last working configuration intact when a reload failed.

<details>
<summary><strong>Data engineering and orchestration</strong> · Apache Arrow, Iceberg, Prefect, Flyte, Feast and NATS</summary>

- **[Apache Arrow](https://github.com/apache/arrow-rs/pull/11628)** — Changed the Rust CSV reader to return an error when a dictionary column runs out of keys, avoiding a panic.
- **[Apache Iceberg](https://github.com/apache/iceberg-rust/pull/3476)** — Aligned the Rust reader with Java so it accepts valid floating-point partition values in JSON.
- **[Prefect](https://github.com/PrefectHQ/prefect/pull/23456)** — Fixed transfers that copied only the first ten global concurrency limits.
- **[Flyte](https://github.com/flyteorg/flyte/pull/8204)** — Refreshed expired cache entries after a task reran so later runs could reuse the result.
- **[Feast](https://github.com/feast-dev/feast/pull/7042)** — Fixed failures when planning or applying changes to batch feature views with transformations.
- **[NATS Python client](https://github.com/nats-io/nats.py/pull/1072)** — Closed sockets left open by failed connection and reconnection attempts.

</details>

<details>
<summary><strong>ML training, perception and media</strong> · Kubeflow, ONNX, OpenCV, Point Cloud Library and MediaMTX</summary>

- **[Kubeflow Trainer](https://github.com/kubeflow/trainer/pull/4255)** — Made TorchTune validation account for node counts inherited from a training runtime.
- **[ONNX](https://github.com/onnx/onnx/pull/8629)** — Corrected the reference evaluator’s result for a Shape operation whose end index falls before the first dimension.
- **[OpenCV](https://github.com/opencv/opencv/pull/30316)** — Fixed a bounds error in stereo depth validation and added four regression cases.
- **[Point Cloud Library](https://github.com/PointCloudLibrary/pcl/pull/6492)** — Added range checks for voxel indices to prevent distant points from collapsing into the same cell.
- **[MediaMTX](https://github.com/bluenviron/mediamtx/pull/6394)** — Restored HLS playback for MPEG-TS streams carrying multiple audio tracks.

</details>

<details>
<summary><strong>Developer tools and coding agents</strong> · Docker Agent, oh-my-codex and oh-my-claudecode</summary>

- **[Docker Agent](https://github.com/docker/docker-agent/pull/4646)** — Made retrieval strategies honor integer result limits in YAML instead of silently returning the default five results.
- **[oh-my-codex](https://github.com/Yeachan-Heo/oh-my-codex/pull/3791)** — Cached the Git branch label so the status display can refresh without invoking Git every second.
- **[oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode/pull/4373)** — Restricted two file-context hooks to relevant tools, avoiding unnecessary Node.js processes on unrelated calls.

</details>

[Browse all merged contributions](https://spicyshark.co/open-source/)

## Inside our platform

Our platform supports dozens of projects, **100+ GitOps applications** and **300+ running Kubernetes pods**. We’ve observed **200+ open coding-agent terminals** including idle sessions.

- **Workload isolation.** We limit concurrent builds and isolate changes in Git worktrees. We traced [1.1 TB of daily SSD writes](https://spicyshark.co/2026/10/14/agents-on-shared-machines.html) to temporary test databases and moved the workload to RAM.
- **Systems and applications.** We use Go for cloud infrastructure, Rust for [developer tools](https://github.com/spicysharkco/sharkline), Python and PostgreSQL for data pipelines, and TypeScript for web applications.
- **Delivery and security.** Our infrastructure repository includes 300+ audit tools and 200+ runbook files. We check permissions and configuration, stage rollouts through Argo CD and test recovery from offsite backups.

## Engineering practice

We publish test conditions, limitations and review history. On [kube-router](https://github.com/cloudnativelabs/kube-router/pull/2192#discussion_r4243179642), a coding assistant helped profile the problem and wrote the patch, tests and benchmark under human direction and review.

[Engineering articles](https://spicyshark.co/blog/)
