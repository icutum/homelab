# Homelab

## Overview

This is a GitOps [FluxCD](https://fluxcd.io/) based repository that manages my Talos Linux Kubernetes cluster with each node virtualized through Proxmox.
It was deployed using [onedr0p's cluster template](https://github.com/onedr0p/cluster-template)

---

## Nodes

My cluster has three control plane nodes running a highly available etcd cluster, and two additional worker nodes. Each control plane node is tainted with `NoSchedule`.
All nodes were deployed with a Cloud-Init template, and their configuration can be seen in my Terraform repository: https://github.com/icutum/infra

| Node                   | Role          | CPU     | RAM  | Storage |
| ---------------------- | ------------- | ------- | ---- | ------- |
| `prod-controlplane-01` | control plane | 4 cores | 4 GB | 64 GB   |
| `prod-controlplane-02` | control plane | 4 cores | 4 GB | 64 GB   |
| `prod-controlplane-03` | control plane | 4 cores | 4 GB | 64 GB   |
| `prod-worker-01`       | worker        | 8 cores | 8 GB | 128 GB  |
| `prod-worker-02`       | worker        | 8 cores | 8 GB | 128 GB  |

---

## Security

Secrets are managed with [SOPS](https://getsops.io/) in combination with [age](https://github.com/FiloSottile/age) to encrypt the values in the repository and decrypt them during reconciliation

---

## Automation

[Renovate](https://github.com/renovatebot/renovate) scans the repository and opens pull requests for new container image and Helm release versions
