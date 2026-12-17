# Run all the tools at once

**Mac (zsh) and Windows (PowerShell)**

This guide explains the three ways to run every Cerberus tool in one go, and what to pick for each purpose.

| Way | What it runs | Public sites? | Metasploit | When to use it |
|---|---|---|---|---|
| **A. Local lab, one plan** (`all`) | Nmap, then sqlmap, then Metasploit, one after another | No | Simulated | Learning, or checking the setup |
| **B. Local lab, at the same time** (`parallel`) | The same three tools as separate engagements at once | No | Simulated | Showing that they can run together |
| **C. Full run** (`run_all_tools.py`) | Nmap and sqlmap on approved public targets, plus real Metasploit on loopback, all at once | **Yes** (limited) | **Real** | Getting a fresh real capture |

Plus the **demo** (`run_everything.py`), which runs the local lab and the no-database tests in one command, and the public step only with `--include-public`.

> **Rules:** public runs use daily limits (Nmap: the operator allows about 12 per day and Cerberus stops at 10 per rolling 24 hours; sqlmap: 6). Run way C only when you need a fresh capture. Nothing is saved to your app database by these runs. The Metasploit password must never go into chat.

## 1. Before you start (all ways)

1. Open the project folder in VS Code and open **Terminal → New Terminal**.
2. Check the project Python is there:

**Mac (zsh):** `ls backend/.venv/bin/python`

**Windows (PowerShell):** `Test-Path .\backend\.venv\Scripts\python.exe`

**Step 3.** Tell Cerberus where sqlmap is (needed for A, B and C):

**Mac (zsh):**

```zsh
export SQLMAP_PATH="$(command -v sqlmap)"
```

**Windows (PowerShell):**

```powershell
$env:SQLMAP_PATH = "$HOME\sqlmap\sqlmap.py"
```

## 2. Way A: one plan, one tool after another

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/live_tests/beginner_tools_lab.py all
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\live_tests\beginner_tools_lab.py all
```

**Expect:** three `PASS` lines (Nmap, sqlmap, simulated Metasploit), the label `SIMULATED` for Metasploit, and `DONE`.

## 3. Way B: three engagements at the same time

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/live_tests/beginner_tools_lab.py parallel
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\live_tests\beginner_tools_lab.py parallel
```

**Expect:** the same three `PASS` lines. The three runs overlap in time on the same temporary local target. Results are not shared between them.

## 4. Way C: full run, real tools at the same time

**Before you start:** start the Metasploit daemon in its own window (see the Metasploit guide, section 2), then set the password for this terminal.

**Mac (zsh):**

```zsh
export MSF_RPC_PASSWORD="YOUR_STRONG_PASSWORD"
./backend/.venv/bin/python scripts/live_tests/run_all_tools.py --confirm-public-tests
```

**Windows (PowerShell):**

```powershell
$env:MSF_RPC_PASSWORD = "YOUR_STRONG_PASSWORD"
.\backend\.venv\Scripts\python.exe scripts\live_tests\run_all_tools.py --confirm-public-tests
```

This starts three engagements together:

| Engagement | Target | Limit |
|---|---|---|
| Nmap | `scanme.nmap.org`, ports 22, 80, 443 | Operator allows about 12 per day; Cerberus stops at 10 per rolling 24 hours |
| sqlmap | SekuMart product page, parameter `id` only | 6 per 24 hours |
| Metasploit | A temporary listener on `127.0.0.1` | Loopback only |

**Expect:** `nmap: CAPTURED`, `sqlmap: CAPTURED`, `metasploit: CAPTURED`. The results are saved to `docs/all_tools_result/run-all-tools.json` and `docs/real_results.json`.

The command refuses to start without `--confirm-public-tests`. Targets cannot be typed on the command line.

## 5. The demo: one command for the local steps

**Mac (zsh):**

```zsh
./backend/.venv/bin/python scripts/demo/run_everything.py
```

**Windows (PowerShell):**

```powershell
.\backend\.venv\Scripts\python.exe scripts\demo\run_everything.py
```

It runs Step 1 (the local lab, all three tools), Step 2 (the 228 no-database tests), and prints a summary. Step 3 (public sites and real Metasploit) is skipped unless you add `--include-public`.

Wrapper files: `zsh scripts/demo/run-vscode-tools-test.sh` (Mac) and `powershell -ExecutionPolicy Bypass -File scripts\demo\run-vscode-tools-test.ps1` (Windows).

## 6. Reading the summary

| Status | Meaning |
|---|---|
| `PASS` / `CAPTURED` | The real tool ran and returned a recognizable result |
| `FAIL` / `FAILED` | Something went wrong. The line above it says what |
| `SKIP` | Not run. The reason is printed next to it |
| `SIMULATED` | The fake Metasploit response. Not a real scan |

A `SKIP` is not a pass. A `FAIL` is not proof that a site is secure or insecure.

## 7. Troubleshooting

| You see | Fix |
|---|---|
| `sqlmap executable is missing` | Set `SQLMAP_PATH` (section 1) in the same window. |
| `metasploit: FAILED` with a connection error | The daemon is not running, or its port is not `55553`. |
| `metasploit: FAILED` with an authentication error | The password does not match the `-P` value of the daemon. |
| `public tests require --confirm-public-tests` | Add the flag. |
| Daily limit reached | Wait 24 hours. The command stops before it scans. |

## 8. Where the results go

| File | What it holds |
|---|---|
| `docs/all_tools_result/run-all-tools.json` | The latest full run (way C) |
| `docs/real_results.json` | All saved public and local results, labelled |
| `docs/real result.pdf` | The real-results PDF, built from `real_results.json` |
| `Real results/output only.pdf` | The output of the runs, for reading |

Local runs (A, B and the demo) do not change `real_results.json`.
