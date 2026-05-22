# Exhaustive Interview Preparation Guide: Linux & Shell Scripting
## For Wissen Technology / Morgan Stanley — Round 1

---

## Master Topic Map

| # | Topic | Depth Required |
|---|---|---|
| 1 | `head` / `tail` / `tail -f` | Command flags + production usage |
| 2 | `grep` — all flags & modes | Pattern matching, regex, pipelines |
| 3 | `awk` — field extraction & transformation | Field separators, conditionals, arithmetic |
| 4 | `chmod` — permission arithmetic | Octal notation, special bits |
| 5 | Pipeline composition | Process substitution, `tee`, buffering |
| 6 | BTEQ / Teradata shell patterns | `$path`, `$filename`, variable substitution |
| 7 | Teradata `TRUNCATE` vs `DELETE` | DDL/DML, locking, rollback, performance |
| 8 | `INSERT INTO ... SELECT` loading pattern | Staging table patterns, file-path ingestion |
| 9 | **File processing at scale (10GB+)** | `split`, `sort`, `xargs`, memory-safe processing |
| 10 | **Process & job control** | `nohup`, `&`, `wait`, `kill`, `cron` |
| 11 | **`sed` for ETL transformations** | In-place editing, regex substitution |
| 12 | **`find` for file management** | Timestamp filters, batch operations |
| 13 | **`wc`, `sort`, `uniq`, `cut`** | Data validation pipeline tools |
| 14 | **Shell scripting constructs** | `if/elif`, `for`, `while`, exit codes, traps |
| 15 | **`ssh`, `scp`, `rsync`** | Secure file transfer in bank environments |

---

## TOPIC 1: `head` and `tail`

### Core Concept & Internal Mechanics
`head` and `tail` read from a file descriptor without loading the entire file into memory. They use sequential reads with an internal buffer (default 8KB blocks). 

`tail -f` (follow mode) uses the `inotify` API on Linux. It registers a kernel-level filesystem watch on the inode, meaning it does **not** poll; the kernel pushes notifications, making it extremely efficient for live log monitoring.

`tail -F` (capital F) is distinct from `tail -f`: it follows the **filename**, not the inode. If a log file is rotated (deleted and recreated with the same name), `tail -F` re-opens the new file. `tail -f` would silently stop receiving output because it holds a handle to the old, now-deleted inode.

### Missing Gaps & Deep Extensions

| Flag/Variant | What It Does | Why It Matters in Finance |
|---|---|---|
| `tail -n +5 file` | Output from line 5 onward (skip header) | Skip CSV headers in ETL feeds |
| `tail -c 1024 file` | Last 1024 **bytes** (not lines) | Binary/fixed-width file inspection |
| `tail -F logfile` | Follow by filename (survives log rotation) | Production log rotation via `logrotate` |
| `head -n -5 file` | All lines **except** the last 5 | Strip trailing footers in settlement files |
| `tail --pid=1234 -f log` | Stop following when process 1234 exits | Automatically stop when ETL job completes |

### Production Edge Cases, Pitfalls & Optimization Flags
*   **Log rotation trap:** Using `tail -f` on a rotated log in a cron-monitoring script will silently produce no output. Always use `tail -F` in production monitoring scripts.
*   **Large binary files:** `head`/`tail` on binary files with no newlines will buffer until it finds `\n` or EOF, which can cause the process to appear hung. Use `-c` (byte mode) instead.
*   **NFS-mounted filesystems:** `inotify` does not work over NFS. `tail -f` will silently stall on NFS-mounted log directories (common in bank data center setups where `/var/log` is on shared storage). Workaround: force polling using `tail -f --sleep-interval=1`.

### Concrete Example / Coding Scenario
**Scenario:** An ETL pipeline writes a fixed-format trade confirmation file. The last line is always a trailer record starting with `"TRAIL"`. You need to extract all data lines but skip both the header (`"HEADER"`) and trailer.

```bash
# Skip first line (header) AND last line (trailer)
tail -n +2 trade_confirmations.dat | head -n -1

# Monitor ETL log and auto-exit when the spawning process dies
nohup python3 etl_pipeline.py &
ETL_PID=$!
tail --pid=$ETL_PID -F /var/log/etl/pipeline.log | grep -E "ERROR|WARN|COMPLETE"