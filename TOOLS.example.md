# [Lab Name] — Host Inventory

> Copy this file to `TOOLS.md` and fill in your infrastructure details.
> `TOOLS.md` is gitignored — it stays on the machine and is never committed.

## Agent Runtime

| Item | Value |
|------|-------|
| Agent host | [hostname] ([hypervisor type] VM on [physical host]) |
| IP | [ip address] |
| OS | [os and kernel] |
| vCPUs | [count] |
| RAM | [size] |
| OS user | [agent user] |
| Repo path | [absolute path] |
| OpenClaw version | [version] |
| Gateway | [address] |
| systemd service | [service name] |

## LLM

| Item | Value |
|------|-------|
| Host | [hostname] |
| GPU | [model and VRAM] |
| Model | [model name] |
| Runtime | [LM Studio / Ollama / vLLM / etc.] |
| Endpoint | [url] |
| Recommended context | [token count] |

---

## Linux Hosts (SSH)

```
ssh -i ~/.ssh/[keyname] [user]@<hostname>
```

| Host | IP | Role | Risk | Notes |
|------|----|------|------|-------|
| [hostname] | [ip] | [role] | Low/Medium/HIGH | [operational notes] |
| [hostname] | [ip] | [role] | Low/Medium/HIGH | [operational notes] |

### Risk Levels
- **LOW** — safe to experiment, limited blast radius
- **Medium** — service impact possible, confirm writes
- **HIGH** — production or infrastructure-critical, extreme care required

### Per-Host Operational Notes

**[host]** — [key things the agent needs to know before operating]

---

## Windows Hosts (WinRM)

| Host | Port | Role | Risk | Notes |
|------|------|------|------|-------|
| [hostname] | [port] | [role] | [risk] | [notes] |

---

## Application Systems

### [System 1]

| Item | Value |
|------|-------|
| SID / Name | [identifier] |
| Type | [system type] |
| Instance(s) | [instance numbers and users] |
| Container / Host | [where it runs] |
| Health check | [url or command] |
| Startup time | [duration and order] |

---

## Smart Home / IoT (if applicable)

| Item | Value |
|------|-------|
| Platform | [Home Assistant / etc.] |
| URL | [url] |
| MCP endpoint | [url] |
| Key devices | [summary] |

---

## Monitoring

| Tool | Purpose | Notes |
|------|---------|-------|
| [tool] | [what it monitors] | [notes] |

---

## Notification Routing

| Channel | Via | Priority |
|---------|-----|----------|
| [channel] | [bot/app] | Primary / Secondary |

---

## Credential Store

### Naming Convention
All credentials use prefix: `[prefix]-`

| Pattern | Example | Use |
|---------|---------|-----|
| `[prefix]-ssh-<host>` | `[prefix]-ssh-[host]` | SSH credentials |
| `[prefix]-<service>` | `[prefix]-[service]` | Service credentials |

### Credential Retrieval

```bash
[tool] get password "[prefix]-<item-name>"
[tool] get totp "[prefix]-<item-name>"
```

### Rules
- Never hardcode credentials in skills, scripts, or repo files
- Never log credential values
- Never commit files containing credentials
- Pre-commit hooks catch accidental leaks
