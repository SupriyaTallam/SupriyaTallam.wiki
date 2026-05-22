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
```

---

## TOPIC 2: `grep` — All Flags, Regex, and Pipelines

### Core Concept & Internal Mechanics
`grep` uses the POSIX BRE (Basic Regular Expression) engine by default. It reads input line-by-line, applies the regex against each line buffer, and writes matching lines to `stdout`. `grep` is strictly **single-pass**—it reads each line exactly once. `grep -r` traverses the directory tree using `opendir`/`readdir` system calls and forks no child processes, executing as a single-process recursive descent.

> **Performance Note:** GNU `grep` uses the Boyer-Moore-Horspool string search algorithm for fixed strings (`grep -F`), which executes at $O(n/m)$ time complexity. This is significantly faster than regex for literal pattern matching. When scanning gigabytes of log files for a fixed error code like `"ORA-01555"`, always prefer `grep -F`.

### Missing Gaps & Deep Extensions

| Flag | Meaning | Production Use Case |
|---|---|---|
| `-r` | Recursive directory search | Scan all logs under `/var/log/etl/` |
| `-i` | Case-insensitive | Match `ERROR`, `error`, `Error` in mixed logs |
| `-n` | Show line numbers | Identify exact line in a 500K-line CSV with bad data |
| `-v` | Invert match (exclude pattern) | Strip comment lines (`#`) from config files |
| `-l` | Print only matching filenames | Find which log files contain `ORA-` errors |
| `-c` | Count matching lines | Count errors per log file |
| `-w` | Whole-word match | Match `ERROR` but not `ERRORCODE` |
| `-A N` | N lines **after** match | Get context after an error line |
| `-B N` | N lines **before** match | Get context before an error line |
| `-C N` | N lines before AND after | Full error context block |
| `-E` | Extended regex (ERE) | Use `+`, `?`, `\|` without escaping |
| `-P` | Perl-compatible regex (PCRE) | Use lookaheads, named groups |
| `-F` | Fixed string (no regex) | Fastest scan for literal strings |
| `-o` | Print only the matched part | Extract just the timestamp from a log line |
| `--include`| Limit to file patterns | `grep -r --include="*.log" "ERROR"` |
| `--exclude`| Exclude file patterns | Skip `.gz` compressed archives |
| `-m N` | Stop after N matches | First-error-only alerting |
| `-q` | Quiet mode (exit code only) | Use in `if grep -q "FAIL" logfile; then ...` |

### Production Edge Cases, Pitfalls & Optimization Flags
*   **Binary file false negatives:** `grep` by default skips binary files or outputs `"Binary file X matches"`. Use `grep -a` (treat binary as text) to suppress this. This is critical when scanning fixed-width EBCDIC-converted data files.
*   **Regex anchoring trap:** `grep "ERROR"` matches `"ERRORCODE"` and `"SENDERROR"`. In a trade log where `"ERRORCODE=0"` means success, this produces false positives. Use `grep -w "ERROR"` or explicit space padding like `grep " ERROR "`.
*   **Newline in patterns:** `grep` is line-oriented by default; patterns cannot span multiple lines. Use `pcregrep -M` or `awk` for multi-line block pattern matching.
*   **Performance on 10GB+ logs:** `grep -F` on a 10GB log runs 3x to 5x faster than equivalent regex engines. For parallel scanning across files, pair with GNU parallel: `parallel grep -F "FATAL" ::: /var/log/etl/*.log`.

### Concrete Example / Coding Scenario
**Scenario:** Find all lines in any `.log` file under `/var/log/etl/` containing `"FATAL"` or `"ORA-"` errors, showing the file name, line number, and 2 lines of padding context. Then, generate a count of total errors sorted by frequency.

```bash
# Step 1: Find with context
grep -rn -E "FATAL|ORA-[0-9]+" \
     --include="*.log" \
     -C 2 \
     /var/log/etl/

# Step 2: Count errors per file (no context lines)
grep -rc -E "FATAL|ORA-[0-9]+" \
     --include="*.log" \
     /var/log/etl/ \
  | sort -t: -k2 -rn \
  | head -10

# Step 3: Alert if any FATAL found (exit-code driven, no output noise)
if grep -rq -F "FATAL" --include="*.log" /var/log/etl/; then
    echo "FATAL errors detected — notifying ops team"
    # /opt/etl/send_alert.sh
fi
```

---

## TOPIC 3: `awk` — Field Extraction, Transformations, Arithmetic

### Core Concept & Internal Mechanics
`awk` is a complete Turing-complete programming language structured around a **record-and-field model**. It reads input one record at a time (default record separator `RS` is `\n`) and splits each record into fields using the field separator (`FS`, default is any continuous whitespace sequence). 

The underlying execution model follows this lifecycle:
```awk
BEGIN { initialization rules }
/pattern/ { action executed per matching record }
END { finalization and reporting }
```
`awk` builds an internal symbol table for variables and streams data sequentially without loading the full file into memory. Field splitting is evaluated lazily, occurring only when specific fields (`$1`, `$2`, etc.) are accessed. 

**Built-in Tracking Variables:**
*   `NR`: Total record number processed across the session.
*   `FNR`: Record number relative to the *current* file.
*   `NF`: Total number of fields found in the current record.
*   `FS` / `OFS`: Input / Output Field Separators.
*   `RS` / `ORS`: Input / Output Record Separators.

### Missing Gaps & Deep Extensions

**Field and Record Separators:**
```bash
# Multi-character field separator (pipe-delimited files common in finance)
awk -F'|' '{print $3, $7}' trades.dat

# Tab-separated files
awk -F'\t' '{print $1, $4}' settlements.tsv

# Set output field separator to comma (convert pipe-delimited format to CSV)
awk 'BEGIN{FS="|"; OFS=","} {print $1,$2,$3,$4}' trades.dat

# Multi-char record separator (paragraph mode: blank line acts as record boundary)
awk 'BEGIN{RS=""} {print NR, $0}' multiblock.txt
```

**Conditionals and Filtering Logic:**
```bash
# Print only rows where price > 1000 (column 5)
awk -F',' '$5 > 1000 {print $0}' trades.csv

# Print rows where status (col 3) is NOT "SETTLED"
awk -F',' '$3 != "SETTLED" {print NR, $0}' trades.csv

# Pattern match on a specific field using anchored regular expressions
awk -F',' '$4 ~ /^EQUITY/ {print $1, $2, $4}' trades.csv
```

**Arithmetic Aggregation (Crucial for ETL Data Validation):**
```bash
# Sum column 5 (trade value) and print total at finalization
awk -F',' '{sum += $5} END {print "Total trade value:", sum}' trades.csv

# Count records per category (column 3) using associative arrays
awk -F',' '{count[$3]++} END {for (cat in count) print cat, count[cat]}' trades.csv

# Compute average price per product category
awk -F',' '{sum[$2]+=$5; cnt[$2]++} END {for (p in sum) print p, sum[p]/cnt[p]}' sales.csv
```

**Multi-File Joins Using NR and FNR:**
```bash
# Join two files on key column 1 (file1 = static lookup table, file2 = streaming transactional data)
# NR==FNR conditional evaluates to true ONLY while processing the first file
awk -F',' 'NR==FNR {map[$1]=$2; next} {print $0, map[$1]}' lookup.csv data.csv
```

**Header Skipping Mechanics:**
```bash
# Skip file header line (evaluate only when NR > 1)
awk -F',' 'NR > 1 {print $2, $5}' trades.csv

# Print only the file header line
awk 'NR==1' trades.csv
```

### Production Edge Cases, Pitfalls & Optimization Flags
*   **Floating-point precision limits:** `awk` tracks numbers using standard C double-precision floating-point formats internally. For sensitive financial calculations (such as cross-currency trade balance summations), accumulated rounding errors across millions of streaming rows can manifest as real variances. Use Python's `decimal.Decimal` module or database-level `NUMERIC(18,4)` types for final accounting aggregations; restrict `awk` to initial row-level routing or filtering.
*   **Field count variation:** If a record contains a missing or malformed delimiter, `NF` will drop below the expected schema structure. Always implement structural checks before processing variables: `awk -F',' 'NF != 10 {print NR, "Malformed schema layout:", $0}' trades.csv`.
*   **Embedded delimiters within quoted fields:** Standard `awk -F','` splits lines naively and will fail if a column contains nested commas inside text quotes (e.g., `"Smith, John"`). For robust RFC 4180 CSV compliance, parse using Python's native `csv` library or `csvkit`.
*   **Associative array memory footprints:** Storing high-cardinality keys like `count[$trade_id]++` will consume significant system RAM across large files. If processing over 50 million unique keys, sort the input file by the tracking field first, then use a state-retained streaming `awk` script to aggregate sequential rows using $O(1)$ memory.

### Concrete Example / Coding Scenario
**Scenario:** A pipe-delimited settlement file contains the schema: `trade_id|desk|currency|notional|status`. Generate a processing script to:
1. Identify and extract all non-`SETTLED` records.
2. Aggregate the total pending notional value grouped by trading desk for `PENDING` states.
3. Generate a distinct record count grouped by transaction currency.

```bash
#!/bin/bash
FILE="settlements.dat"

echo "=== Non-SETTLED Records ==="
awk -F'|' 'NR>1 && $5 != "SETTLED" {print $1, $2, $5}' "$FILE"

echo ""
echo "=== Pending Notional Per Desk ==="
awk -F'|' 'NR>1 && $5 == "PENDING" {pending[$2] += $4}
     END {for (desk in pending) printf "%-20s %15.2f\n", desk, pending[desk]}' "$FILE" \
  | sort -k2 -rn

echo ""
echo "=== Record Count Per Currency ==="
awk -F'|' 'NR>1 {ccy[$3]++}
     END {for (c in ccy) print c, ccy[c]}' "$FILE" \
  | sort -k2 -rn
```

---

## TOPIC 4: `chmod` — Permission Arithmetic & Special Bits

### Core Concept & Internal Mechanics
Linux filesystems store access rights as a 12-bit mode field inside the object's inode structure. The primary 9-bit permissions handle standard User, Group, and Other privileges across Read, Write, and Execute combinations mapped via octal equivalents:
*   `r` = 4 ($100$ binary)
*   `w` = 2 ($010$ binary)
*   `x` = 1 ($001$ binary)

| Octal | Symbolic | System Behavior | Enterprise Finance Use Case |
|---|---|---|---|
| `755` | `rwxr-xr-x` | Owner: full access; Group/Others: read and execute | ETL bash scripts called by generic system service accounts |
| `644` | `rw-r--r--` | Owner: read/write; Others: read-only access | Static environment configuration files and raw incoming data feeds |
| `600` | `rw-------` | Owner only: read and write privileges | Private decryption keys and direct database access token files |
| `700` | `rwx------` | Owner only: complete execution and modification | Dynamic scripts processing embedded cleartext connections |
| `777` | `rwxrwxrwx` | Global permissions: read, write, execute | **Strictly banned in bank production environments (SOX/Audit violation)** |
| `400` | `r--------` | Owner only: absolute read-only | Immutable master historical reference tables after batch closing |
| `444` | `r--r--r--` | Global permissions: absolute read-only | Final ledger reporting outputs posted to broad application consumers |

### Missing Gaps & Deep Extensions

**Special Permission Bits (High 3 Bits Above Standard Modes):**

| Bit Component | Octal Value | System Designation | Functional Behavioral Effect |
|---|---|---|---|
| SUID | `4xxx` | Set User ID | Process runs under the security context of the file **owner**, not the caller. |
| SGID | `2xxx` | Set Group ID | On directories: files created inside inherit the parent directory's group ownership. |
| Sticky | `1xxx` | Sticky Bit | On directories: file deletion is restricted to the explicit owner of that specific file. |

```bash
# Set SUID execution (binary tracks owner privileges when invoked)
chmod 4755 /usr/local/bin/privileged_etl

# Set SGID on shared processing hubs (ensures all dropped files match 'etl_team' group context)
chmod 2775 /data/etl_output/

# Enable the sticky bit on ingestion landing zones (prevents system users from dropping each other's files)
chmod 1777 /data/shared_staging/

# Symbolic permission mutations (safer execution inside dynamic automation scripts)
chmod u+x script.sh          # Grant execution privileges to the explicit owner only
chmod go-w sensitive.conf    # Strip group and world write privileges
chmod a+r report.csv         # Apply global read permissions across all layers
chmod u=rwx,g=rx,o=r script  # Establish absolute symbolic baseline conditions
```

**`umask` Mechanics:**
`umask` defines the runtime bitmask subtracted from default creation baselines when spinning up new file system components (base reference defaults: files = `666`, directories = `777`). 

When running with a standard enterprise mask of `umask 022`, new files evaluate to `644` and directories to `755`.

```bash
umask        # Return active environment bitmask
umask 027    # Enforce strict policy boundaries: Owner=Full, Group=Read/Execute, Others=No Access
             # Resolves new files to 640 and directories to 750 configurations
```
> **Regulatory Alignment Note:** Corporate financial processing hubs typically require application environments to initialize service processes under a strict `umask 027` configuration to prevent cross-tenant visibility and enforce compliance guidelines (MiFID II / SOX access models).

### Production Edge Cases, Pitfalls & Optimization Flags
*   **The Danger of `chmod -R 777 /data/`:** Running this command sets every plain text row file executable, destroys structural system access boundaries, and creates massive internal security vulnerabilities. **Never execute global wildcards with 777 modes.**
*   **Access Control Lists (ACLs) Precedence:** On active enterprise storage platforms, explicit POSIX ACLs override standard octal `chmod` declarations. An active ACL presence is flagged by a trailing `+` sign on standard `ls -l` permission outputs (e.g., `rw-r--r--+`). Use `getfacl` and `setfacl` to trace advanced permission routing when standard modes fail to explain access bugs.
*   **Network File System (NFS) UID Mapping Realities:** NFS nodes map access permissions based on numerical User IDs (`UID`). If the ETL system account maps to `UID 1001` on an execution node but represents `UID 2001` on the host storage network array, file permission evaluation will break regardless of regular local `chmod` changes.

### Concrete Example / Coding Scenario
**Scenario:** Initialize an enterprise environment deployment folder configuration ensuring proper segregation of a sensitive parameter file, script logic components, and a shared processing directory asset.

```bash
# Secure identity configurations — only the process owner service identity can read the parameters
chmod 600 /etc/etl/db_credentials.conf

# Establish executable properties for the control script while shielding modifications from external components
chmod 755 /opt/etl/run_pipeline.sh

# Force group isolation on processing directory assets via SGID bits
chown root:etl_group /data/etl_output/
chmod 2775 /data/etl_output/

# Trace deployed permissions layout
ls -la /etc/etl/db_credentials.conf
# Expected Output: -rw------- 1 etl_svc etl_group ...

ls -la /data/etl_output/
# Expected Output: drwxrwsr-x 2 root etl_group ... (verify active 's' bit on group block)
```

---

## TOPIC 5: Pipeline Composition, Buffering & Process Internals

### Core Concept & Internal Mechanics
Standard pipelines (`cmd1 | cmd2 | cmd3`) create synchronized processes linked by kernel ring buffers called **anonymous pipes** (configured default sizing on modern Linux nodes is 64KB per instance). 

```
[cmd1 stdout] ---> ( Kernel IPC Pipe Buffer: 64KB ) ---> [cmd2 stdin]
```

The operating system manages data throughput concurrently using standard producer-consumer paradigms at the kernel scheduler level. If downstream consumers process records slower than the upstream speed, the pipe fills, causing the producer to block on `write()` loops or trigger a `SIGPIPE` signal.

Pipeline components execute **concurrently**, not sequentially. In a chain like `tail -f log | grep ERROR | awk '{print $1}'`, all three process blocks are spawned and kept alive simultaneously by the kernel.

#