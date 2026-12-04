---
layout: page
title: Labs
permalink: /labs/
---

Hands-on notes from building an ML training and serving platform: distributed training (PyTorch DDP), Kubernetes, and Linux troubleshooting. Each lab starts from a question, runs on real code, and explains what the result means.

### Interactive labs

[ML platform interactive labs](/labs/ml-platform.html): 21 step-through labs in three areas. Each area starts with the big picture, then zooms in.

- **Training (DDP), 12 labs:** the cluster first (GPUs inside a node talk over NVLink, across nodes over the network card and a switch, and why a 16-GPU job prefers 2 × 8 over 4 × 4); then one training step on a hardware map (CPU, PCIe, GPU), with the functions called and the settings they read; then the DataLoader loop, `DistributedSampler`, `set_epoch`, DataLoader workers, `persistent_workers`, `zero_grad()`, gradient buckets and hooks (who exchanges gradients, and how much communication is hidden vs exposed), gradient accumulation with `no_sync`, checkpoint/resume (who writes, who reads, what the file holds), and reading a profiler trace (data wait vs hidden vs exposed communication).
- **Kubernetes, 5 labs:** which component reads which YAML field from `kubectl apply` to traffic; whether the API server or the scheduler refused a Pod; where the scheduler places Pods (spreading vs bin packing, and fragmentation); why multi-Pod training jobs need gang scheduling; and deleting or crashing Pods behind a Service.
- **Linux, 4 labs:** what each `vmstat` number means in the hardware (tasks on CPU cores, pages moving between RAM, page cache and swap); where network traffic goes (socket → TCP → interface → network card) and which tool looks at each layer; practice: read a `vmstat` line and find the bottleneck; and narrowing a slowdown down from system to process, thread, syscall and code.

### Flashcards

[ML platform flashcards](/labs/flashcards.html): tap-to-reveal cards on DDP, data loading, Kubernetes, Linux troubleshooting, and system design, written as *what / how / so what*.

### Code

[ml-systems-lab on GitHub](https://github.com/syenpark/ml-systems-lab): the experiments behind these pages (DDP benchmarks, Kubernetes labs, Linux troubleshooting, C++).
