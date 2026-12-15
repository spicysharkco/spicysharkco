# ![Spicy Shark](./spicy-shark.png)

We build and operate AI systems from bare metal to applications. We run GPU clusters and Kubernetes, automate releases and build data pipelines, search engines and web applications.

[300+ merged pull requests across 100+ upstream repositories](https://spicyshark.co/open-source/) · [Research](https://spicyshark.co/research/) · [Consulting](https://spicyshark.co/upstream-fixes/) · [Contact](mailto:hello@spicyshark.co)

## Engineering results

- **320× faster network policy sync** in the [kube-router benchmark](https://github.com/cloudnativelabs/kube-router/pull/2192). Removing a repeated scan of firewall rules cut median sync time from 153 ms to 0.48 ms with 80 pods and 1 MiB of rules.
- **Under two minutes to restore multiple PostgreSQL backups** in an isolated drill. An earlier attempt exposed a missing extension, so we corrected the recovery image and added per-database checks. The timing excludes live service cutover.
- **1M+ searchable job listings** on [Bojy](https://bojy.org/). The platform brings listings from employer career pages into a single catalog and ranks them against a candidate’s profile.

## Inside our platform

Our platform supports dozens of projects, **100+ GitOps applications** and **300+ running Kubernetes pods**. We’ve observed **200+ open coding-agent terminals** including idle sessions.

- **Workload isolation.** We limit concurrent builds and isolate changes in Git worktrees. We traced [1.1 TB of daily SSD writes](https://spicyshark.co/2026/10/14/agents-on-shared-machines.html) to temporary test databases and moved the workload to RAM.
- **Systems and applications.** We use Go for cloud infrastructure, Rust for [developer tools](https://github.com/spicysharkco/sharkline), Python and PostgreSQL for data pipelines, and TypeScript for web applications. Our C++ work includes [OpenCV](https://github.com/opencv/opencv/pull/30316).
- **Delivery and security.** Our infrastructure repository includes 300+ audit tools and 200+ runbook files. We check permissions and configuration, stage rollouts through Argo CD and test recovery from offsite backups.

## Selected contributions

**[KAI Scheduler — GPU allocation](https://github.com/kai-scheduler/KAI-Scheduler/pull/2439)**<br>
We fixed a naming collision that hid GPU demand from the autoscaler. In the regression test, the scheduler requested all three GPUs required by the workloads. Before the patch, it requested one.

**[llm-d — inference routing](https://github.com/llm-d/llm-d-router/pull/3476)**<br>
We corrected a block-size mismatch that could make the router overestimate GPU cache capacity by 4×. [Technical analysis](https://spicyshark.co/2026/11/23/llm-d-router-autotuned-lru-router-blocks.html)

**[Hugging Face — model serving](https://github.com/huggingface/text-embeddings-inference/pull/952)**<br>
We introduced backpressure where concurrent health checks could crash the inference server. In a CPU load test, the original process exited within 11 seconds. The patched server completed the 75-second run. [Test methodology](https://spicyshark.co/2026/11/16/text-embeddings-inference-health-checks-full-backend-queue.html)

## Applied research

We compare [model quantization strategies](https://spicyshark.co/research/) at a fixed file size and study synthetic training data with a [20,000-image vision benchmark](https://github.com/spicysharkco/chess-sim2real-benchmark).

## Engineering practice

We publish test conditions, limitations and review history. On [kube-router](https://github.com/cloudnativelabs/kube-router/pull/2192#discussion_r4243179642), a coding assistant helped profile the problem and wrote the patch, tests and benchmark under human direction and review.

[Engineering articles](https://spicyshark.co/blog/) · [Published advisory credits](https://spicyshark.co/security/)
