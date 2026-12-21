# homelab

my personal homelab built on proxmox ve, running self-hosted apps in lxcs, vms, and docker.

this repo documents my journey into homelabbing.

## infrastructure overview

| component | technology |
|---|---|
| hypervisor | proxmox ve |
| hostname | `pve` |
| application containers | docker (not all) |
| remote access | tailscale |

## proxmox environment

the homelab currently runs eight devices on pve.

| id | hostname | type | purpose |
|---:|---|---|---|
| 100 | calagopus | lxc | game server management |
| 101 | jellyfin | lxc | media streaming |
| 102 | immich | lxc | photo and video management |
| 103 | opencloud | lxc | file storage |
| 104 | hermesagent | lxc | ai agent and automation |
| 105 | uppies | lxc | uptime monitoring |
| 106 | homeassistant | vm | home automation |
| 107 | fluxer | lxc | messaging (private messaging for close friends) |

## networking

tailscale is installed individually on guests to provide remote connectivity.

networking documentation will cover network architecture, dns, remote access, and service connectivity.

## services

the homelab currently hosts several self-hosted applications covering:

- game servers (mainly minecraft rn)
- media streaming and management
- photo and video management
- file storage
- home automation
- ai agents and automation
- uptime monitoring
- messaging and communication

## documentation

this repository is organized into the following sections:

| directory | description |
|---|---|
| `docs/` | host setup, networking, and disaster recovery notes |
| `services/` | individual app configs, ports, and troubleshooting notes |
| `scripts/` | maintenance and backup scripts |

