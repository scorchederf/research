---
created: 2026-11-29
fullpath: 'C:\Users\<user>\.kube\config'
generator:
  - claude
  - microsoftlearn
tags:
  - file
  - kubernetes
  - credential-access
aliases:
  - config
  - kubeconfig
url:
  - https://learn.microsoft.com/troubleshoot/azure/azure-kubernetes/connectivity/config-file-is-not-available-when-connecting
  - https://learn.microsoft.com/azure/aks/control-kubeconfig-access
  - https://learn.microsoft.com/azure/aks-hybrid-edge/windows-server/ad-sso
---

**fullpath**:C:\Users\<user>\.kube\config

# description

The default kubeconfig file used by `kubectl` and other Kubernetes tools on Windows (`$HOME\.kube\config`). It holds cluster connection information and credentials; `az aks get-credentials` merges AKS cluster credentials into it.

## simple description

> ### 2026-11-29 Claude said
> This is the Kubernetes client configuration file for the user. It lists clusters, users and contexts, and often contains certificates, private keys or tokens that grant access to those clusters. `kubectl`, Azure CLI and other Kubernetes tools read it by default. It can define many clusters and the tool switches between them with contexts.
>
> **SOC NOTE**: Theft of this file can give direct admin access to Kubernetes/AKS clusters (MITRE ATT&CK T1552.001 Credentials In Files, T1078.004 Cloud Accounts). Watch for unusual processes reading it, copies elsewhere, or new contexts added; admin-role kubeconfigs on workstations are high-value targets.
>

# purpose

`kubectl` uses the kubeconfig file in the `$HOME\.kube` directory, and `az aks get-credentials` modifies `~/.kube/config` (for user A, `C:\Users\A\.kube\config`). Multiple clusters can be defined and selected with `kubectl config use-context`. A different file can be used with `az aks get-credentials --file`, the `KUBECONFIG` environment variable, or `kubectl --kubeconfig`. Certificate-based kubeconfig files contain secrets such as private keys and certificates, while AD kubeconfig (AKS on Windows Server) doesn't contain secrets and is copied to `$env:USERPROFILE\.kube\config`. Azure RBAC roles (Cluster Admin Role, Cluster User Role) control who can download the kubeconfig.

# common files found

_Not documented on Microsoft Learn at 2026/11/29 02:31 UTC_
