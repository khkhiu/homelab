# Homelab HPC cluster

A two-node HPC cluster running AlmaLinux 10, OpenHPC 4, and set up with Ansible.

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
| RAM | 16 GB | TODO |
| GPU | NVIDIA RTX 3050 8 GB | TODO |

## Software

- **OS:** AlmaLinux 10
- **Scheduler:** Slurm with munge, with the GPU as a schedulable resource
- **Toolchain:** GCC 16, Open MPI 5 and Lmod modules from OpenHPC 4
- **Packages:** Spack, targeting `x86_64_v3` so builds run on both CPUs
- **Shared folders:** `/home/hpc` and `/opt/ohpc/pub` over NFS

## Set it up

You need AlmaLinux 10 on both nodes, SSH key access, and `node1` and `node2` in your `~/.ssh/config`.

```bash
ansible-galaxy collection install -r requirements.yml
ansible-playbook base.yml -K
ansible-playbook openhpc.yml -K
```

| Playbook | What it does |
|---|---|
| `base.yml` | Hostnames, time sync, repos, shared `hpc` user |
| `openhpc.yml` | OpenHPC, Slurm, NFS, firewall, Spack |
| `wipe.yml` | Removes OpenHPC, Slurm and Spack for a clean reinstall |
