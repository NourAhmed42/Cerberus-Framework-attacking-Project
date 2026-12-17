# sqlmap: features and how to use each one

**Mac (zsh) and Windows (PowerShell)**

This guide explains sqlmap in Cerberus on its own: what it does, every feature you can use, and the exact steps.

> **Rule:** sqlmap in Cerberus tests **one approved parameter** on an approved page. For public tests, the only allowed target is the **`id` parameter of SekuMart's product page** (about 6 runs per 24 hours). For everything else, use the local lab. Cerberus only **detects** SQL injection; it never dumps data.

## 1. What sqlmap does here

sqlmap sends test requests to a parameter and checks whether the database reacts to SQL syntax. Cerberus runs sqlmap as a real program, reads the result, and reports one finding per injectable parameter.

| Feature | What it does | Allowed values |
|---|---|---|
| Parameter | Which input to test | Names you list, such as `id` |
| Method | GET (URL) or POST (form) | `GET` or `POST` |
| Level | How many checks to try | 1 to 5 (above 1 needs LIMITED impact) |
| Techniques | Which detection types to use | `B` (boolean) and `E` (error) only |
| Risk | Fixed by Cerberus | Always 1 |
| Delay | Pause between requests | `request_delay`, in seconds |
| Timeout | Maximum time for one scan | `sqlmap_timeout`, in seconds |
| Threads | Parallel requests | Always 1 |
| Scope check | Refuses any URL outside the approved host | Always on |

**Not available, by design:** database dumping, OS commands, file access, stacked queries, time-based tests, and arbitrary sqlmap switches.

## 2. Install sqlmap and turn it on

**Mac (zsh):**

```zsh
brew install sqlmap
export SQLMAP_ENABLED=true
export SQLMAP_PATH="$(command -v sqlmap)"
sqlmap --version
```

**Windows (PowerShell):**

```powershell
git clone --depth 1 https://github.com/sqlmapproject/sqlmap.git "$HOME\sqlmap"
$env:SQLMAP_ENABLED = "true"
$env:SQLMAP_PATH = "$HOME\sqlmap\sqlmap.py"
.\backend\.venv\Scripts\python.exe "$env:SQLMAP_PATH" --version
```

`SQLMAP_ENABLED` is off by default. The `SQLMAP_PATH` setting lasts only for the current terminal window.

## 3. Feature by feature

### 3.1 Test the local lab (no internet needed)

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/live_tests/beginner_tools_lab.py sqlmap
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\live_tests\beginner_tools_lab.py sqlmap
```

**Expect:** `PASS: real sqlmap detected` for the `id` parameter of the lab.

### 3.2 Test the approved public parameter (SekuMart `id`)

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/live_tests/public_tool_results.py sqlmap --confirm-public-tests
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\live_tests\public_tool_results.py sqlmap --confirm-public-tests
```

**Expect:** a finding for `id` (GET), error-based, MySQL. The result is saved to `docs/real_results.json`.

### 3.3 Choose the parameter, level and techniques from Python

Save this as `sqlmap_check.py` in the **backend** folder.

```python
import asyncio
from app.ai_engine.pentest import ExecutionEngine, PentestContext, ScopeConfig, default_registry

async def main():
    engine = ExecutionEngine(registry=default_registry())
    context = PentestContext(
        target="https://sekumart.sekuripy.hr/product.php?id=1",
        scope=ScopeConfig(
            allowed_targets=["sekumart.sekuripy.hr"],
            allowed_ports=[443],
            max_impact="proof_of_concept",
            request_delay=0.25,
        ),
        config={
            "sqlmap_parameters": ["id"],
            "sqlmap_techniques": "BE",
            "sqlmap_level": 1,
            "sqlmap_timeout": 90,
        },
    )
    findings = await engine.execute("sqlmap_scanner", context)
    for finding in findings:
        print(finding.severity.value, finding.title)

asyncio.run(main())
```

Run it after section 2:

**Mac (zsh):** `./.venv/bin/python sqlmap_check.py` (from the `backend` folder)

**Windows (PowerShell):** `.\.venv\Scripts\python.exe sqlmap_check.py` (from the `backend` folder)

### 3.4 Test a form (POST)

Add these to `config` and set `max_impact` to `"limited"` in `ScopeConfig`:

```python
"sqlmap_method": "POST",
"sqlmap_data": "id=1",
```

POST needs LIMITED impact. Use only a form you are authorized to test, with test data.

### 3.5 Use a higher level

`"sqlmap_level": 2` (up to 5) sends more checks. Levels above 1 need LIMITED impact. Use the lowest level that answers your question.

### 3.6 Set a delay and a timeout

- `request_delay` (in `ScopeConfig`): seconds between requests. Use 0.25 or more for public sites.
- `sqlmap_timeout` (in `config`): maximum seconds for one scan. Default 90.

### 3.7 See what is refused

These are refused before sqlmap starts:

- A parameter that is not in `sqlmap_parameters`.
- Techniques other than `B` or `E` (for example `T` time-based or `U` union).
- A level outside 1 to 5.
- Unsafe headers or cookies in the config.
- A redirect to a host outside scope. Cerberus does not follow it.

## 4. Read the result

| Field | Meaning |
|---|---|
| Title | `sqlmap reported SQL injection in <METHOD> parameter '<name>'` |
| Severity | `high` when injection is confirmed |
| CWE | CWE-89 (SQL injection) |
| `parameter`, `method` | Which input was affected |
| `techniques` | The detection type that matched (for example error-based) |
| `dbms` | The database type sqlmap detected |

The finding is a **detection**. It is not a data extraction. Confirm any finding with the site's owner or a proper report before acting on it.

## 5. Limits

- Public target: SekuMart's `id` parameter only. About 6 runs per 24 hours.
- Detection only: no data is read, changed or dumped.
- The output is a point-in-time observation.
- Tested on Linux. Mac and Windows steps are written but not yet run on those systems.
