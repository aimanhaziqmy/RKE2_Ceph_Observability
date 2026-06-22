# RKE2 + Rook-Ceph + Prometheus Automated Deployment

This repository contains a highly optimized, idempotent Ansible playbook to deploy a production-ready Kubernetes cluster (RKE2) with distributed block storage (Rook-Ceph) and monitoring (Prometheus) on Ubuntu 24.04 Linode servers.

## Architecture

- Kubernetes: RKE2 (Rancher Kubernetes Engine 2)
- Storage: Rook-Ceph (v19.2.1 Squid) provisioning raw block devices
- Monitoring: Kube-Prometheus-Stack (NodePort 30090) monitoring K8s and Ceph cluster health
- OS: Ubuntu 24.04 LTS

## Prerequisites

- Servers: 1 Master Node, 1+ Worker Nodes (Minimum 8GB RAM each).
- SSH Access: Control node must have key-based root SSH access (ssh-copy-id) to all nodes.
- Storage: Ceph strictly requires an unformatted, raw block device (e.g., /dev/sdc). Do not format this disk with ext4 or mount it.
- Firewall: Ensure Linode private IPs can communicate on TCP 9345 (RKE2 Supervisor) and 6443 (Kube API).

## Setup & Deployment

Install Ansible Dependencies:

```ansible-galaxy collection install kubernetes.core community.general```


Configure Inventory (inventory/hosts.yml):
Update the IPs and SSH key paths. Ensure the ceph_disk_device matches your raw block device.
```all:
  vars:
    ansible_user: root
    ansible_ssh_private_key_file: "~/.ssh/id_ed25519"
    ceph_disk_device: "/dev/sdc"```


Run the Playbook:
```ansible-playbook -i inventory/hosts.yml site.yml```


## Included Roles
- cleanup: Wipes previous K8s/Docker installs and forces unique hostnames.
- disk_prep: Prepares the raw block device.
- rke2: Deploys Master and Worker nodes asynchronously to prevent SSH drops.
- prom_k8s: Deploys the Prometheus operator first to establish monitoring CRDs.
- ceph: Installs Rook operator, provisions the Ceph cluster, and enables monitoring.
- prom_ceph: Sets up Prometheus RBAC to scrape Rook-Ceph metrics.

## Accessing the Cluster
The playbook automatically configures /root/.bashrc on the master node.
SSH into the master node and run:
```kubectl get nodes
kubectl get pods -A
```

