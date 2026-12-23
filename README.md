# Homelab HPC cluster

A two-node HPC cluster built from ITX desktop parts, running AlmaLinux 10 and OpenHPC 4, and set up from scratch with Ansible.

I use it to practise running a real cluster: job scheduling, MPI across nodes, shared storage and reproducible builds.

## Network

```
Internet -- Router -- Main PC (Fedora, runs Ansible)
               |
               +----- USB Ethernet adapter
                      node1 (head + compute)
                      onboard Ethernet 10.0.0.1
                               |
                         direct 1G cable
                               |
                      onboard Ethernet 10.0.0.2
                      node2 (compute)
```

node2 has no direct connection to the home network. It reaches the internet through node1.

## Hardware

| | node1 | node2 |
|---|---|---|
| Role | Slurm controller, NFS server, compute | Compute |
| CPU | AMD Ryzen 5 4500 | AMD Ryzen 5 2600X |
| RAM | 16 GB | 16 GB |
| GPU | NVIDIA RTX 3050 8 GB | NVIDIA GTX 1070 Ti 8 GB |

## Software

- **OS:** AlmaLinux 10
- **Scheduler:** Slurm with munge, with both GPUs as schedulable resources
- **Toolchain:** GCC 16, Open MPI 5 and Lmod modules from OpenHPC 4
- **Packages:** Spack, targeting `x86_64_v3` so builds run on both CPUs
- **Shared folders:** `/home/hpc` and `/opt/ohpc/pub` over NFS

## Set it up

You need AlmaLinux 10 on both nodes, SSH key access, and `node1` and `node2` in your `~/.ssh/config`.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook base.yml -K
ansible-playbook nvidia.yml -K
ansible-playbook openhpc.yml -K
```

| Playbook | What it does |
|---|---|
| `base.yml` | Hostnames, time sync, repos, shared `hpc` user |
| `nvidia.yml` | NVIDIA 580 legacy driver for node2's GTX 1070 Ti |
| `openhpc.yml` | OpenHPC, Slurm, NFS, firewall, Spack |
| `wipe.yml` | Removes OpenHPC, Slurm and Spack for a clean reinstall |
