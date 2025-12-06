# ansible-deploy

Ansible playbooks for deploying Arch Linux with ZFS on baremetal servers.

## Overview

This repository provides a two-phase deployment approach:

1. **Bootstrap Phase** - Runs on a live ISO to partition disks, create ZFS pools, and install a minimal base system
2. **Finalize Phase** - Runs on the installed system to complete configuration (security, containers, virtualization, etc.)

## Prerequisites

- Control machine with Ansible installed
- Target machine booted from the [live-iso](https://github.com/MrLutik/live-iso)
- SSH access to the target machine

## Quick Start

### 1. Setup inventory

```bash
cp inventory/hosts.yml.example inventory/hosts.yml
cp inventory/group_vars/all.yml.example inventory/group_vars/all.yml
# Edit with your target host IPs
```

### 2. Install Ansible collections

```bash
ansible-galaxy collection install -r requirements.yml
```

### 3. Bootstrap (from live ISO)

Boot your target machine from the live ISO, then from your control machine:

```bash
ansible-playbook playbooks/bootstrap.yml
```

This will:
- Auto-detect all available disks
- Create optimal ZFS RAID configuration
- Install minimal Arch Linux
- Setup systemd-boot
- Configure SSH access

### 4. Reboot target

The target will reboot into the new system.

### 5. Finalize

Update inventory to point to the installed system, then:

```bash
ansible-playbook playbooks/finalize.yml
```

This will:
- Install all packages
- Configure security hardening
- Setup Docker, Podman, LXC
- Setup KVM/QEMU/libvirt
- Enable zfspin for safe updates

## Playbooks

| Playbook | Purpose |
|----------|---------|
| `bootstrap.yml` | Initial installation from live ISO |
| `finalize.yml` | Complete system configuration |
| `site.yml` | Both phases (for reference) |
| `cloud-prepare.yml` | Cloud image preparation |

## Roles

| Role | Purpose |
|------|---------|
| `bootstrap` | Disk partitioning, ZFS, base installation |
| `base` | Package installation, locale, user setup |
| `security` | SSH hardening, fail2ban, AppArmor, UFW |
| `containers` | Docker, Podman, LXC/LXD |
| `virtualization` | KVM/QEMU/libvirt |
| `zfspin` | Safe update timer configuration |

## RAID Configuration

Disk count determines default RAID type:

| Disks | Default RAID | Usable Capacity |
|-------|--------------|-----------------|
| 1 | stripe | 100% |
| 2 | mirror | 50% |
| 3 | raidz | 66% |
| 4+ | raidz2 | N-2 disks |

Override with `raid_type` variable.

## License

MIT License - see [LICENSE](LICENSE)
