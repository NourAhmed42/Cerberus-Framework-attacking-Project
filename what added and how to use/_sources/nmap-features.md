# Nmap: features and how to use each one

**Mac (zsh) and Windows (PowerShell)**

This guide explains Nmap in Cerberus on its own: what it does, every feature you can use, and the exact steps for each one.

> **Rule:** Nmap in Cerberus scans only the host and ports you approve. It is allowed on **`scanme.nmap.org` only** for public tests (the operator allows about 12 scans per day; Cerberus stops at 10 per rolling 24 hours). For everything else, use the local lab.

## 1. What Nmap does here

Nmap finds open TCP ports on a host, and for open ports it reads the service name and version. Cerberus runs Nmap as a real program, reads its XML output, and turns each open port into a finding.

| Feature | What it does | Default |
|---|---|---|
| Port scan (TCP connect) | Checks each approved port, `-sT -Pn` | Always on |
| Service version | Reads the service name and version, `-sV --version-light` | On |
| Timing | How fast Nmap sends probes, `-T0` (slowest) to `-T5` (fastest) | 4 in the code; the examples use 2 |
| Ports | The list of ports to check | Only ports in scope |
| NSE scripts | Small Nmap checks. Only two are allowed: `banner` and `ssl-cert` | Off |
| Scope check | Refuses any host or port outside the approved scope | Always on |

## 2. Install Nmap

**Mac (zsh):**

```zsh
brew install nmap
nmap --version
```

**Windows (PowerShell):** download the Windows installer from https://nmap.org/download and run it with the default options. Then check it in a new PowerShell window:

```powershell
& "C:\Program Files (x86)\Nmap\nmap.exe" --version
```

## 3. Turn Nmap on (required for Python use)

Nmap is **off by default**. The framework reports "Nmap integration disabled" until you turn it on. Set these for the terminal window you use:

**Mac (zsh):**

```zsh
export NMAP_ENABLED=true
export NMAP_PATH="$(command -v nmap)"
```

**Windows (PowerShell):**

```powershell
$env:NMAP_ENABLED = "true"
$env:NMAP_PATH = "C:\Program Files (x86)\Nmap\nmap.exe"
```

Change the Windows path to where `nmap.exe` is on your computer. Check it with `& $env:NMAP_PATH --version`.

## 4. Feature by feature

### 4.1 Scan the local lab (no internet needed)

This is the safe way to see Nmap work.

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/live_tests/beginner_tools_lab.py nmap
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\live_tests\beginner_tools_lab.py nmap
```

**Expect:** `PASS: real Nmap found the local lab's open port` and a port number that changes each time.

### 4.2 Scan an approved public host (`scanme.nmap.org`)

Use this only when you need a fresh capture. It counts toward the daily limit.

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/live_tests/public_tool_results.py nmap --confirm-public-tests
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\live_tests\public_tool_results.py nmap --confirm-public-tests
```

**Expect:** the open ports 22, 80 and 443. The result is saved to `docs/real_results.json`.

### 4.3 Choose ports and timing from Python

Save this as `nmap_check.py` in the **backend** folder. Change only the values in `config` and `ScopeConfig`, and only for a host you are allowed to scan.

```python
import asyncio
from app.ai_engine.pentest import ExecutionEngine, PentestContext, ScopeConfig, default_registry

async def main():
    engine = ExecutionEngine(registry=default_registry())
    context = PentestContext(
        target="http://scanme.nmap.org/",
        scope=ScopeConfig(
            allowed_targets=["scanme.nmap.org"],
            allowed_ports=[22, 80, 443],
            max_impact="proof_of_concept",
        ),
        config={"nmap_ports": [22, 80, 443], "nmap_timing": 2},
    )
    findings = await engine.execute("nmap_scanner", context)
    for finding in findings:
        print(finding.severity.value, finding.title)

asyncio.run(main())
```

- `nmap_ports`: the ports to check. Only ports listed in `allowed_ports` are used; the rest are dropped.
- `nmap_timing`: 0 to 5. Lower is slower and gentler on the target. Use 2 for public hosts.

Run it (after section 3):

**Mac (zsh):** `./.venv/bin/python nmap_check.py` (from the `backend` folder)

**Windows (PowerShell):** `.\.venv\Scripts\python.exe nmap_check.py` (from the `backend` folder)

### 4.4 Read service versions

Service version is on by default. You get a line per open port, for example `port 22 ssh OpenSSH 6.6.1p1`. The finding metadata contains a `services` list with the port, product and version.

### 4.5 Add a reviewed script (`banner` or `ssl-cert`)

Add `"nmap_scripts": ["banner"]` or `"nmap_scripts": ["ssl-cert"]` to `config` in section 4.3. Only these two names are allowed. Any other script, category name or wildcard is **refused**, and the finding says which script was refused. Intrusive scripts are refused unless the engagement allows FULL impact, which Cerberus does not use for public targets.

### 4.6 Check that out-of-scope targets are refused

Change `target` to a host that is not in `allowed_targets`. Cerberus refuses before Nmap starts, and no packet is sent. This is the safety check working.

## 5. Read the result

Each run gives one finding:

| Field | Meaning |
|---|---|
| Title | `Nmap scan: N open ports on <host>` |
| Severity | `info` (Nmap reports open ports, it does not prove a weakness) |
| `open_ports` | The open ports found |
| `services` | Service name, product and version per port |
| `probed_ports` | The ports Nmap was allowed to check |

A closed or filtered port is not proof the host is secure. It only means Nmap did not see it open at that time.

## 6. Limits

- Public host: `scanme.nmap.org` only. The operator allows about 12 scans per day; Cerberus stops at 10 per rolling 24 hours. Do not scan it repeatedly.
- No exploits and no denial of service. Nmap in Cerberus only reads ports and versions.
- The command refuses to run a public scan without `--confirm-public-tests`.
- The tool output is a point-in-time observation.
- Tested on Linux here. Mac and Windows steps are written but not yet run on those systems.
