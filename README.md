# Homelab Documentation

## Intro

Hello! My name is Alejandro Chavez, and this is the documentation of my journey with my homelab.
My goal is to learn as much as I can about systems administration.

## Skills Demonstrated

- **Virtualization:** Proxmox VE installed on bare metal; KVM/QEMU VMs with VirtIO drivers and QEMU guest agent; libvirt/virt-manager on NixOS
- **Linux administration:** Ubuntu Server 24.04, Debian (Proxmox host), FreeBSD 15; systemd services, apt repositories and updates
- **Networking:** IP addressing plan, static IPs with netplan, DHCP reservations (home router and libvirt), NAT virtual networks
- **Security:** SSH key-only authentication (ed25519), root login limited to keys, idle-session timeouts, fail2ban, restricted file permissions
- **Windows:** Windows Server 2022 installed on KVM with VirtIO storage and guest tools
- **Documentation:** Step-by-step runbooks with commands, real output, and lessons learned, kept in Git

## Environment

| Host    | Role                    | Hardware                                                              | OS / Software                              |
| ------- | ----------------------- | --------------------------------------------------------------------- | ------------------------------------------ |
| `pve`   | Hypervisor (main lab)   | Dell OptiPlex 3050 USFF / Intel Core i5-7500 / 16 GB RAM / 250 GB SSD | Proxmox VE 9.1                             |
| `sanaa` | Workstation + local VMs | Acer laptop / AMD Ryzen 5 7520U / 16 GB RAM / 500 GB SSD              | NixOS with QEMU/KVM, libvirt, virt-manager |

## Journal

### Proxmox
- [Installation](./proxmox/01-installation.md)
- [Proxmox Post-Install Config](./proxmox/02-post-install-config.md)
- [Ubuntu Server VM Install](./proxmox/03-ubuntu-server-vm-install.md)
- [SSH setup for Proxmox](./proxmox/04-ssh-setup-in-proxmox.md)
- [Windows Server VM Install](./proxmox/05-windows-server-2022-vm-install.md)
### Ubuntu Server VM
- [Ubuntu VM Post-install Config and Setup](./ubuntu-server/01-ubuntu-vm-setup.md)
- [Ubuntu VM DHCP Reservation Config](./ubuntu-server/02-ubuntu-vm-dhcp-config.md)
### FreeBSD VM
- [FreeBSD Installation and DHCP Reservation](./freebsd-vm/01-installation-and-reservation.md)
### Windows Server VM
- Coming soon: Active Directory Setup
---

## Roadmap

- [x] Set up Proxmox
- [x] Set up Ubuntu Server
- [x] Install Windows Server
- [ ] Set up Windows Server
- [ ] Set up Windows Client
---

## Change log

| Date       | What Changed                                                                                    |
| ---------- | ----------------------------------------------------------------------------------------------- |
| 2026-03-23 | Repo created, installed and configured Proxmox                                                  |
| 2026-03-24 | Created new VM and installed Ubuntu Server                                                      |
| 2026-04-03 | Setup SSH for Proxmox and Ubuntu VM, ssh hardened on both. Did post-install setup for Ubuntu VM |
| 2026-04-07 | Installed Windows Server 2022 VM                                                                |
| 2026-09-04 | Installed and Setup FreeBSD                                                                     |
| 2026-12-17 | Repository Cleanup                                                                              |

