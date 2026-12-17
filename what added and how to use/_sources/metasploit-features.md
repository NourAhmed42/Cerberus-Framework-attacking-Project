# Metasploit: features and how to use each one

**Mac (zsh) and Windows (PowerShell)**

This guide explains the Metasploit integration in Cerberus on its own: what it does, each feature, and the exact steps.

> **Rule:** Cerberus uses the real Metasploit daemon (`msfrpcd`) **only on your own computer** (`127.0.0.1`). No public site allows Metasploit testing. Cerberus runs **one reviewed module**, the TCP port scanner. It refuses exploit modules.

## 1. What Metasploit does here

Cerberus connects to `msfrpcd` over RPC, runs the reviewed port-scan module against a loopback address, reads the open ports, and reports them as a finding.

| Feature | What it does | Allowed values |
|---|---|---|
| Module | The Metasploit module to run | Only `auxiliary/scanner/portscan/tcp` |
| Host | The target address | Loopback only (`127.0.0.1` or `::1`) |
| Ports | Which ports to check | Only ports approved in scope |
| Threads | Parallel checks inside Metasploit | `THREADS`, default 10 |
| Timeout | Maximum time per run | `msf_timeout`, default from settings |
| Exploits | Exploit modules | **Refused** |
| Scope check | Refuses any target outside scope | Always on |

## 2. Install and start the real daemon

Metasploit is large (about 1 GB). The beginner lab does **not** need it.

**Mac (zsh):** install Metasploit from Rapid7's installation guide. Then start the daemon in its own terminal window and leave it running:

```zsh
msfrpcd -U msf -P "YOUR_STRONG_PASSWORD" -a 127.0.0.1 -p 55553 -S -n -f
```

**Windows (PowerShell):** `msfrpcd` is usually in the Metasploit `bin` folder. Check the file name in your installation, then:

```powershell
& "C:\metasploit-framework\bin\msfrpcd.bat" -U msf -P "YOUR_STRONG_PASSWORD" -a 127.0.0.1 -p 55553 -S -n -f
```

Replace `YOUR_STRONG_PASSWORD` with your own password. Keep the daemon on `127.0.0.1`. Never share the password in chat.

## 3. Turn it on and give it the password

Set these in the terminal window where you run the Python checks:

**Mac (zsh):**

```zsh
export MSF_ENABLED=true
export MSF_RPC_HOST=127.0.0.1
export MSF_RPC_PORT=55553
export MSF_RPC_PASSWORD="YOUR_STRONG_PASSWORD"
```

**Windows (PowerShell):**

```powershell
$env:MSF_ENABLED = "true"
$env:MSF_RPC_HOST = "127.0.0.1"
$env:MSF_RPC_PORT = "55553"
$env:MSF_RPC_PASSWORD = "YOUR_STRONG_PASSWORD"
```

`MSF_ENABLED` is off by default. The password is read from the environment and is not printed.

## 4. Feature by feature

### 4.1 The simulated check (no daemon needed)

This tests the Cerberus parser only. It is **not** a real Metasploit scan.

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/live_tests/beginner_tools_lab.py metasploit
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\live_tests\beginner_tools_lab.py metasploit
```

**Expect:** `SIMULATED` and `PASS` for parsing the fake response.

### 4.2 The real daemon on a temporary loopback listener

This runs as part of the all-tools command. You do not need to run it alone. See the "Run all tools at once" guide. It starts a temporary listener on `127.0.0.1`, asks the daemon to scan it, and reports the port.

### 4.3 Scan loopback ports from Python

Save this as `msf_check.py` in the **backend** folder. The daemon must be running (section 2) and the settings must be set (section 3).

```python
import asyncio
from app.ai_engine.pentest import ExecutionEngine, PentestContext, ScopeConfig, default_registry

async def main():
    engine = ExecutionEngine(registry=default_registry())
    context = PentestContext(
        target="http://127.0.0.1:80/",
        scope=ScopeConfig(
            allowed_targets=["127.0.0.1"],
            allowed_ports=[22, 80, 443],
            max_impact="proof_of_concept",
        ),
        config={
            "msf_module": "auxiliary/scanner/portscan/tcp",
            "msf_options": {"PORTS": "22,80,443"},
        },
    )
    findings = await engine.execute("metasploit_scanner", context)
    for finding in findings:
        print(finding.severity.value, finding.title, finding.metadata.get("open_ports"))

asyncio.run(main())
```

- `msf_module`: must be `auxiliary/scanner/portscan/tcp`. Any other module is refused.
- `msf_options` `PORTS`: the ports to check. Only approved ports are used.
- `msf_options` `THREADS`: optional, default 10.

Run it:

**Mac (zsh):** `./.venv/bin/python msf_check.py` (from the `backend` folder)

**Windows (PowerShell):** `.\.venv\Scripts\python.exe msf_check.py` (from the `backend` folder)

### 4.4 See what is refused

These are refused before anything runs:

- Any module other than the port scanner. Exploit modules are refused, and the finding says so.
- A host that is not loopback (for example a public address).
- A port that is not in the approved list.
- A missing or wrong password. The run reports failed, not passed.

## 5. Read the result

| Field | Meaning |
|---|---|
| Title | `Metasploit auxiliary/scanner/portscan/tcp: N open ports on 127.0.0.1` |
| `msf_module` | The module that ran |
| `open_ports` | The open ports found |
| Confidence | `high` when a port was found, `medium` when none was |

Metasploit results are **local**. They describe your own listener, not any internet host.

## 6. Limits

- Loopback only. Public Metasploit testing is not permitted by any site Cerberus uses.
- One reviewed module. Exploits are not available.
- The daemon must be running on your computer and must be stopped when you finish (`Ctrl+C` in its window).
- The first console can be slow on a cold start. The default timeout is 60 seconds.
- Tested on Linux with a real daemon. Mac and Windows steps are written but not yet run on those systems.
