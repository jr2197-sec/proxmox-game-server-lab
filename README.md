# Proxmox Game Server Home Lab

A hands-on home lab project focused on deploying and securing game servers inside a Proxmox VE virtual machine. This project gives me practical experience with virtualization, Linux administration, networking, SSH/SCP, Java, troubleshooting, resource management, firewall configuration, NAT, port forwarding, and security hardening.

## Project Overview

The server runs inside an Ubuntu Server VM hosted on Proxmox VE. The VM uses a VirtIO network adapter connected to the Proxmox `vmbr0` Linux bridge.

I first deployed a vanilla game server and then built a separate modded Fabric server environment. Keeping the installations separate lets me troubleshoot or change the modded environment without damaging the original working server.

### VM Configuration

| Component | Configuration |
| --- | --- |
| Hypervisor | Proxmox VE |
| Guest OS | Ubuntu Server 26.04.1 LTS |
| Machine | q35 with OVMF / UEFI |
| CPU | 4 virtual cores, host CPU type |
| Memory | 16 GB |
| Storage | 60 GB virtual disk |
| Disk controller | VirtIO SCSI |
| Networking | VirtIO connected to `vmbr0` |
| Remote administration | OpenSSH |
| Guest integration | QEMU Guest Agent |
| Java | OpenJDK 21 (active modded service); Java 25 also installed |

Sensitive infrastructure details such as credentials, public IP addresses, MAC addresses, and router information are intentionally excluded from this repository.

## Architecture

```text
Internet
   |
ISP Gateway / Firewall
   |  TCP 25565 only
   |
Home Network
   |
Proxmox VE Host
   |
vmbr0 Bridge
   |
Ubuntu Server VM
   /           \
Vanilla      Fabric
Server       Modded Server
```

The public-facing game port is forwarded only to the Ubuntu game-server VM. The Proxmox management interface and SSH are not exposed to the Internet.

## Initial Server Build

Ubuntu Server was installed in a dedicated Proxmox VM. After installation I updated the operating system:

```bash
sudo apt update
sudo apt upgrade -y
```

I also installed the QEMU Guest Agent:

```bash
sudo apt install qemu-guest-agent -y
```

OpenSSH was enabled so the VM could be managed remotely and files could be transferred securely with SCP.

The original vanilla server was placed in its own directory and successfully started with a 2 GB initial heap and 6 GB maximum heap.

```bash
java -Xms2G -Xmx6G -jar server.jar nogui
```

## Modded Fabric Server Deployment

I later created a second server environment for a large Fabric-based modpack running Minecraft 1.21.1.

The modpack was installed on a Windows workstation, compressed into an archive, and transferred to the Ubuntu VM using SCP. This provided additional practice working between Windows and Linux systems, troubleshooting file paths, and securely moving files over SSH.

After transferring the archive, I installed `unzip` and extracted the files into a separate server directory.

```bash
sudo apt install unzip -y
unzip modpack.zip
```

### Fabric Loader Troubleshooting

My first Fabric server launcher used Fabric Loader 0.16.14. When I attempted to start the server, the logs showed that several mods required newer Fabric Loader versions.

Instead of randomly removing mods, I used the dependency errors in the server logs to determine the actual problem. The environment required Fabric Loader 0.18.4 or newer.

I downloaded a Fabric 1.21.1 server launcher using Loader 0.18.4:

```bash
wget "https://meta.fabricmc.net/v2/versions/loader/1.21.1/0.18.4/1.0.3/server/jar" -O fabric-server-new.jar
```

The next startup confirmed:

```text
Loading Minecraft 1.21.1 with Fabric Loader 0.18.4
```

### Managing Multiple Java Versions

Another problem involved Java compatibility. The original vanilla server required Java 25, while the Fabric modded environment ultimately worked with Java 21.

Both runtimes are installed on the Ubuntu VM. Rather than constantly changing the system-wide Java default, I can explicitly select the required runtime when launching a server.

The working Fabric launch command is:

```bash
/usr/lib/jvm/java-21-openjdk-amd64/bin/java -Xms2G -Xmx6G -jar fabric-server-new.jar nogui
```

This was an important troubleshooting lesson because installing the newest Java version does not automatically mean it is compatible with every application or mod.

## Successful Modded Server Startup

After correcting the Fabric Loader and Java compatibility issues, the modded server successfully loaded its mods and configuration, generated the world, prepared the spawn area, and started listening on the default game port.

Important successful startup messages included:

```text
Starting Minecraft server on *:25565
Preparing level "world"
Done (...)! For help, type "help"
```

The server also successfully initialized its mod-specific datapacks, biome changes, trainer data, map components, and other server-side systems.

A temporary `Can't keep up!` warning appeared immediately after the large modpack finished initialization. The server remained operational, so this is being treated as a performance metric to monitor rather than a startup failure.

## Remote Access and Port Forwarding

Remote multiplayer access was configured after the server was confirmed operational on the local network.

The Ubuntu firewall was enabled with UFW. SSH access was permitted for local administration, and the game server's required TCP port was explicitly allowed:

```bash
sudo ufw allow OpenSSH
sudo ufw allow 25565/tcp
sudo ufw enable
```

The ISP gateway was configured to forward the standard game-server port to the VM. The VM now uses a static IPv4 configuration through Netplan; DHCP exclusion at the gateway remains to be verified. The gateway's built-in game-server forwarding profile was used during configuration.

The final traffic path is:

```text
Remote Player
     |
Public IPv4 : TCP 25565
     |
ISP Gateway / NAT / Firewall
     |
Static Private IPv4
     |
Ubuntu Server VM
     |
Fabric Game Server
```

External connectivity was successfully tested from outside the home network. Friends can now connect to the server while the management services remain private.

### Access Control

The server whitelist is enabled so an open game port does not automatically allow unknown players to join. Only explicitly approved player usernames are permitted.

No public IP address is stored in this repository. A dynamic DNS hostname is shared privately with approved players.

The following management services are intentionally **not** port-forwarded:

- SSH / TCP 22
- Proxmox VE web interface / TCP 8006

This keeps the externally exposed attack surface limited to the service that actually requires Internet access.

## Resource Management

The Ubuntu VM now has 16 GB of RAM. The upgraded modded server uses a 4 GB initial heap and 12 GB maximum heap. The original server remains offline.

The original server is stopped while the Fabric server is running. A stopped server consumes disk storage but does not continue using its configured Java heap.

Running both simultaneously in the future would require additional RAM and separate listening ports, along with additional CPU and service-management planning.

## Troubleshooting Experience

This project has included real troubleshooting instead of a perfect first-time installation. Problems solved so far include:

- Proxmox VM configuration and UEFI boot behavior
- Linux network bridge configuration
- Ubuntu package installation and updates
- SSH and SCP file transfers
- Windows-to-Linux filesystem path differences
- Missing Linux utilities such as `unzip`
- Java heap configuration
- Java runtime incompatibilities
- Managing Java 21 and Java 25 on one server
- Fabric Loader dependency incompatibilities
- Reading application logs to identify the actual failing dependency
- Separating vanilla and modded server installations
- Planning RAM and port usage for multiple services
- Enabling and configuring UFW
- Understanding private versus public IPv4 addressing
- Configuring DHCP/IP reservation for the game-server VM
- Configuring NAT and port forwarding
- Testing inbound connectivity from outside the LAN
- Restricting player access with a whitelist
- Avoiding exposure of management interfaces

## Security Controls

Security controls currently implemented include:

- Static private IPv4 address for the game-server VM
- Ubuntu UFW enabled
- Required game-server traffic allowed through the firewall
- Server whitelist enabled
- Public game traffic forwarded only to the game-server VM
- SSH not forwarded from the Internet
- Proxmox management interface not forwarded from the Internet
- Public IP address and credentials excluded from GitHub

Additional hardening planned:

- Configure automatic backups
- Harden SSH with key-based authentication
- Keep Ubuntu, Java, Fabric, and server components patched
- Monitor logs and resource utilization

## Next Steps

- [x] Test LAN connectivity from the matching modded client
- [x] Configure static LAN address
- [x] Configure UFW firewall rules
- [x] Enable server whitelist
- [x] Configure remote-player access and port forwarding
- [x] Test external multiplayer connectivity
- [x] Create a systemd service for automatic startup
- [ ] Configure automated world backups
- [ ] Configure SSH key authentication
- [ ] Monitor CPU and RAM utilization during gameplay
- [ ] Add sanitized screenshots and an improved architecture diagram

## Skills Practiced

- Proxmox VE virtualization
- Virtual machine provisioning
- Ubuntu Server administration
- Linux command line and filesystem navigation
- APT package management
- SSH and SCP
- Windows PowerShell
- Linux bridge networking
- TCP/IP and application ports
- IPv4 private/public addressing
- DHCP reservation
- NAT and port forwarding
- UFW firewall administration
- Network access control
- Java runtime management
- Fabric server deployment
- Dependency troubleshooting
- Log analysis
- CPU and memory resource planning
- Attack-surface reduction
- Technical documentation

## Security Note

Passwords, authentication keys, public IP addresses, MAC addresses, router credentials, and other sensitive environment-specific values are intentionally not published in this repository. Modpack files are also not redistributed through this repository.

## Upgrade and Automation — December 2026

### Infrastructure and resource management

- Upgraded physical host memory to 64 GB and confirmed both DIMMs were recognized.
- Increased VM memory from 8 GB to 16 GB while retaining four virtual CPU cores.
- Expanded the Ubuntu LVM logical volume and ext4 filesystem to use the existing virtual disk capacity.
- Retained the original server directory and a separate local backup before migration.

### Cobbleverse 1.8.1 migration

- Upgraded Cobbleverse from 1.7.42-CF to 1.8.1 on Minecraft 1.21.1 with Fabric Loader 0.19.5.
- Used a Python installer to read the Modrinth manifest, exclude unsupported server files, verify SHA-512 hashes, and extract server overrides into a separate installation.
- Resolved missing Athena and Fusion dependencies and disabled an incompatible C2ME build that required Java 25.
- Explicitly selected Java 21 and configured a 4 GB initial heap and 12 GB maximum heap.
- Migrated the existing world, server settings, whitelist and access-control files.
- Validated and merged missing mod-specific shrine progress using Python JSON processing, preserving existing entries. Confirmed both tracked player records loaded after restart.

### Service automation

Configured a systemd service to launch the server under an unprivileged account, restart on failure after 10 seconds, and allow up to 180 seconds for shutdown. Enabled the service and Proxmox VM startup at boot.

```bash
sudo systemctl daemon-reload
sudo systemctl enable minecraft
sudo systemctl start minecraft
sudo systemctl is-active minecraft
sudo journalctl -u minecraft -b --no-pager
```

Rebooted the Ubuntu VM and confirmed the service automatically started and the world loaded. Full physical-host reboot testing remains pending.

### Networking and Dynamic DNS

- Configured a persistent private IPv4 address with Netplan, using a timed rollback test.
- Verified IPv4 and IPv6 connectivity, DNS resolution, routing and the TCP 25565 listener.
- Confirmed external multiplayer connectivity through the existing NAT forwarding rule.
- Configured DuckDNS with a restricted-permission credential file and an HTTPS update script.
- Scheduled updates every five minutes using cron; confirmed the API returned OK, cron was active, and the hostname resolved correctly.
- Successfully tested external multiplayer access using the DNS hostname rather than a numerical IP.

Actual addresses, hostnames, account names, player identifiers and authentication tokens are intentionally omitted.

### Validation and remaining work

The upgraded server is operational. World and player progress were checked in-game, shrine records loaded successfully, and external connectivity and automatic startup after a guest reboot were verified. A local pre-upgrade backup was confirmed; the independent backup task was marked complete but transfer and integrity verification were not documented.

Remaining maintenance includes automated backups, DHCP pool exclusion verification, credential rotation verification, SSH hardening, resource monitoring, physical memory stability testing and a future SSD upgrade. A brief startup tick-delay warning and mod compatibility warnings remain items to monitor.

## Project Status

**Operational and automated.** Cobbleverse 1.8.1 runs on Minecraft 1.21.1, Fabric Loader 0.19.5 and Java 21. The project demonstrates virtualization, Linux storage administration, dependency troubleshooting, checksum verification, data migration, systemd service management, static addressing, NAT, Dynamic DNS and scheduled automation.
