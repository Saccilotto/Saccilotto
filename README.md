# André Sacilotto Santos

### `from kernel cycles to cloud regions`

[LinkedIn](https://www.linkedin.com/in/saccilotto/) · [ORCID](https://orcid.org/0000-0002-1639-3238) · [Email](mailto:sacilotto.andre@gmail.com) · Porto Alegre, Brazil

## `> whoami`

I measure what happens when programs share a server, and I automate those measurements so that other people can repeat them.

* MSc candidate in Parallel and Distributed Systems at PUCRS, where I start my PhD in 2027
* Performance and infrastructure R&D at the Dell Innovation Center: database benchmarks automated with Python, Ansible, Terraform and Kubernetes
* Former classical violinist who traded obsessing over intonation for obsessing over **p99 latency**

## `> currently_building`

### [`intp`](https://github.com/GGRV-PUCRS/intp)

A Linux profiler for the interference between programs that share a server. It reads seven metrics of CPU, last level cache, memory bandwidth, disk and network, for the whole host, a process or a container. Written in C and eBPF, without a kernel module, and with an endpoint for Prometheus.

```bash
sudo add-apt-repository ppa:norohim/intp
sudo apt install intp
```

For Ubuntu 22.04, 24.04 and 26.04, on amd64 and arm64. The Debian package is submitted and [looking for a sponsor](https://bugs.debian.org/1159011).

### [`across-intp`](https://github.com/GGRV-PUCRS/across-intp)

The research behind it: the same metrics collected with SystemTap, stable kernel interfaces, bpftrace and eBPF/CO-RE, compared on portability, overhead and fidelity. Published at [SBAC-PAD 2026](https://doi.org/10.1109/SBAC-PAD70266.2026.00014).

## `> other_projects`

* [`Mineclifford-Server`](https://github.com/Saccilotto/Mineclifford-Server) runs Minecraft servers on AWS, Azure or your own machine with one command. Terraform creates the machines, Ansible configures them, and Docker or Kubernetes runs the game.
* [`ppi_exploration`](https://github.com/Saccilotto/ppi_exploration) has the same Mandelbrot in C++ threads, oneTBB, FastFlow and SPar, with the measurements of each one.

## `> publications`

* **Sacilotto, A.** et al. *Cross-Application Interference Profiling in Consolidated Cloud Servers: Improving Portability, Overhead and Fidelity in IntP.* SBAC-PAD 2026, Madrid, pp. 55-65. [10.1109/SBAC-PAD70266.2026.00014](https://doi.org/10.1109/SBAC-PAD70266.2026.00014)
* *Understanding Workload Co-location in Virtualized Systems: Performance Isolation and NUMA Effects.* Second author. UCC 2026, Florianópolis. Accepted, to appear.
* Kniest, D. et al. *Avaliação Comparativa de Desempenho entre Contêineres e Máquinas Virtuais Baseadas em KVM.* Coauthor. SSCAD 2026, pp. 413-427. [10.5753/sscad.2026.34960](https://doi.org/10.5753/sscad.2026.34960)
* Garcia, A. M. et al. *A Latency, Throughput, and Programmability Perspective of GrPPI for Streaming on Multi-cores.* Coauthor. PDP 2023, Naples, pp. 164-168. [10.1109/PDP59025.2023.00033](https://doi.org/10.1109/PDP59025.2023.00033)

## `> stack`

* **Infrastructure:** Terraform, Ansible, Kubernetes, Docker, Podman, KVM, AWS, Azure
* **Performance:** eBPF, cgroups v2, Intel RDT, SystemTap, HammerDB, YCSB
* **Observability:** Prometheus, Grafana
* **Databases I benchmark:** Oracle, MongoDB, PostgreSQL
* **Languages:** Python, Go, C, C++, Bash

## `> say_hi`

If you work with performance, Linux or infrastructure, write to me. If you maintain packages in Debian, [this one](https://bugs.debian.org/1159011) is waiting for a review.
