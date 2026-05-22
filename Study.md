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

### Missing Gaps & Deep Extensions

**`tee` Pipeline Interception Patterns:**
```bash
# Extract error events while preserving a continuous immutable file copy of matched criteria
tail -f /var/log/etl/pipeline.log \
  | grep -E "ERROR|WARN" \
  | tee /var/log/etl/errors_$(date +%Y%m%d).log \
  | awk '{print "[ALERT]", $0}'

# Utilize the append flag (-a) to keep from blowing away historical logging states
command | tee -a runtime_history.txt | next_command
```

**`xargs` Batch Argument Processing:**
```bash
# Trace delta tracking targets from the past 24 hours and pass into auditing validation blocks
find /data/incoming/ -name "*.dat" -mtime -1 \
  | xargs -I {} sh -c 'echo "Auditing: {}"; awk -F"|" "NF!=10 {print NR}" {}'

# Run scale parallel computing blocks using multi-threaded execution flags (-P configuration)
find /data/feeds/ -name "*.csv" \
  | xargs -P 4 -I {} python3 /opt/etl/validate_feed.py {}
```

**Process Substitution Mechanics:**
Process substitution allows you to pass the stdout of a command into another process as if it were a physical file descriptor asset, bypassing the need for temporary scratch files on disk.

```bash
# Diff two environment database extraction streams on-the-fly without saving temp datasets to disk
diff <(psql -c "SELECT * FROM prod_trades ORDER BY id") \
     <(psql -c "SELECT * FROM staging_trades ORDER BY id")

# Perform stream-level sorting and merge actions without generating disk footprints
join <(sort -k1 file1.csv) <(sort -k1 file2.csv)
```

**Pipeline Buffer Stalls:**
By default, standard `grep` alters its output buffering model depending on the output target: it utilizes efficient line-buffered modes when printing directly to a terminal, but changes to **block-buffered** modes (typically 8KB chunks) when pushing into an anonymous pipe. 

In a stream chain like `tail -f log | grep ERROR | awk ...`, critical alert notifications can stall behind block thresholds. You can force real-time streaming using explicit flush properties:

```bash
# Force immediate line-by-line streaming through the grep filter block
tail -f log | grep --line-buffered ERROR | awk '{print $1}'

# System-level override using stdbuf properties
tail -f log | stdbuf -oL grep ERROR | awk '{print $1}'
```

**Named Pipes (`mkfifo`) Decoupling:**
```bash
# Initialize a stable named pipe asset on the filesystem
mkfifo /tmp/trade_feed

# Initialize a long-running system data producer to feed the pipe in the background
python3 generate_trades.py > /tmp/trade_feed &

# Engage an independent processing task block to extract streaming records asynchronously
awk -F',' '{sum+=$5} END{print sum}' /tmp/trade_feed
```

### Production Edge Cases, Pitfalls & Optimization Flags
*   **Broken Pipe Operations (`SIGPIPE`):** If a downstream consumer finishes execution or closes its input channel early (e.g., using `head -n 10` inside a long data stream), upstream processes attempting to write data will receive a `SIGPIPE` termination signal from the kernel. If your processing relies on standard Python scripts up the chain, wrap loops inside explicit try/except handlers to catch unhandled `BrokenPipeError` crashes.
*   **Pipeline Status Tracking Realities:** Checking standard return status codes via `$?` captures the termination behavior of the **final** command segment in a pipeline. If an early filtering process like `grep` crashes or fails in the middle of a pipe, its exit status will be masked by downstream processes. Always enable bash-level piping visibility arrays using `${PIPESTATUS[@]}` to audit every single stage of execution.
*   **Suppressing Noise via Target Sinks:** Route unwanted diagnostic noise away from tracking logs using file descriptor redirection rules: `command 2>/dev/null`. Consolidate both processing tracking streams using merged redirection flags: `command > execution.log 2>&1`.

---

## TOPIC 6: BTEQ / Teradata Shell Scripting Patterns

### Core Concept & Internal Mechanics
BTEQ (Basic Teradata Query) acts as the native administrative CLI client used to dispatch queries over network layers to Teradata systems via TCP port 1025. 

By default, BTEQ processes discrete SQL transactions independently unless they are wrapped inside explicit multi-statement boundaries via `BT;` (Begin Transaction) and `ET;` (End Transaction) markers. Shell script variable bindings (such as local export definitions) are expanded as raw text literals **at script parse time** before being shipped to the database parser engine.

### Full Production BTEQ Script and Automation Shell Wrapper

Here is a complete, production-grade automation setup including parameter validation and secure credential parsing.

```sql
-- /opt/etl/bteq/bteq_load_trades.btq
-- Master Teradata Processing Control Script

.LOGON ${TDSERVER}/${TDUSER},${TDPASSWORD}

/* Configure Session Parameters */
.SET ERROROUT STDOUT
.SET TITLEDASHES OFF
.SET WIDTH 200
.SET MAXERROR 1

DATABASE ${TDDB};

/* Reset local high-speed target staging tables */
TRUNCATE TABLE stg_trades;

/* Process and cast raw incoming staging fields into structured target formats */
INSERT INTO stg_trades (
    trade_id,
    trade_date,
    desk,
    notional,
    currency,
    status
)
SELECT
    trade_id,
    CAST(trade_date AS DATE FORMAT 'YYYY-MM-DD'),
    desk,
    CAST(notional AS DECIMAL(18,4)),
    currency,
    status
FROM stg_trades_raw;

.IF ERRORCODE <> 0 THEN .GOTO ERRORHANDLER

/* Capture validation properties */
SELECT COUNT(*) FROM stg_trades;

.GOTO END_SCRIPT

.LABEL ERRORHANDLER
.REMARK 'Processing failure encountered. Aborting step.'
.QUIT 12

.LABEL END_SCRIPT
.LOGOFF
.QUIT 0
```

```bash
#!/bin/bash
# /opt/etl/bin/run_bteq_load.sh
# Main Production Automation Wrapper

set -euo pipefail

# Environment Configurations
TDSERVER="tdprod01"
TDUSER="etl_svc"
TDDB="FINANCE_DW"
FEED_PATH="/data/feeds/trades"
FEED_FILE="trades_$(date +%Y%m%d).dat"
LOG_DIR="/var/log/etl"
LOG_FILE="${LOG_DIR}/bteq_trades_$(date +%Y%m%d_%H%M%S).log"

# Safely extract sensitive operational credentials outside of code bases
TDPASSWORD=$(cat /etc/etl/.td_creds)

# Export contextual bounds for explicit BTEQ macro interpolation
export TDSERVER TDUSER TDPASSWORD TDDB
export path="${FEED_PATH}"
export filename="${FEED_FILE}"

echo "[$(date)] Launching BTEQ ingestion track for target: ${FEED_FILE}" | tee -a "${LOG_FILE}"

# Structural validation: Ensure the source data file exists and contains valid data payload size
if [[ ! -s "${FEED_PATH}/${FEED_FILE}" ]]; then
    echo "CRITICAL: Target ingestion file asset missing or blank: ${FEED_PATH}/${FEED_FILE}" >&2
    exit 1
fi

# Invoke the BTEQ scripting engine
bteq < /opt/etl/bteq/bteq_load_trades.btq >> "${LOG_FILE}" 2>&1
BTEQ_RC=$?

if [[ ${BTEQ_RC} -ne 0 ]]; then
    echo "[$(date)] CRITICAL: BTEQ automation sequence threw error exception code: ${BTEQ_RC}. Review system track: ${LOG_FILE}" >&2
    exit ${BTEQ_RC}
fi

echo "[$(date)] Operational ingestion tracks finalized successfully."
```

### Teradata Mass Extraction Ingestion Matrix

| Native Utility Component | Target Structural Use Case | Optimum Load Scale Boundaries | Supports SQL Conditional Processing (`WHERE` / `JOIN`) | Active Table Lock Constraints Applied |
|---|---|---|---|---|
| **BTEQ** | Fine transactional DML processing, structural scripts, small updates | Up to ~100,000 distinct tracking rows | **Yes** (Supports full ANSI SQL capabilities) | Targeted row-level locking patterns |
| **FastLoad** | Mass baseline array ingestion into clean, empty database tables | Tens of millions to billions of rows | **No** (Accepts raw stream arrays only) | High-priority global table exclusive locks |
| **MultiLoad** | Complex batch updates/deletions across populated production tables | Hundreds of millions of records | **Yes** (Executes high-speed parallel mutations) | Structural table-level utility locks |
| **TPT** (Parallel Transporter) | Modern unified modular framework for enterprise big data flows | Multi-billion row datasets | **Yes** (Via distinct filtering operator modules) | Dynamically configurable by driver type |

---

## TOPIC 7: `TRUNCATE` vs `DELETE` vs `DROP` — Structural Database Deep Dive

### Core Concept & Internal Mechanics

| Evaluation Attribute | `DELETE` Operations (Standard DML) | `TRUNCATE` Actions (High-Speed DDL) | `DROP` Operations (Structural Schema DDL) |
|---|---|---|---|
| **Architectural Class** | Data Manipulation Language (DML) | Data Definition Language (DDL) | Data Definition Language (DDL) |
| **Transaction Logging** | Individual row images recorded in the undo/redo log | Minimal tracking (tracks page/extent deallocations only) | Minimal system catalog updates |
| **Trigger Propagation** | Automatically fires all configured row-level triggers | Skips operational database triggers completely | Skips operational database triggers completely |
| **Rollback Support** | **Fully supported** via transaction log playback | **Not supported** in most relational engines (e.g., Teradata) | **Not supported** (Immediate system commit) |
| **Resource Speed** | $O(n)$ where $n$ scales with individual row depth | $O(1)$ constant time execution | $O(1)$ constant time execution |
| **Storage Allocation** | Retains storage bounds (High-Water Mark is unaffected) | Resets storage extents and clears High-Water Mark points | Deletes table space and structures entirely from catalogs |

### Advanced Production Storage Strategy
In high-throughput corporate warehouses (like Oracle, DB2, or PostgreSQL), running a clean `DELETE FROM large_table` leaves the internal table **High-Water Mark (HWM)** at its peak historical level. 

Subsequent full-table analysis runs will continue to read every block up to that historical HWM, even if the table contains zero active rows. Using `TRUNCATE` resets the HWM back to zero, releasing storage blocks directly back to the database tablespace pool.

```sql
-- CRITICAL ETL ERROR: This will bloat transaction logs, freeze tables, and degrade downstream queries
DELETE FROM stg_trades_raw;

-- PERFORMANCE CORRECT: Constant-time data execution that clears storage extents immediately
TRUNCATE TABLE stg_trades_raw;

-- Advanced Workaround: How to emulate conditional TRUNCATE behavior (since TRUNCATE doesn't support WHERE clauses)
CREATE TABLE stg_trades_keep AS 
  SELECT * FROM stg_trades_raw WHERE status = 'PENDING';

TRUNCATE TABLE stg_trades_raw;

INSERT INTO stg_trades_raw SELECT * FROM stg_trades_keep;
DROP TABLE stg_trades_keep;
```

---

## TOPIC 8: Processing 10GB+ Files on Constrained System RAM

### High-Volume Text Slicing Patterns via `split`
```bash
# Fragment a multi-gigabyte data file by line count boundaries (e.g., 100,000 lines per segment)
split -l 100000 trades_10gb.dat /data/chunks/trades_chunk_
# Generates partitioned assets: trades_chunk_aa, trades_chunk_ab, etc.

# Partition data files by strict chunk sizing rules (e.g., 500MB blocks) with numerical extensions
split -b 500m trades_10gb.dat /data/chunks/chunk_ --suffix-length=4 --numeric-suffixes

# Partition file streams while retaining native extensions
split -l 100000 --additional-suffix=.csv trades.csv /data/chunks/trades_

# Distribute work fragments across an 8-core CPU layout concurrently via xargs
ls /data/chunks/trades_* | xargs -P 8 -I {} python3 /opt/etl/process_chunk.py {}
```

### Disk-Spilling Merge Sorting Operations via GNU `sort`
```bash
# Utilize GNU Sort's disk-backed external merge-sort to order datasets larger than system memory
# -T: Redirects intermediate swap space to high-speed local arrays (avoids slow NFS pipelines)
# -S: Imposes strict maximum memory boundaries to prevent system Out-Of-Memory (OOM) panics
sort -t',' -k1,1 -k2,2n \
     --temporary-directory=/local/tmp/sort \
     --buffer-size=2G \
     --parallel=4 \
     trades_10gb.csv > trades_sorted.csv

# Pipe output straight to compression utilities to optimize the disk storage footprint
sort --temporary-directory=/local/tmp/sort --buffer-size=2G trades_10gb.csv | gzip > trades_sorted.csv.gz
```

### Rapid Mass Record Validation Metrics via `wc`
```bash
# Stream line count validations instantly without loading chunks into system RAM
wc -l trades_10gb.dat

# High-speed data verification: Ensure actual record counts align with embedded trailer metadata fields
ACTUAL=$(wc -l < trades_10gb.dat)
EXPECTED=$(tail -1 trades_10gb.dat | cut -d'|' -f2) # Assuming trailer syntax formats track total internal rows

if [[ "$ACTUAL" != "$((EXPECTED + 2))" ]]; then # Adjusting for header and trailer line tracking lines
    echo "CRITICAL: Audit mismatch caught. Declared Expected Count: $EXPECTED, Parsed Actual Lines: $ACTUAL" >&2
    exit 1
fi
```

### Constant-Memory Python Data Processing via Generator Functions
```python
import csv
from decimal import Decimal
from collections import defaultdict
from typing import Generator, List, Dict

def process_large_file(filepath: str, chunksize: int = 50_000) -> Generator[List[Dict[str, str]], None, None]:
    """
    Streams multi-gigabyte financial CSV datasets under absolute constant memory boundaries.
    Leverages lazy generator iteration loops to prevent overloading host memory profiles.
    """
    desk_totals: Dict[str, Decimal] = defaultdict(Decimal)
    record_count: int = 0
    error_count: int = 0

    with open(filepath, 'r', newline='', encoding='utf-8') as fh:
        reader = csv.DictReader(fh)
        chunk: List[Dict[str, str]] = []

        for row in reader:
            try:
                # Enforce precise financial rounding definitions during accumulation loops
                notional_val = Decimal(row['notional'])
                desk_totals[row['desk']] += notional_val
                record_count += 1
            except (KeyError, ValueError) as e:
                error_count += 1
                print(f"Malformed data trace caught at row index {reader.line_num}: {e}")
                continue

            chunk.append(row)
            if len(chunk) >= chunksize:
                yield chunk
                chunk = [] # Explicitly purge reference array pointers to release heap memory

        if chunk:
            yield chunk

    print(f"Streaming phase closed. Valid Records: {record_count}, Malformed Records: {error_count}")
    print("Aggregated desk ledger metrics:", dict(desk_totals))

# Driver execution loop pattern
if __name__ == "__main__":
    for batch in process_large_file('/data/trades_10gb.csv'):
        for record in batch:
            pass # Execute target row transformations here
```

---

## TOPIC 9: Process Management & Job Control

### Asynchronous Long-Running Job Tracking
```bash
# Execute tracking jobs in the background, shielded from terminal hangup signals (SIGHUP)
nohup python3 etl_pipeline.py > /var/log/etl/pipeline.log 2>&1 &
ETL_PID=$!
echo "Background operation processing under PID reference: $ETL_PID"

# Concurrently spawn parallel background tracking tracks
python3 load_trades.py &    PID1=$!
python3 load_bonds.py &     PID2=$!
python3 load_fx.py &        PID3=$!

# Monitor background statuses to prevent thread leakages or unmanaged errors
wait $PID1; RC1=$?
wait $PID2; RC2=$?
wait $PID3; RC3=$?

if [[ $RC1 -ne 0 || $RC2 -ne 0 || $RC3 -ne 0 ]]; then
    echo "CRITICAL: Ingestion segment failures tracked. Return Codes: $RC1, $RC2, $RC3" >&2
    exit 1
fi
echo "All target ingestion tracks processed cleanly."

# Enforce clean termination escalation patterns
kill -SIGTERM $ETL_PID       # Request graceful internal application closure
sleep 10
# Audit process state; if still running, escalate to uncatchable kill signals
kill -0 $ETL_PID 2>/dev/null && kill -SIGKILL $ETL_PID 
```

### Idempotency Lock Management via System `trap` Formats
```bash
#!/bin/bash
set -euo pipefail

LOCK_FILE="/var/run/etl_pipeline.lock"
TEMP_DIR="/tmp/etl_$$"

cleanup_env() {
    echo "Executing cleanup sequences..."
    rm -f "$LOCK_FILE"
    rm -rf "$TEMP_DIR"
}

# Bind the cleanup function to all key termination lifecycle conditions
# EXIT handles standard completions; SIGTERM/SIGINT catch active manual system aborts
trap cleanup_env EXIT SIGTERM SIGINT

# Idempotency check: Prevent unsafe concurrent executions of the same job stream
if [[ -f "$LOCK_FILE" ]]; then
    echo "CRITICAL: Execution aborted. Lock file already active at: $LOCK_FILE" >&2
    exit 1
fi
touch "$LOCK_FILE"
mkdir -p "$TEMP_DIR"

# ... Main execution track logic continues here ...
```

### Production Crontab Orchestration Syntaxes
```cron
# Configuration Pattern Guide: Minute | Hour | Day-of-Month | Month | Day-of-Week | Target Command Line

# Execute morning trade load processes at exactly 06:30 AM on every working weekday (Monday through Friday)
30 6 * * 1-5 /opt/etl/run_daily_load.sh >> /var/log/etl/cron.log 2>&1

# Execute validation processing loops every 15 minutes during active market operating windows (08:00 AM - 06:59 PM)
*/15 8-18 * * 1-5 /opt/etl/run_intraday_feed.sh

# Target End-of-Month (EOM) script execution logic: Evaluates dynamically at 10:00 PM to verify if tomorrow transitions to day 01
0 22 28-31 * * [ "$(date -d tomorrow +\%d)" = "01" ] && /opt/etl/month_end.sh
```

---

## TOPIC 10: Stream Editing Transformations via `sed`

### Data Transformation and Normalization Pipelines
```bash
# Substitute delimiters across stream records globally without writing scratch files to storage
sed 's/|/,/g' trades.dat > trades.csv

# Execute in-place file modifications while forcing immediate structural rollback safety backups
sed -i.bak 's/|/,/g' trades.dat

# Cleanse incoming reference configurations by stripping out structural bash comment marks and blank lines
sed '/^#/d; /^$/d' config.ini > config_clean.ini

# Isolate data rows between specific transactional markers
sed -n '/^HEADER/,/^TRAILER/p' feed.dat

# Apply data modifications conditionally to lines matching a pattern
sed '/^TRADE/ s/PENDING/PROCESSING/g' trades.dat

# Mask sensitive asset accounts via regular expressions to comply with financial privacy mandates
sed -E 's/ACC-[0-9]{10}/ACC-XXXXXXXXXX/g' trading_log.txt > trading_log_masked.txt
```

### The Critical SFTP Carriage Return (`\r`) Trap
Data files generated on Windows nodes append a two-character carriage return line ending (`\r\n`). When processed on Linux nodes, standard Unix utilities read the trailing `\r` as a literal data character rather than a newline delimiter. 

This causes silent data corruption, as the `\r` character gets embedded into the final column values during database ingestion. Always strip carriage returns at the absolute entry gate of your data ingestion tracks:

```bash
# Safe, in-place removal of all embedded Windows carriage return artifacts
sed -i 's/\r//g' incoming_windows_feed.dat
```

---

## TOPIC 11: File Management Automation via `find`

```bash
# Filter for data file arrivals matching target names initialized within the past 24 hours
find /data/feeds/ -name "*.dat" -mtime -1

# Identify and purge stale data logs older than 7 days to manage storage utilization thresholds
find /data/archive/ -name "*.dat" -mtime +7 -delete

# Identify file structures exceeding 1GB bounds for data footprint reviews
find /data/ -type f -size +1G -exec ls -lh {} \;

# Execute security audits to catch illegal global world-writable tracking permissions layouts
find /etc/etl/ -type f -perm /o+w -ls # Flagged world-writable files indicate strict compliance failures

# Collect and tally total record lengths across today's incoming file patterns safely using null-delimiters (-print0)
find /data/feeds/ -name "$(date +%Y%m%d)*.dat" -print0 \
  | xargs -0 wc -l \
  | sort -rn
```

---

## TOPIC 12: Data Validation Pipeline Chains (`sort`, `uniq`, `cut`, `wc`)

```bash
# Calculate distribution counts of distinct values inside column index 3 of a pipe-delimited feed
cut -d'|' -f3 trades.dat | sort | uniq -c | sort -rn

# Identify duplicate business tracking keys within column index 1 to catch upstream delivery bugs
cut -d'|' -f1 trades.dat | sort | uniq -d

# Verify primary key uniqueness constraints by comparing total lines against unique line counts
wc -l trades.dat
cut -d'|' -f1 trades.dat | sort -u | wc -l

# Build a comprehensive validation report card entirely using system pipelines
echo "=== File Sanity Metrics ===" ; \
echo "Total Records Processed:         $(wc -l < trades.dat)" ; \
echo "Distinct Business Keys Found:    $(cut -d'|' -f1 trades.dat | sort -u | wc -l)" ; \
echo "Status State Distribution:" ; \
cut -d'|' -f5 trades.dat | sort | uniq -c | sort -rn
```

---

## TOPIC 13: Robust Scripting Architecture Controls

### The Core Baseline: `set -euo pipefail`
Every single production script used in data integration operations must declare this layout configuration immediately below the shebang line:
```bash
set -euo pipefail
```
*   `set -e`: Forces the shell script to abort execution immediately if any independent step or command sequence returns a failure status code.
*   `set -u`: Throws a runtime error if the execution encounters an uninitialized variable, catching script typos (e.g., trying to parse `$FLIEPATH` instead of `$FILEPATH`) before they cause unexpected behavior.
*   `set -o pipefail`: Alters standard pipeline error routing. By default, a pipeline returns the exit status code of its **final** command segment. With `pipefail` enabled, the entire pipeline fails if **any** command segment in the chain encounters an error.

> **Why this matters:** Without `pipefail`, if a database extraction command crashes in the middle of a pipeline like `sql_extract | control_validation > output.dat`, the script will continue executing normally. It logs a success status code while silently processing an empty data payload down the remaining ingestion tracks.

---

## MASTER PRACTICE CHALLENGE — End-to-End Production ETL Automation

**Scenario Interview Specification:** Write a robust, production-ready, idempotent shell automation framework designed to capture, validate, normalize, and ingest a 10GB+ pipe-delimited daily trade tracking feed asset into a Teradata staging engine while providing full traceability and clean error logging throughout execution.

```bash
#!/bin/bash
# ==============================================================================
# Script Name : daily_trade_load.sh
# Objective   : High-Volume Production Ingestion and Teradata Staging Framework
# Compliance  : Stable Idempotency, Clean Memory Tracking, set -euo pipefail
# ==============================================================================
set -euo pipefail

# ==============================================================================
# Environment Configuration Controls
# ==============================================================================
FEED_DIR="/data/incoming"
ARCHIVE_DIR="/data/archive"
PROCESSING_DIR="/data/processing"
LOG_DIR="/var/log/etl"
BTEQ_SCRIPT="/opt/etl/bteq/load_trades.btq"
LOCK_FILE="/var/run/etl_daily_trade.lock"
EXPECTED_COLUMNS=10

TD_SERVER="tdprod01"
TD_USER="etl_svc"
TD_DB="FINANCE_STAGING"

# Dynamically fall back to current system timestamp if no parameters are supplied
FEED_DATE="${1:-$(date +%Y%m%d)}"
FEED_FILE="${FEED_DIR}/trades_${FEED_DATE}.dat"
LOG_FILE="${LOG_DIR}/trade_load_${FEED_DATE}_$(date +%H%M%S).log"

# Globally route all stdout and stderr processing diagnostic output straight into logs
exec >> "$LOG_FILE" 2>&1

log_event() { 
    echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*" 
}

# ==============================================================================
# Idempotency Lock Control Sequences
# ==============================================================================
if [[ -f "$LOCK_FILE" ]]; then
    log_event "CRITICAL PROCESS FAILURE: Unsafe execution aborted. Lock file active at: $LOCK_FILE" >&2
    exit 1
fi

# Set trap to ensure lock cleanups execute under all exit lifecycle paths
remove_lock() {
    rm -f "$LOCK_FILE"
    log_event "System environment tracking locks released."
}
trap remove_lock EXIT SIGTERM SIGINT
touch "$LOCK_FILE"

# ==============================================================================
# Phase 1: Structural File Payload Analysis
# ==============================================================================
log_event "Launching structural validation tracks for data asset target: $FEED_FILE"

if [[ ! -f "$FEED_FILE" ]]; then
    log_event "CRITICAL DATA ENTRY BLINK: Target file structure not found: $FEED_FILE" >&2
    exit 1
fi

if [[ ! -s "$FEED_FILE" ]]; then
    log_event "CRITICAL DATA ENTRY BLINK: Target file structure arrived empty: $FEED_FILE" >&2
    exit 1
fi

TOTAL_ROWS=$(wc -l < "$FEED_FILE")
log_event "Total internal file records counted (including schema tracking arrays): $TOTAL_ROWS"

if [[ $TOTAL_ROWS -lt 3 ]]; then
    log_event "CRITICAL STRUCTURE BLINK: File drops below structural minimum boundaries (Header + Row + Trailer requirement)" >&2
    exit 1
fi

# ==============================================================================
# Phase 2: Stream Cleansing and Schema Compliance Validation
# ==============================================================================
log_event "Cleansing Windows carriage return anomalies from data stream..."
CLEAN_FILE="${PROCESSING_DIR}/trades_${FEED_DATE}_clean.dat"
sed 's/\r$//' "$FEED_FILE" > "$CLEAN_FILE"

log_event "Auditing schema column structural consistency (Expected: $EXPECTED_COLUMNS Columns)..."
BAD_ROWS=$(awk -F'|' -v expected="$EXPECTED_COLUMNS" 'NR>1 && NF != expected {print "Line Number: " NR " | Column Count: " NF}' "$CLEAN_FILE" | head -20)

if [[ -n "$BAD_ROWS" ]]; then
    log_event "CRITICAL SCHEMA ALIGNMENT BREAK: Broken record structures caught inside delivery asset:"
    echo "$BAD_ROWS" >&2
    exit 1
fi
log_event "Schema column validation structural compliance passed."

# ==============================================================================
# Phase 3: Teradata Engine Ingestion Tracking via BTEQ
# ==============================================================================
log_event "Initializing BTEQ data ingestion pipelines into database scope: $TD_DB..."

# Safely wrap internal operational access details outside of code bases
TD_PASS=$(cat /etc/etl/.td_pass)

export TDSERVER="$TD_SERVER"
export TDUSER="$TD_USER"
export TDPASSWORD="$TD_PASS"
export TDDB="$TD_DB"
export feed_file="$CLEAN_FILE"

bteq < "$BTEQ_SCRIPT"
BTEQ_RC=$?

if [[ $BTEQ_RC -ne 0 ]]; then
    log_event "CRITICAL INGESTION TRACK FAILURE: BTEQ engine execution threw error exception code: $BTEQ_RC" >&2
    exit $BTEQ_RC
fi
log_event "Teradata ingestion pipelines updated successfully."

# ==============================================================================
# Phase 4: Archiving and Post-Ingestion Housekeeping
# ==============================================================================
log_event "Compacting data assets for long term archival storage preservation tracks..."
gzip -c "$FEED_FILE" > "${ARCHIVE_DIR}/trades_${FEED_DATE}.dat.gz"
rm -f "$CLEAN_FILE"

log_event "=== BATCH LOADING SEQUENCES STATUS COMPLETE. Total Business Records Ingested: $((TOTAL_ROWS - 2)) ==="
```

---

## Direct Verbal Interview Knowledge Checks

#### Q: What is the operational distinction between `tail -f` and `tail -F`?
`tail -f` binds directly to the specific file handle **inode** asset. If background cleanup scripts execute log rotations (deleting the target asset and creating a fresh one under the same filename), `tail -f` will sit stalled, tracking a stale, dead inode descriptor. 

`tail -F` tracks the explicit **filename** asset. If an underlying file rotation swap happens, it catches the file deletion, waits, and automatically rebinds to the newly spawned file structure matching that name. Always use `-F` for continuous production tracking scripts.

#### Q: Why does running a standard `grep -r "ERROR" /var/log/` occasionally skip target log records?
By default, `grep` will bypass binary files or suppress their contents with a text warning message. If an incoming high-speed data stream contains embedded null bytes or structural binary characters, `grep` will misinterpret the asset as binary data and skip it. 

To override this, pass the `-a` flag to force the engine to process all tracking streams as plain text. Additionally, `grep -r` does not follow symbolic directory links. Pass the `-L` flag to force recursive analysis across symlinked directory layouts.

#### Q: What does `2>&1` represent? Why does token sequencing order matter?
`2>&1` is a file descriptor redirection directive that duplicates standard error output channel 2 into standard output channel 1. 

The evaluation order is processed strictly from left to right. Running `command > audit.log 2>&1` is correct because it maps channel 1 to the log file first, then clones channel 2 to match channel 1's target. 

Running `command 2>&1 > audit.log` breaks intent: it immediately clones channel 2 to point to the current terminal output target, and only then redirects channel 1 to the log file, leaving error logs printing to the screen.

#### Q: What is the precise architectural difference between `TRUNCATE` and `DELETE` within Teradata environments?
`TRUNCATE` is a Data Definition Language (DDL) process that executes in $O(1)$ constant time by adjusting allocation structures inside the file system catalogs. It drops all data space allocations instantly, bypasses internal database triggers, completely releases storage block extents back to the perm space pool, and cannot be rolled back. 

`DELETE` is a standard Data Manipulation Language (DML) row modification process that scales at $O(n)$ time complexity. It logs individual before-and-after row image entries into transactional undo log buffers, fires all active table triggers, modifies indexes step-by-step, and maintains historical table HWM blocks. Always use `TRUNCATE` for clear, high-speed staging table resets in enterprise batch configurations.

#### Q: What processing protections do you establish by initiating scripts with `set -euo pipefail`?
It establishes a strict, bulletproof error-catching environment for automated scripts:
*   `-e` halts script execution immediately if any independent step or command sequence returns a failure status code.
*   `-u` flags and errors out on references to uninitialized variables to catch system typos early.
*   `pipefail` prevents silent data corruption down pipeline chains by ensuring that if an upstream step fails (e.g., a database extraction command), the entire pipeline returns an error, rather than masking the failure with the success status of the final consumer step.

#### Q: If asked to process a 10GB file on an application box restricted to 4GB of RAM, how do you handle it?
You must stream the data line-by-line using constant memory footprint operations ($O(1)$ space complexity). Standard Unix utilities (`awk`, `sed`, `grep`, `cut`) operate on stream records sequentially without loading full file images into system memory. 

If sorting is required, use GNU `sort`, passing the `-S 2G` flag to restrict its memory consumption and forcing it to spill sorted temporary runs out to disk using the `-T` temporary directory flag. 

If processing via Python, leverage generator loops or supply a explicit `chunksize` parameter to `pandas.read_csv()` iterators to avoid causing system Out-Of-Memory (OOM) crashes. For parallel scaling across large files, use `split` to break the data into smaller chunks and process them in parallel using `xargs -P`.

#### Q: Write a compact one-liner pipeline to extract and return aggregate distribution metrics for column 3 of a pipe-delimited data file, sorted by occurrence frequency.
```bash
cut -d'|' -f3 trades.dat | sort | uniq -c | sort -rn
```

#### Q: How can you prevent an automated production shell process from triggering concurrent duplicate execution runs?
Implement system file lock monitoring traps at the startup gate of your automation wrapper scripts. 

The script checks for the presence of an application-specific tracking lock file asset (`if [[ -f "$LOCK_FILE" ]]`). If found, it aborts execution immediately to protect production workflows. If clear, it uses `touch` to claim the lock, and sets up a bash `trap` to ensure the lock file is cleanly purged on `EXIT`, `SIGTERM`, or `SIGINT` lifecycle breaks.

#### Q: What BTEQ directive handles unexpected query execution failures inside processing steps?
Leverage structural condition validation handlers: `.IF ERRORCODE <> 0 THEN .GOTO ERRORHANDLER`. This audits the structural return status flags immediately following database query dispatches. 

Pair this with `.SET MAXERROR 1` configuration baselines at the top of your scripts to force the BTEQ terminal engine to immediately terminate and throw an error code to the parent shell wrapper if any query step fails.

#### Q: What functional behavioral modifications are enforced when setting permissions to `chmod 2775` on an enterprise directory asset?
It configures standard access rights (Owner: Read/Write/Execute `7`, Group: Read/Write/Execute `7`, Others: Read/Execute `5`) while activating the **Set Group ID (SGID)** special bit (`2`). 

When SGID is enabled on a directory, all files created inside it automatically inherit the group ownership of the *parent directory*, rather than matching the primary group of the individual service account that dropped the file. This is crucial for managing shared processing directories where multiple distinct service accounts need to collaborate on file ingestion.

# Master Practice Bank: 50 Advanced Linux & ETL Scenarios (With Solutions)

---

## Part 1: Massive File Processing & Data Wrangling

**1. The Memory Constraint:** You have a 20GB pipe-delimited file and only 2GB of RAM. How do you sort it by the 3rd column numerically without crashing the server?
* **Solution:** Use GNU `sort` with external merge-sort flags. Define a maximum memory buffer (`-S`) and a temporary disk directory (`-T`) so it spills to disk safely without hitting Out-Of-Memory (OOM).
* **Example:**
  
```bash
  sort -t'|' -k3,3n -S 1G -T /data/tmp/ trades_20gb.dat > trades_sorted.dat
  ```

**2. The Needle in the Haystack:** A downstream system failed on record 5,432,199 of a 100GB text file. How do you extract exactly lines 5,432,000 to 5,432,200 instantly without scanning the whole file?
* **Solution:** Use `sed` to print the specific range, but crucially, append a `q` (quit) command immediately after the range ends so `sed` stops reading the remaining 90GB of the file.
* **Example:**
  
```bash
  sed -n '5432000,5432200p; 5432201q' massive_feed.dat > error_window.dat
  ```

**3. Composite Key Deduplication:** A feed file has no primary key. How do you find and remove duplicate rows based on the combination of Column 1 and Column 4?
* **Solution:** Use `awk` with an associative array. Concatenate `$1` and `$4` as the array key. `awk` evaluates the post-increment `!seen[...]++` as true only the *first* time it sees a unique key.
* **Example:**
  
```bash
  awk -F'|' '!seen[$1,$4]++' feed.dat > deduped_feed.dat
  ```

**4. The Malformed Delimiter:** A CSV uses commas as delimiters, but Column 6 contains free-text comments that occasionally include commas inside double quotes. How do you parse this safely?
* **Solution:** Standard `awk -F','` breaks on quoted commas. Use GNU `awk`'s `FPAT` (Field Pattern) variable to define what a field *is* (either non-commas or quoted text), rather than what a separator is.
* **Example:**
  
```bash
  awk -v FPAT='([^,]+)|("[^"]+")' '{print $6}' malformed.csv
  ```

**5. The Zero-Memory Merge:** You have two 50GB sorted feed files. How do you merge them into a single sorted 100GB file without loading them into memory?
* **Solution:** Use the `sort -m` (merge) flag. It assumes the inputs are already sorted and simply zips them together line-by-line using $O(1)$ memory.
* **Example:**
  
```bash
  sort -m -t'|' -k1,1 sorted_A.dat sorted_B.dat > merged_100gb.dat
  ```

**6. The Hidden Gremlins:** A file transfer from a legacy mainframe introduces non-printable control characters (like `^M` and null bytes). How do you strip all non-ASCII characters?
* **Solution:** Use `tr` (translate) with complement (`-c`) and delete (`-d`) flags to remove everything that isn't a standard printable ASCII character or standard whitespace.
* **Example:**
  
```bash
  tr -cd '\11\12\15\40-\176' < mainframe_feed.dat > clean_feed.dat
  ```

**7. Dynamic File Splitting:** You have a master feed of 10 million rows. Column 2 is the "Country Code". Write a one-liner to split this file into separate files named by country code.
* **Solution:** Use `awk` to dynamically evaluate the output filename for each row using redirection inside the `awk` script itself.
* **Example:**
  
```bash
  awk -F'|' '{print $0 >> ($2 "_feed.dat")}' master_feed.dat
  ```

**8. Cross-Column Arithmetic:** Using `awk`, how do you extract only the rows where the value in Column A is strictly greater than the value in Column B, and output the mathematical difference?
* **Solution:** Set a conditional pattern block (`$1 > $2`) and execute the arithmetic in the action block.
* **Example:**
  
```bash
  awk -F',' '$1 > $2 {print $0, "Diff: " $1-$2}' financials.csv
  ```

**9. Streaming Appends:** How do you append a current system timestamp to the end of every row in a 5GB file without rewriting the file to disk twice?
* **Solution:** Use `sed -i` for in-place editing, substituting the end-of-line anchor (`$`) with the delimiter and the evaluated shell date command.
* **Example:**
  
```bash
  sed -i "s/$/|$(date +%s)/" target_feed.dat
  ```

**10. The BOM Trap:** An incoming UTF-8 file has a Byte Order Mark (BOM) at the beginning, causing the first column header to fail DB validation. How do you detect and remove it?
* **Solution:** A UTF-8 BOM consists of the hex bytes `EF BB BF`. Use `sed` to strip these specific bytes only if they appear on the very first line (`1s`).
* **Example:**
  
```bash
  sed -i '1s/^\xEF\xBB\xBF//' input.csv
  ```

---

## Part 2: System Limits, Infrastructure & Debugging

**11. The Zombie File:** You received a `99% full` alert, deleted a 50GB log file, but `df -h` still shows the disk is 99% full. What happened, and how do you fix it?
* **Solution:** The file was deleted from the filesystem index, but a running process still has the file descriptor open. The OS won't release the blocks until the process dies or closes the handle. Find the PID using `lsof`, then restart the service or kill the PID.
* **Example:**
  
```bash
  lsof | grep deleted   # Find the process holding the file
  kill -9 <PID>         # Kill process to release disk space
  ```

**12. Argument List Too Long:** You run `rm /data/temp/*` to clear out 3 million tiny temporary files, but the shell throws "Argument list too long". How do you delete them?
* **Solution:** The shell tries to expand `*` into 3 million strings and passes them to `rm`, exceeding the kernel's `ARG_MAX` buffer. Use `find` with `-delete`, which bypasses the shell argument limit by using underlying `unlink()` system calls.
* **Example:**
  
```bash
  find /data/temp/ -type f -delete
  ```

**13. CPU Pinning:** A background ETL script is suddenly consuming 100% of a CPU core. How do you find the exact line of code or system call causing the bottleneck?
* **Solution:** Use `strace` to attach to the running PID and profile (`-c`) the system calls it is making. This shows exactly what the process is looping on (e.g., failing `read()` calls).
* **Example:**
  
```bash
  strace -p <PID> -c
  ```

**14. File Descriptor Exhaustion:** Your parallel script crashes with "Too many open files". How do you check the limit, identify usage, and fix it?
* **Solution:** Use `ulimit -n` to check the soft limit. Use `lsof` to count active descriptors. To permanently fix, update `/etc/security/limits.conf`.
* **Example:**
  
```bash
  ulimit -n                  # Check limit
  lsof -p <PID> | wc -l      # Check current usage
  ulimit -n 65535            # Temporarily increase for this session
  ```

**15. The Cron Environment Trap:** Your shell script runs perfectly from the terminal, but fails immediately via `cron`. What is the cause and fix?
* **Solution:** `cron` executes in a bare-bones environment. It does not source your `~/.bashrc` or `~/.bash_profile`, meaning `$PATH`, Java homes, and DB variables are missing. Explicitly source your profile at the top of the script.
* **Example:**
  
```bash
  #!/bin/bash
  source ~/.bash_profile
  # rest of script...
  ```

**16. The Locked Resource:** An ETL job hangs because `trades.dat` is locked by another process. How do you find the PID holding the file?
* **Solution:** Use `fuser` or `lsof` to map the file asset directly to the consuming process ID.
* **Example:**
  
```bash
  fuser -v /data/incoming/trades.dat
  ```

**17. The Ghost Port:** A Python data-listener fails to start, claiming Port 8080 is in use, but no obvious process is running. How do you track it down?
* **Solution:** Use `netstat` or `ss` with the `tulpn` flags (TCP, UDP, Listening, Port numbers, Numeric) to map the port to a PID. Requires `sudo` to see processes owned by other users.
* **Example:**
  
```bash
  sudo ss -tulpn | grep :8080
  ```

**18. The OOM Killer:** Your nightly batch job mysteriously vanishes without an error log. Where do you look to prove the Linux Out-Of-Memory (OOM) killer terminated it?
* **Solution:** The kernel logs OOM sacrifices to the system ring buffer. Query it using `dmesg` or check `/var/log/messages`.
* **Example:**
  
```bash
  dmesg -T | grep -i "out of memory"
  ```

**19. Bottleneck Identification:** How can you definitively prove whether your server is currently I/O bound (waiting on slow disks) or CPU bound?
* **Solution:** Use `iostat` or `top`. Look at the `%wa` (IO-wait) metric. If `%wa` is high (e.g., > 30%), the CPU is idling while waiting for the disk. If `%us` (user) or `%sy` (system) is at 99% and `%wa` is 0%, it's CPU bound.
* **Example:**
  
```bash
  iostat -x 1 5   # Run 5 reports, 1 second apart
  ```

**20. Chaos Engineering:** How do you simulate a "Disk Full" scenario for a specific directory to test your script's error handling without affecting the real server?
* **Solution:** Use `fallocate` to instantly create a massive dummy file that consumes the remaining bytes of a test mount, triggering the `No space left on device` error for downstream scripts.
* **Example:**
  
```bash
  fallocate -l 50G /data/test_mount/dummy_filler.img
  ```

---

## Part 3: Grep, Sed, and Pipeline Mastery

**21. The Logical AND:** How do you use `grep` to find lines that contain BOTH "WordA" AND "WordB" in any order?
* **Solution:** Pipe the output of the first `grep` directly into a second `grep`. This acts as a boolean AND operator across the line buffer.
* **Example:**
  
```bash
  grep "WordA" application.log | grep "WordB"
  ```

**22. Multi-line Matching:** How do you search for an error message where the word "Exception" is on one line, and the specific error code is 3 lines below it?
* **Solution:** Use `grep -A` (After) to grab the context block, then pipe that into another `grep` to find the secondary string within that localized block.
* **Example:**
  
```bash
  grep -A 3 "Exception" app.log | grep "ErrorCode: 500"
  ```

**23. Pre-emptive Deletion:** Using `sed`, how do you delete the line *immediately preceding* a line that matches the pattern "ERROR_START"?
* **Solution:** This is a classic advanced `sed` pattern. Read the Next line (`N`), check if the appended pattern matches `\n.*ERROR_START`. If it does NOT, print the first part (`P`). Then delete the first part (`D`) and loop.
* **Example:**
  
```bash
  sed -n 'N;/\n.*ERROR_START/!P;D' trace.log
  ```

**24. JSON in the Shell:** You curl an API and get a JSON response. You don't have `jq` installed. How do you extract the value of the "token" key?
* **Solution:** Use `grep` with PCRE (`-P`) to leverage positive lookbehinds (`\K`). This matches the key but only prints the value.
* **Example:**
  
```bash
  grep -oP '"token"\s*:\s*"\K[^"]+' response.json
  ```

**25. Word Frequency Counter:** Write a pipeline to count the total frequency of every word across 100 text files, ignore case, and print the top 10 most used words.
* **Solution:** Translate all spaces/punctuation to newlines so every word is on its own line. Sort it, use `uniq -c` to count, then numeric sort in reverse.
* **Example:**
  
```bash
  cat *.txt | tr '[:upper:]' '[:lower:]' | tr -cs 'a-z' '\n' | sort | uniq -c | sort -rn | head -10
  ```

**26. Variable Columns:** You have a file where the column count varies (between 5 and 15). Using `awk`, how do you print exactly the *second to last* column of every row?
* **Solution:** Leverage the internal `NF` (Number of Fields) variable dynamically.
* **Example:**
  
```bash
  awk '{print $(NF-1)}' variable_schema.dat
  ```

**27. Single Substitution:** Using `sed`, how do you replace only the *first* occurrence of "DRAFT" with "FINAL" in a file, leaving other occurrences intact?
* **Solution:** Provide an address range. `0,/DRAFT/` applies the substitution only from line 0 up to the very first line where `DRAFT` is matched.
* **Example:**
  
```bash
  sed '0,/DRAFT/s//FINAL/' report.txt
  ```

**28. Regex IP Extraction:** Write a `grep` command to extract all valid IPv4 addresses from a messy web server log.
* **Solution:** Use Extended Regex (`-E`) and the `-o` flag to print ONLY the matched IP string, not the whole line.
* **Example:**
  
```bash
  grep -oE '\b([0-9]{1,3}\.){3}[0-9]{1,3}\b' access.log
  ```

**29. Dual Streaming:** How do you pipe the output of a script into a log file AND simultaneously pipe it into an `awk` command for real-time aggregation?
* **Solution:** Use process substitution `>()` combined with `tee` to clone the stream.
* **Example:**
  
```bash
  ./extract.sh | tee extract.log | awk '{sum+=$5} END{print "Total: " sum}'
  ```

**30. The Hidden Failure:** In `extract.sh | sort | uniq > out.txt`, `extract.sh` fails, but the pipeline returns exit code `0`. How do you capture the failure?
* **Solution:** Enable `set -o pipefail` at the top of your script. Alternatively, check the internal Bash array `${PIPESTATUS[@]}` which stores the exit code of every command in the last pipeline.
* **Example:**
  
```bash
  set -o pipefail
  # OR check later:
  if [ ${PIPESTATUS[0]} -ne 0 ]; then echo "Extract failed"; fi
  ```

---

## Part 4: Job Control, Concurrency, and Shell Automation

**31. Safe Concurrency:** How do you prevent a cron job from starting if yesterday's instance of the exact same script is still running?
* **Solution:** Use the `flock` (file lock) utility to acquire an exclusive lock on a file descriptor. If it fails (`-n` non-blocking), the script exits safely.
* **Example:**
  
```bash
  exec 9>/var/lock/my_etl.lock
  if ! flock -n 9; then
      echo "Previous job still running. Exiting."
      exit 1
  fi
  ```

**32. The "Any" Wait:** You spawn 5 background API jobs. Instead of waiting for ALL of them (`wait`), how do you block the script until *any single one* finishes?
* **Solution:** In modern Bash (4.3+), use `wait -n`. It halts execution until the very next background child process terminates.
* **Example:**
  
```bash
  wait -n
  ```

**33. The Timeout Pattern:** You run a third-party command that occasionally hangs forever. How do you auto-kill it if it takes longer than 300 seconds?
* **Solution:** Prefix the command with the `timeout` core utility. It sends `SIGTERM` if the threshold is breached.
* **Example:**
  
```bash
  timeout 300s ./legacy_extraction_tool.sh
  ```

**34. Secure Credentials:** How do you pass a password to a command-line tool without it showing up in `ps -ef` for other users to steal?
* **Solution:** Never pass secrets as command-line arguments (`-p password`). Export them as environment variables (which aren't visible in `ps`) or read them securely via a file descriptor.
* **Example:**
  
```bash
  export PGPASSWORD=$(cat /secure/.db_pass)
  psql -U etl_user -h db_host -d my_db
  ```

**35. Orphan Prevention:** If your main ETL script is killed via `kill -9`, its background processes keep running as orphans. How do you prevent this?
* **Solution:** Use `trap` to catch standard termination signals and kill the `jobs` list. (Note: `kill -9` cannot be trapped, but `SIGTERM` can). To handle `kill -9`, the safest method is invoking processes in a separate Process Group and killing the group.
* **Example:**
  
```bash
  trap 'kill $(jobs -p)' EXIT SIGINT SIGTERM
  ```

**36. Distributed Execution:** You have 1,000 files and 4 remote Linux servers. Write a command to distribute the workload evenly via SSH.
* **Solution:** Use `xargs` with parallel processing (`-P`), passing a subset of arguments (`-n`) to remote nodes via SSH.
* **Example:**
  
```bash
  cat files.txt | xargs -n 250 -P 4 -I {} ssh etl@server "process_script.sh {}"
  ```

**37. Exponential Backoff:** Write a shell loop that retries a failing `curl` download up to 5 times, waiting 2s, 4s, 8s, 16s between attempts.
* **Solution:** Use a `while` loop that multiplies the `$wait` variable by 2 on every failure cycle.
* **Example:**
  
```bash
  n=0; wait=2
  while [ $n -lt 5 ]; do
      curl -f "[http://api.data](http://api.data)" && break
      sleep $wait
      wait=$((wait*2))
      n=$((n+1))
  done
  ```

**38. Selective Redirection:** How do you run a script so BOTH stdout and stderr go to a log file, but ONLY stderr prints to the terminal?
* **Solution:** Use process substitution. Redirect stdout (`>`) to the log, and redirect stderr (`2>`) to a sub-shell running `tee` which appends to the log and spits back to the terminal's stderr.
* **Example:**
  
```bash
  ./etl_script.sh > run.log 2> >(tee -a run.log >&2)
  ```

**39. Interactive vs. Batch:** How can a script detect if a human is running it (print colored progress bars) or if `cron` is running it (be completely silent)?
* **Solution:** Check if File Descriptor 1 (stdout) is bound to a TTY (terminal) using `[ -t 1 ]`.
* **Example:**
  
```bash
  if [ -t 1 ]; then
      echo -e "\e[32m[+] Running in Interactive Mode\e[0m"
  else
      # Cron mode - silent logging
      exec > /var/log/silent.log
  fi
  ```

**40. Process Pausing:** Your massive sorting job is consuming too much CPU. Instead of killing it, how do you "pause" the process and resume it at 6:00 PM?
* **Solution:** Send the `SIGSTOP` signal to freeze the process entirely in the kernel scheduler. Send `SIGCONT` to unfreeze it.
* **Example:**
  
```bash
  kill -STOP <PID>   # Pauses execution instantly
  kill -CONT <PID>   # Resumes execution exactly where it left off
  ```

---

## Part 5: Teradata, BTEQ, and Database Integrations

**41. Dynamic SQL Generation:** How do you pass yesterday's business date dynamically from a shell variable into a BTEQ script's `WHERE` clause without hardcoding it?
* **Solution:** Standard BTEQ does not read shell variables natively. You must inject them using a Shell "Here-Doc" (`<<EOF`) which interpolates variables before passing the text block to BTEQ.
* **Example:**
  
```bash
  BUS_DATE=$(date -d "yesterday" +%Y-%m-%d)
  bteq <<EOF !="0)." " "$FLAG"="=" ");"}' "1" "Inserted: "Total "Updated: # $1 $4}' ',' '/Insert '1i 'XXX-XX-' '\n' '^1$') '{print (' (Do (Teradata (Transaction (e.g., (if (it (which * **42. **43. **44. **45. **46. **47. **48. **49. **Example:** **Solution:** **TPT + -1 ... ./run_etl.sh .GOTO .IF .LABEL .LOGON .OS .QUIT; /Update 1 10 100 100GB 2631 4 4) 5-hour 50 60 8 ; <<EOF A Aborted After Applied" Auditing:** Automated BTEQ BTEQ's COUNT(*)` CREATE CSV Column Connection Create DDL DDL? DONE Deadlock Deadlock). Do END EOF ERRORCODE="2631" ERRORCODE` ETL Error Event-Driven Execution:** Export Export:** Extract FLAG="$(bteq" FOR FROM Fast FastLoad FastLoad. Generation:** Given Handling:** High-Speed How IDs. INSERT INTO If Instead Jump Load, Log Masking:** NOT On-the-fly Operator, Parallel Parsing Process Query RETRY_BLOCK Resilience:** Row Rows Run SELECT SELECT` SET SQL SUBSTRING(ssn Scan TABLE TABLE` THEN TPT Teradata Teradata's Transporter)** UPDATE Use Utilize VARCHAR(255),"} Validation:** WAIT_STATE WHERE What When Without You [ ]; `.IF `.OS` `CREATE `DBC.StatsV` `INSERT `SELECT `SUBSTRING` `VARCHAR` `XXX-XX-1234`) ``` ```bash ```sql `awk` `awk`, `cron`, `fastexport` `grep`. `sed`. `while` a accounts an and are as at automatically automation? awk back balance="balance" blip block block-level bottom bteq.log can checkpoint cleanup code collected columns commas completed/ contains control count? ctl daemon data database declare design dictionary do done down drop drops due during ensure every exact exactly execute execution exit explicit export extract failed fails, fastest fastload.log feed.csv fi field. file first flag flag, flat fly footprint for format formats found, from generate grep head headers, how id="5;" id, if immediately in infinite ingestion ins, inserted inserted/updated? intercept internal into invoke is it job just label, layer legacy line, literal load. load? loaded log loop manipulation many masking midway million multiple natively network newlines, not numeric of on on. one opens or output outputs over? parallel parse pings pipe plaintext polling. prefix query query. rapidly rather raw_stg; read rerunning reset resume retry retry? row rows running runs, same screens). script scripting seconds). secure_table sed session sessions. set shell sleep sleep, slow), slowing specific standard start statements. stats status="DONE" step, stg_auto stream-mask string strings strings. system table table) table? tables tables. td_system/user,pass; terminal than that the then this those through throws to tr tracking trade_date="${BUS_DATE}" trades translate trap trapping. trigger true; upd}' use uses using utility, verify via way were when which while will with wrap wrapper written you your {ins="$3}" {print {upd="$3}" | ||> ddl.sql
  ```

**50. Conditional Archiving:** After an ETL run, how do you write a shell logic block that guarantees the raw source file is gzipped to archive *only if* the Teradata load returned exit code 0, and moved to an `error/` folder otherwise?
* **Solution:** Evaluate the `$?` variable immediately after the BTEQ/TPT command and use strict boolean branches.
* **Example:**
  
```bash
  bteq < load.btq
  if [ $? -eq 0 ]; then
      gzip -c raw.dat > /archive/raw_$(date +%F).dat.gz && rm raw.dat
  else
      mv raw.dat /error_zone/
      echo "Load failed, file quarantined."
      exit 1
  fi
  ```

```</EOF></PID></PID></PID></PID></PID>