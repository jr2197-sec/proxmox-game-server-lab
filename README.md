# Proxmox Game Server Home Lab

A hands-on home lab project focused on deploying and securing a dedicated game server inside a Proxmox VE virtual machine.

The goal of this project is not just to host a game server, but to practice practical IT and cybersecurity skills including virtualization, Linux administration, networking, SSH, firewall configuration, service management, troubleshooting, and secure remote access.

## Project Overview

The game server runs inside an Ubuntu Server VM hosted on Proxmox VE. The VM uses a bridged network connection so it can communicate with other devices on the local network while remaining separated from the Proxmox host.

### Current VM Configuration

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| VM ID | 100 |
| Machine type | q35 |
| Firmware | OVMF / UEFI |
| CPU | 4 cores, host CPU type |
| Memory | 8 GB |
| Storage | 60 GB virtual disk on local-lvm |
| Disk controller | VirtIO SCSI |
| Network | VirtIO adapter connected to vmbr0 |
| Guest integration | QEMU Guest Agent |
| Remote administration | OpenSSH |
| Java | OpenJDK 25 |

> Private addresses, credentials, public IP addresses, MAC addresses, and other environment-specific identifiers are intentionally excluded from this repository.

## Architecture

```text
Internet
   |
Home Router / Firewall
   |
Local Network
   |
Proxmox VE Host
   |
vmbr0 Linux Bridge
   |
Ubuntu Server VM
   |
Dedicated Game Server
```

The initial deployment is LAN-only. Internet access for remote players will only be enabled after firewall rules, a stable DHCP reservation, server access controls, and backups are configured.

## Build Process

### 1. Proxmox VM Creation

Created a dedicated virtual machine using the Ubuntu Server ISO.

Important VM settings included:

- q35 machine type
- OVMF (UEFI) firmware
- VirtIO SCSI controller
- 60 GB virtual disk
- 4 virtual CPU cores
- 8 GB RAM
- VirtIO network adapter
- Proxmox `vmbr0` bridge
- QEMU Guest Agent enabled

### 2. Ubuntu Server Installation

Ubuntu Server was installed using guided storage with LVM. OpenSSH Server was enabled during installation so the VM can later be administered remotely instead of relying entirely on the Proxmox console.

After installation, the ISO was detached from the virtual CD/DVD drive so the VM would boot from its virtual disk.

### 3. System Updates

The server was updated immediately after installation:

```bash
sudo apt update
sudo apt upgrade -y
```

### 4. QEMU Guest Agent

Installed the QEMU Guest Agent for improved communication between Proxmox and the Ubuntu guest:

```bash
sudo apt install qemu-guest-agent -y
```

This allows Proxmox to retrieve guest information and improves VM management.

### 5. Java Runtime

The game server software required a newer Java class-file version than Java 21 supported. Java 25 was installed:

```bash
sudo apt install openjdk-25-jre-headless -y
java -version
```

Using the headless runtime avoids installing unnecessary graphical desktop components on the server.

### 6. Server Directory

A dedicated directory was created under the Linux user's home directory:

```bash
mkdir ~/minecraft
cd ~/minecraft
```

The game-server JAR was securely copied from the administration workstation to the VM using SCP over SSH rather than downloading or exposing credentials through an insecure transfer method.

Example:

```bash
scp server.jar user@SERVER_LAN_IP:/home/user/minecraft/
```

### 7. Initial Server Launch

The server was launched with a 2 GB initial Java heap and a 6 GB maximum heap:

```bash
java -Xms2G -Xmx6G -jar server.jar nogui
```

This leaves approximately 2 GB of the VM's 8 GB RAM available for Ubuntu and other system processes.

The first launch generated the server configuration and EULA file. After reviewing and accepting the software EULA, the server successfully generated the game world and began listening on its default game port.

## Troubleshooting Notes

This lab included several useful troubleshooting situations rather than being a perfect first-time installation.

### Incorrect Java heap syntax

An early launch attempt used incorrect memory values. Java interpreted the values as an invalid or excessively large heap and returned an insufficient-memory error.

Correct syntax:

```bash
java -Xms2G -Xmx6G -jar server.jar nogui
```

This reinforced how Java's `-Xms` and `-Xmx` options control minimum and maximum heap allocation.

### Java version incompatibility

Java 21 initially produced an `UnsupportedClassVersionError`. The server JAR had been compiled for a newer Java class-file version.

The fix was to install Java 25 and verify the active runtime with:

```bash
java -version
```

### Linux path confusion

`/minecraft` and `~/minecraft` are different paths.

```text
/minecraft       -> directory directly under the filesystem root
~/minecraft      -> directory inside the current user's home directory
```

This was a useful exercise in Linux filesystem navigation and absolute versus home-relative paths.

## Security Plan

The server is being configured with security in mind instead of immediately exposing it to the public Internet.

Planned controls include:

- Reserve a stable LAN address through router DHCP
- Enable and configure the Ubuntu firewall
- Permit only required game-server traffic
- Keep SSH closed to unsolicited Internet traffic
- Never expose the Proxmox management interface to the public Internet
- Enable a game-server whitelist
- Configure automatic backups
- Run the game server as a managed systemd service
- Harden SSH with key-based authentication
- Evaluate VPN/tunnel access versus direct port forwarding
- Keep Ubuntu, Java, and server software patched

## Planned Next Steps

- [ ] Configure DHCP reservation for the VM
- [ ] Configure UFW firewall rules
- [ ] Enable server whitelist
- [ ] Test local client connectivity
- [ ] Create dedicated service account
- [ ] Create systemd service for automatic startup
- [ ] Configure automated world backups
- [ ] Configure SSH key authentication
- [ ] Determine secure remote-player access method
- [ ] Document firewall and network design
- [ ] Add sanitized screenshots and architecture diagrams

## Skills Practiced

This project provides hands-on practice with:

- Proxmox VE virtualization
- Virtual machine provisioning
- Linux server administration
- Ubuntu Server
- Linux filesystem navigation
- Package management with APT
- SSH and SCP
- Linux bridges and virtual networking
- TCP/IP and application ports
- Java runtime management
- Memory/resource allocation
- Firewall planning
- Network exposure and attack-surface reduction
- Troubleshooting from terminal error messages
- Technical documentation

## Security Note

This repository documents the design and process without publishing secrets or unnecessary infrastructure details. Passwords, authentication keys, public IP addresses, MAC addresses, router credentials, and other sensitive values should never be committed to source control.

## Project Status

**In progress.** The game server is operational on the local network. Security hardening and controlled remote-player access are the next phases of the project.
