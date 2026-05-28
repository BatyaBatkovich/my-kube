# kube-mission — k3s HA Cluster Deployment

Ansible project for deploying a production-grade **k3s** cluster with **embedded etcd** and **kube-vip** HA on AlmaLinux 10.

## Architecture

```
VLAN 20 — Control Plane
  192.168.20.20  FRK3SMAST01P  ─┐
  192.168.20.21  FRK3SMAST02P  ─┤── embedded etcd cluster
  192.168.20.22  FRK3SMAST03P  ─┘
  192.168.20.100               ── VIP (kube-vip ARP)

VLAN 30 — Workers
  192.168.30.10  FRK3SWORK01P
  192.168.30.11  FRK3SWORK02P
  192.168.30.12  FRK3SWORK03P
```

- **k3s** with embedded etcd — no external datastore needed
- **kube-vip** in ARP mode — provides `192.168.20.100:6443` as the HA API endpoint
- **Flannel VXLAN** — overlay network (pod CIDR `10.42.0.0/16`)
- **SELinux Enforcing** — k3s-selinux policy installed
- **firewalld** — only required ports open; cluster/service CIDRs trusted

## Prerequisites

```bash
# On the Ansible controller
ansible-galaxy collection install -r requirements.yml
```

## Deploy

```bash
# Full deploy (≈ 10–15 min)
ansible-playbook site.yml

# Use the cluster
export KUBECONFIG=~/.kube/k3s-cyberbaby.yaml
kubectl get nodes -o wide
```

## Teardown

```bash
ansible-playbook reset.yml
```

## Key variables (`group_vars/all.yml`)

| Variable | Default | Description |
|---|---|---|
| `k3s_version` | `v1.32.3+k3s1` | k3s version to install |
| `k3s_vip` | `192.168.20.100` | kube-vip virtual IP |
| `kube_vip_version` | `v0.8.7` | kube-vip image tag |
| `k3s_cluster_cidr` | `10.42.0.0/16` | Pod network CIDR |
| `k3s_service_cidr` | `10.43.0.0/16` | Service network CIDR |
| `k3s_flannel_backend` | `vxlan` | Flannel overlay backend |
| `k3s_disable` | `[servicelb, traefik]` | Built-in components to skip |

## Deploy sequence

1. **common** — kernel modules, sysctl, SELinux policy, firewalld, /etc/hosts
2. **k3s_server_init** — install k3s `--cluster-init` on `FRK3SMAST01P`, deploy kube-vip, wait for VIP
3. **k3s_server_join** — join `FRK3SMAST02P` then `FRK3SMAST03P` (serial=1)
4. **k3s_agent** — join all workers via VIP
5. **kubeconfig** — fetch and adjust kubeconfig to `~/.kube/k3s-cyberbaby.yaml`
