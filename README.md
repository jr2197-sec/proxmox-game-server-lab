# Proxmox Game Server Home Lab

A hands-on home lab project focused on deploying and securing game servers inside a Proxmox VE virtual machine. This project gives me practical experience with virtualization, Linux administration, networking, SSH/SCP, Java, troubleshooting, resource management, and security hardening.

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
| Memory | 8 GB |
| Storage | 60 GB virtual disk |
| Disk controller | VirtIO SCSI |
| Networking | VirtIO connected to `vmbr0` |
| Remote administration | OpenSSH |
| Guest integration | QEMU Guest Agent |
| Java | OpenJDK 21 and OpenJDK 25 |

Sensitive infrastructure details such as credentials, public IP addresses, MAC addresses, and router information are intentionally excluded from this repository.

## Architecture

```text
Home Router / Firewall
        |
   Local Network
        |
 Proxmox VE Host
        |
   vmbr0 Bridge
        |
 Ubuntu Server VM
     /       \
Vanilla    Fabric
Server     Modded Server
```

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

## Resource Management

The Ubuntu VM has 8 GB of RAM. Each server can use up to 6 GB of Java heap, so I do not run both servers simultaneously with their current configuration.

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

## Security Plan

The server is being built with security in mind instead of immediately exposing it to the public Internet.

Planned controls include:

- Reserve a stable LAN address through router DHCP
- Configure Ubuntu UFW firewall rules
- Permit only required game-server traffic
- Keep SSH closed to unsolicited Internet traffic
- Never expose the Proxmox management interface directly to the Internet
- Enable a server whitelist
- Configure automatic backups
- Run the server as a managed systemd service
- Harden SSH with key-based authentication
- Evaluate VPN/tunnel access versus direct port forwarding
- Keep Ubuntu, Java, Fabric, and server components patched

## Next Steps

- [ ] Test LAN connectivity from the matching modded client
- [ ] Configure DHCP reservation
- [ ] Configure UFW firewall rules
- [ ] Enable server whitelist
- [ ] Create a systemd service for automatic startup
- [ ] Configure automated world backups
- [ ] Configure SSH key authentication
- [ ] Determine secure remote-player access method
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
- Java runtime management
- Fabric server deployment
- Dependency troubleshooting
- Log analysis
- CPU and memory resource planning
- Firewall and remote-access planning
- Attack-surface reduction
- Technical documentation

## Security Note

Passwords, authentication keys, public IP addresses, MAC addresses, router credentials, and other sensitive environment-specific values are intentionally not published in this repository. Modpack files are also not redistributed through this repository.

## Project Status

**In progress.** The original vanilla server and the separate Fabric-based modded server have both been successfully deployed. The Fabric server is operational on Minecraft 1.21.1 using Fabric Loader 0.18.4 and Java 21. LAN client testing, security hardening, automated startup, backups, and secure remote-player access are the next phases of the project.
