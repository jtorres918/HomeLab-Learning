# HomeLab-Learning

A hands-on IT, networking, Linux administration, and cybersecurity learning lab. This repository documents systems I built, commands I ran, problems I investigated, and the evidence I used to verify each result.

**Purpose:** Develop practical skills in infrastructure, troubleshooting, networking, virtualization, security, and automation, with reproducible notes rather than only descriptions of completed projects.

## Home lab overview

~~~text
NETGEAR Nighthawk RAX70
Gateway: 192.168.1.1
LAN: 192.168.1.0/24
        |
        | Ethernet / home LAN
        v
Trigkey mini PC
Proxmox VE 9.2.26
Management: 192.168.1.200:8006
        |
        +-- vmbr0 (Proxmox bridge)
              |
              +-- VM 100: Ubuntu Server 26.04.1 LTS
              |     LAN: 192.168.1.22
              |     SSH: key-based authentication
              |     Docker Engine
              |        |
              |        +-- docker0: 172.17.0.1/16
              |              |
              |              +-- Nginx lab-web
              |                  172.17.0.2:80 (observed)
              |                  Published: 192.168.1.22:8080
              |
              +-- VM 101: ubuntu-restore-test
                    Restored from VM 100 backup
                    Network isolated / stopped after validation

Windows laptop (LAN client)
   +-- PowerShell SSH to Ubuntu
   +-- Browser tests to Nginx
   +-- Browser administration of Proxmox
~~~

**Note:** This diagram records the lab topology observed during the documented sessions. Container addresses and process IDs can change, and an isolated restore-test VM is not a production service.

## Technologies and skills practiced

| Area | Hands-on work |
|---|---|
| Virtualization | Proxmox bare-metal installation, virtual machines, virtual networking |
| Linux | Ubuntu Server, APT, systemd, kernel updates, command-line troubleshooting |
| Networking | DHCP reservations, IP addressing/subnets, bridges, TCP ports, NAT, traffic forwarding |
| Remote administration | SSH keys, passphrase protection, SSH hardening, console recovery |
| Recovery | Proxmox VM backups, QEMU Guest Agent, isolated VM restore test |
| Containers | Docker Engine, images, container lifecycle, logs, Nginx deployment |
| Service reliability | Docker restart policies, verification following Ubuntu reboot |
| Security | UFW, SSH allow rules, Docker forwarding/NAT rules, default-deny concepts |
| Documentation | GitHub Markdown, commands, observed outputs, verification and follow-up tasks |

## Documentation

The notes are organized chronologically and explain not only **what** was done, but **why**, **how it was verified**, and **what was learned**.

### Proxmox and host preparation

1. [Windows Backup Before Proxmox Installation](proxmox/01-windows-backup-pre-proxmox-installation.md)
2. [Proxmox Bare-Metal Installation](proxmox/02-proxmox-bare-metal-installation.md)
3. [Proxmox Network Configuration](proxmox/03-proxmox-network-configuration.md)

### Ubuntu Server and infrastructure

1. [Ubuntu Server VM Installation](ubuntu-server/01-ubuntu-server-vm-installation.md)
2. [Ubuntu Installation Troubleshooting](ubuntu-server/02-ubuntu-installation-troubleshooting.md)
3. [Ubuntu Networking and Updates](ubuntu-server/03-ubuntu-networking-and-updates.md)
4. [SSH Configuration and Hardening](ubuntu-server/04-ssh-configuration-and-hardening.md)
5. [Power Outage Recovery and DHCP Reservation](ubuntu-server/05-power-outage-recovery-and-dhcp-reservation.md)
6. [Proxmox VM Backup](ubuntu-server/06-proxmox-vm-backup.md)
7. [QEMU Guest Agent Installation](ubuntu-server/07-qemu-guest-agent-installation.md)
8. [Proxmox Backup Restoration Test](ubuntu-server/08-proxmox-backup-restoration-test.md)

### Docker, networking, and security

9. [Docker Installation and First Containers](ubuntu-server/09-docker-installation-and-first-containers.md)
10. [Docker Networking, Container Management, and Recovery Testing](ubuntu-server/10-docker-networking-container-management-and-recovery.md)
11. [Docker Port Publishing, Linux Processes, and Firewall Security](ubuntu-server/11-docker-port-publishing-and-firewall-security.md)

## Selected hands-on milestones

- Installed Proxmox on a dedicated mini PC and created an Ubuntu Server VM.
- Configured and verified a router DHCP reservation for Ubuntu at `192.168.1.22`.
- Established SSH key-based access from Windows and disabled password-based SSH authentication.
- Created Proxmox VM backups and restored a backup into a separate, network-isolated test VM.
- Installed Docker Engine from Docker's official Ubuntu package repository.
- Used Nginx to test Docker's bridge networking, logs, port publishing, and restart behavior.
- Verified Docker Engine and Nginx recovered automatically after an Ubuntu VM reboot.
- Published Nginx to the home LAN on `192.168.1.22:8080` and verified browser access.
- Enabled UFW with an SSH allow rule and verified a new SSH login succeeded.
- Investigated Docker-managed DNAT and forwarding chains to understand why a published container port remained reachable with UFW active.

These are **lab-tested activities**, not claims that the environment is production-hardened.

## Current status and next objectives

**Working / verified in the documented sessions:**
- Proxmox and Ubuntu VM management
- SSH key-based Ubuntu access
- VM backup creation and isolated restore test
- Docker Engine and Nginx
- LAN access to Nginx's published HTTP port
- UFW active with SSH allowed
- Docker firewall rules inspected

**Next learning tasks:**
- Design and test restrictions for access to Docker-published ports.
- Review tighter SSH source restrictions without losing administration access.
- Explore Docker user-defined networks, volumes, and Compose.
- Practice restoring containerized application data and improving backup resilience.
- Add useful services, monitoring, and automation as learning progresses.

## Security and reproducibility notes

This repository is a learning journal. It includes **private home-lab IP addresses**, sanitized commands, and configuration concepts, but should never contain private SSH keys, passwords, API tokens, or other secrets.

Do not blindly apply the firewall or Docker commands to another environment: port mappings, interface names, versions, container IPs, and security requirements may differ. Confirm your own environment and retain a console or other recovery route before changing remote-access firewall rules.

---

*Documenting the process, including troubleshooting and verification, is part of the project.*
