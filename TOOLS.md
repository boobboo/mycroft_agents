# Riverdale Homelab — Host Inventory

## Linux Hosts (SSH via rv_riverdale)
| Host | Services |
|------|----------|
| rvlabagent02 | OpenClaw gateway (this host, Hyper-V on rvlabnode04) |
| rvlabagent01 | Legacy VM (Proxmox on rvlabnode99), scripts/files |
| rvlabnode99 | Proxmox hypervisor |
| pihole | DNS (Pi-hole) |
| docker | Portainer, containers |
| rvhomeha01 | Home Assistant (HAOS) |
| ntfy | Push notifications |
| uptimekuma | Uptime monitoring |
| nginxproxymanager | Reverse proxy (NGINX PM) |
| n8n | Workflow automation |

## Windows Hosts (WinRM via rv_riverdale)
| Host | Port | Notes |
|------|------|-------|
| RVLABNODE04 | 5985 (HTTP) | RTX 3090, LM Studio (Gemma 4 26B), API on port 1234 |
| RVLABNODE05 | 5986 (HTTPS) | — |
| Others (×3) | 5985 (HTTP) | — |

## SAP Systems
| SID | Type | Access |
|-----|------|--------|
| A4H | ABAP + HANA (Docker on rvlabagent01) | sapcontrol inside container |

## Key Services
- Bitwarden CLI: `bw` (prefix: `riverdale-`)
- Home Assistant: https://homeassistant.riverdale.me.uk
- Proxmox: https://rvlabnode99:8006

## Note
IP addresses are resolved via local DNS / /etc/hosts on rvlabagent02.
They are intentionally excluded from this file as the repo is public.
