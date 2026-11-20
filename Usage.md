**Flags**
-------
| Argument | Short | Type | Description |
|----------|-------|------|-------------|
| `--output` | `-o` | `terminal`/`logs`/`both` | Output mode (default: terminal) |
| `--storage` | `-s` | path | Log storage directory (default: ./logs) |
| `--update-gtfobins` | `-upgt` | flag | Download/update GTFOBins database |
| `--del-logs` | `-dl` | `run`/`close` | Delete existing logs |
| `--timeout` | `-t` | flag | Set custom timeout (default: 2 seconds) |
| `--runtime-trace` |  | flag | Run evidence-selected runtime traces after explicit confirmation |
| `--cleanup` | `-c` | flag | Delete all data and uninstall |
| `--update` | `-u` | `run`/`close` | Download and install latest version |
| `--check` | `-chk` | flag | Check current version |
| `--manual` | `-man` | flag | Display help/usage information |
| `--htmlreport` | `-hr` | flag | Save results in HTML file |
| `--pdfreport` | `-pdf` | flag | Save results in PDF file |
| `--csvreport` | `-cr` | flag | Save findings in CSV file |
| `--filepathwalk` | `-fw` | `'x/y/z/'` | Run operations on given filepath |

**Example Commands**
----------
**Check Current Version for Updates**:\
```python slipperypenguin.py --check```

**Update GTFOBins Data Only**:\
```python slipperypenguin.py --update-gtfo```

**Update to Current Version and GTFOBins data and Close**:\
```python slipperypenguin.py --update close```

**Update to Current Version and GTFOBins data and run Basic Scan, JSON logs only**:\
```python slipperypenguin.py --update run --output logs```

**Basic Scan, JSON logs and HTML Report Only**:\
```python slipperypenguin.py --output logs -hr```

**Basic Scan, JSON logs and PDF Report Only**:\
```python slipperypenguin.py --output logs -pdf```

**Basic Scan, JSON logs and CSV Report Only**:\
```python slipperypenguin.py --output logs --csvreport```

**Basic Scan, Outputs in Terminal Only**:\
```python slipperypenguin.py --output terminal```

