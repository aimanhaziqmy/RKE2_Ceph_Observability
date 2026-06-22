#Handover Document

Context: This document contains the operational history, architectural decisions, and specific troubleshooting resolutions for the RKE2 + Rook-Ceph deployment on Linode.
Target Audience: Future AI assistants or Senior DevOps Engineers taking over this environment.

## 1. Environment Quirks & Resolutions
1.1 Linode Disk Slicing for Ceph (Crucial)
Initial State: Linode deployed with a single 160GB /dev/sda root disk. Ceph requires an unformatted, raw block device.
Resolution: Instead of dynamically shrinking a live ext4 filesystem, we modified the Linode profile at the hypervisor level:
Resized the primary Ubuntu Disk to 50GB.
Created a new 110GB raw disk named ceph-raw-storage.
Mapped the raw disk to /dev/sdc in the Linode Configuration Profile.
Note for AI: Never attempt to format /dev/sdc in the playbook. Pass deviceFilter: "^sdc1$" (if partitioned) or "^sdc$" (if fully raw) directly to the CephCluster CRD.
1.2 SSH Keep-Alive Timeouts (The "Ghost Failure")
Issue: The RKE2 installation takes ~5 minutes (downloading 2.5GB tarballs, compiling etcd). Ansible's SSH connection dropped due to inactivity, throwing false-positive FAILED and D-Bus connection terminated errors, even though the background processes succeeded.
Resolution: Converted systemd: state=started tasks in RKE2 master.yml and worker.yml to use asynchronous polling:
async: 600
poll: 15


1.3 Ubuntu Hostname Collisions
Issue: Default Linode Ubuntu images boot with the hostname localhost. RKE2 master rejected worker node registrations because the hostname conflicted with the master's own identity (Node password rejected, duplicate hostname).
Resolution: Added a hostname module task in the cleanup role to force the Linux kernel to adopt the exact name specified in the Ansible inventory (master1, worker1) before installing RKE2.
1.4 Playbook Concurrency Safeties
Issue: If the master node failed, worker nodes would continue executing blindly, failing later with undefined variable: rke2_master_ip.
Resolution: Added any_errors_fatal: true to the RKE2 play in site.yml to instantly halt all worker tasks if the master encounters a critical failure.
1.5 Python Environment Restrictions (PEP 668)
Issue: Ubuntu 24.04 blocks global pip installs. The kubernetes.core.k8s Ansible module failed because kubernetes python library could not be pip-installed.
Resolution: Replaced pip tasks with native apt installations of python3-kubernetes and python3-yaml.

## 2. Ceph & Prometheus Integration Specs
2.1 The Race Condition
Issue: ServiceMonitor for rook-ceph-mgr was not generating because Ceph was deployed before Prometheus, meaning the monitoring CRDs didn't exist yet.
Resolution: The site.yml execution order was permanently altered:
prom_k8s (Deploys Prometheus Operator & CRDs)
ceph (Deploys Rook with monitoring: enabled: true)
prom_ceph (Applies RBAC so Prometheus can read the Ceph namespace)
2.2 Ceph Version Strictness
Issue: Rook-Ceph Operator rejected the v18.2.2 image, throwing: does not meet the minimum version "19.2.0-0 squid".
Resolution: Upgraded cluster.yml.j2 to use quay.io/ceph/ceph:v19.2.1.
2.3 Grafana Dashboards
Note for AI: The generic Ceph Grafana dashboard (ID 2842) fails in K8s without heavy regex variable modification. If asked to deploy dashboards, instruct the user to import the native Rook-Ceph Dashboards: 11400, 11401, and 11402.
