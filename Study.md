# Exhaustive Interview Preparation Guide: Linux & Shell Scripting

### For Wissen Technology / Morgan Stanley â€” Round 1

 

---

 

## MASTER TOPIC MAP

 

| # | Topic | Depth Required |

|---|-------|---------------|

| 1 | `head` / `tail` / `tail -f` | Command flags + production usage |

| 2 | `grep` â€” all flags & modes | Pattern matching, regex, pipelines |

| 3 | `awk` â€” field extraction & transformation | Field separators, conditionals, arithmetic |

| 4 | `chmod` â€” permission arithmetic | Octal notation, special bits |

| 5 | Pipeline composition | Process substitution, `tee`, buffering |

| 6 | BTEQ / Teradata shell patterns | `@path`, `@filename`, variable substitution |

| 7 | Teradata `TRUNCATE` vs `DELETE` | DDL/DML, locking, rollback, performance |

| 8 | `INSERT INTO ... SELECT` loading pattern | Staging table patterns, file-path ingestion |

| 9 | **GAPS: File processing at scale (10GB+)** | `split`, `sort`, `xargs`, memory-safe processing |

| 10 | **GAPS: Process & job control** | `nohup`, `&`, `wait`, `kill`, `cron` |

| 11 | **GAPS: `sed` for ETL transformations** | In-place editing, regex substitution |

| 12 | **GAPS: `find` for file management** | Timestamp filters, batch operations |

| 13 | **GAPS: `wc`, `sort`, `uniq`, `cut`** | Data validation pipeline tools |

| 14 | **GAPS: Shell scripting constructs** | `if/elif`, `for`, `while`, exit codes, traps |

| 15 | **GAPS: `ssh`, `scp`, `rsync`** | Secure file transfer in bank environments |

 

---

 

## TOPIC 1: `head` and `tail`

 

### Core Concept & Internal Mechanics

 

`head` and `tail` read from a file descriptor without loading the entire file into memory. They use sequential reads with an internal buffer (default 8KB blocks). `tail -f` (follow mode) uses the `inotify` API on Linux â€” it registers a kernel-level filesystem watch on the inode, so it does **not** poll; the kernel pushes notifications, making it extremely efficient for live log monitoring.

 

`tail -F` (capital F) is distinct from `tail -f`: it follows the **filename**, not the inode â€” this means if the log file is rotated (deleted and recreated with the same name), `tail -F` re-opens the new file. `tail -f` would silently stop receiving output because it holds a handle to the old (now deleted) inode.

 

### Reference Material Alignment

 

The reference covers `head`/`tail` for first/last N lines and `tail -f` for live monitoring. This is surface-level. The interview will test whether you know **why** to choose one approach over another.

 

### Missing Gaps & Deep Extensions

 

| Flag/Variant | What It Does | Why It Matters in Finance |

|---|---|---|

| `tail -n +5 file` | Output from line 5 onward (skip header) | Skip CSV headers in ETL feeds |

| `tail -c 1024 file` | Last 1024 **bytes** (not lines) | Binary/fixed-width file inspection |

| `tail -F logfile` | Follow by filename (survives log rotation) | Production log rotation via `logrotate` |

| `head -n -5 file` | All lines **except** the last 5 | Strip trailing footers in settlement files |

| `tail --pid=1234 -f log` | Stop following when process 1234 exits | Automatically stop when ETL job completes |

 

### Production Edge Cases, Pitfalls & Optimization Flags

 

- **Log rotation trap**: Using `tail -f` on a rotated log in a cron-monitoring script will silently produce no output. Always use `tail -F` in production monitoring scripts.

- **Large binary files**: `head`/`tail` on binary files with no newlines will buffer until it finds `\n` or EOF â€” can appear to hang. Use `-c` (byte mode) instead.

- **NFS-mounted filesystems**: `inotify` does not work over NFS. `tail -f` will silently stall on NFS-mounted log directories (common in bank data center setups where `/var/log` is on shared storage). Workaround: poll with `tail -f --sleep-interval=1`.

 

### Concrete Example / Coding Scenario

 

**Scenario**: An ETL pipeline writes a fixed-format trade confirmation file. The last line is always a trailer record starting with `"TRAIL"`. You need to extract all data lines but skip the header (`"HEADER"`) and trailer.

 

```bash

# Skip first line (header) AND last line (trailer)

tail -n +2 trade_confirmations.dat | head -n -1

 

# Monitor ETL log and auto-exit when the spawning process dies

nohup python3 etl_pipeline.py &

ETL_PID=$!

tail --pid=$ETL_PID -F /var/log/etl/pipeline.log | grep -E "ERROR|WARN|COMPLETE"

```

 

---

 

## TOPIC 2: `grep` â€” All Flags, Regex, and Pipelines

 

### Core Concept & Internal Mechanics

 

`grep` uses the POSIX BRE (Basic Regular Expression) engine by default. It reads input line-by-line, applies the regex against each line buffer, and writes matching lines to stdout. The key internal detail: `grep` is **single-pass** â€” it reads each line exactly once. `grep -r` traverses the directory tree using `opendir`/`readdir` syscalls and forks no child processes â€” it is implemented as a single-process recursive descent.

 

**Performance note**: GNU `grep` uses Boyer-Moore-Horspool string search for fixed strings (`grep -F`), which is O(n/m) â€” **faster than regex** for literal pattern matching. In a bank ETL context where you're scanning GBs of log files for a fixed error code like `"ORA-01555"`, always prefer `grep -F`.

 

### Reference Material Alignment

 

Reference covers: `-r`, `-i`, `-n`, `-v`. This is the minimum. A Morgan Stanley panel will probe for pattern matching under constraints.

 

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

| `-E` | Extended regex (ERE) | Use `+`, `?`, `|` without escaping |

| `-P` | Perl-compatible regex (PCRE) | Use lookaheads, named groups |

| `-F` | Fixed string (no regex) | Fastest scan for literal strings |

| `-o` | Print only the matched part | Extract just the timestamp from a log line |

| `--include` | Limit to file patterns | `grep -r --include="*.log" "ERROR"` |

| `--exclude` | Exclude file patterns | Skip `.gz` compressed archives |

| `-m N` | Stop after N matches | First-error-only alerting |

| `-q` | Quiet mode (exit code only) | Use in `if grep -q "FAIL" logfile; then ...` |

 

### Production Edge Cases, Pitfalls & Optimization Flags

 

- **Binary file false negatives**: `grep` by default skips binary files with `"Binary file X matches"`. Use `grep -a` (treat binary as text) to suppress this. Critical when scanning fixed-width EBCDIC-converted files.

- **Regex anchoring trap**: `grep "ERROR"` matches `"ERRORCODE"` and `"SENDERROR"`. In a trade log where `"ERRORCODE=0"` means success, this produces false positives. Use `grep -w "ERROR"` or `grep " ERROR "` (space-padded).

- **Newline in patterns**: `grep` is line-oriented by default. Patterns cannot span lines. Use `pcregrep -M` or `awk` for multi-line patterns.

- **Performance on 10GB+ logs**: `grep -F` (fixed string) on a 10GB log runs ~3â€“5x faster than equivalent regex. For parallel scanning: `parallel grep -F "FATAL" ::: /var/log/etl/*.log`.

 

### Concrete Example / Coding Scenario

 

**Scenario**: Find all lines in any `.log` file under `/var/log/etl/` containing `"FATAL"` or `"ORA-"` errors, showing file name, line number, and 2 lines of context. Then count total errors per file.

 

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

    echo "FATAL errors detected â€” notifying ops team"

    # send_alert.sh

fi

```

 

---

 

## TOPIC 3: `awk` â€” Field Extraction, Transformations, Arithmetic

 

### Core Concept & Internal Mechanics

 

`awk` is a full programming language with a **record/field model**. It reads input one record at a time (default record separator: `\n`), splits each record into fields using the field separator (`FS`, default: any whitespace sequence). The execution model is:

 

```

BEGIN { initialization }

/pattern/ { action per matching record }

END { finalization }

```

 

`awk` builds an in-memory symbol table for variables. It does **not** load the whole file â€” it is streaming. The field splitter is lazy (done on-demand when `$1`, `$2`, etc. are accessed). Built-in variables: `NR` (record number), `NF` (number of fields), `FS` (input field separator), `OFS` (output field separator), `RS` (record separator), `ORS` (output record separator), `FILENAME`.

 

### Reference Material Alignment

 

Reference covers: `awk '{print $1, $3}'` and `awk -F',' '{print $2}'`. These are entry-level. Production `awk` in a bank ETL context involves conditional logic, arithmetic aggregation, and multi-file processing.

 

### Missing Gaps & Deep Extensions

 

**Field and record separators:**

 

```bash

# Multi-character field separator (pipe-delimited files common in finance)

awk -F'|' '{print $3, $7}' trades.dat

 

# Tab-separated

awk -F'\t' '{print $1, $4}' settlements.tsv

 

# Set output field separator to comma (convert pipe to CSV)

awk 'BEGIN{FS="|"; OFS=","} {print $1,$2,$3,$4}' trades.dat

 

# Multi-char record separator (paragraph mode: blank line = record boundary)

awk 'BEGIN{RS=""} {print NR, $0}' multiblock.txt

```

 

**Conditionals and filtering:**

 

```bash

# Print only rows where price > 1000 (column 5)

awk -F',' '$5 > 1000 {print $0}' trades.csv

 

# Print rows where status (col 3) is NOT "SETTLED"

awk -F',' '$3 != "SETTLED" {print NR, $0}' trades.csv

 

# Pattern match on a specific field

awk -F',' '$4 ~ /^EQUITY/ {print $1, $2, $4}' trades.csv

```

 

**Arithmetic aggregation (critical for ETL validation):**

 

```bash

# Sum column 5 (trade value), print total at end

awk -F',' '{sum += $5} END {print "Total trade value:", sum}' trades.csv

 

# Count records per category (column 3)

awk -F',' '{count[$3]++} END {for (cat in count) print cat, count[cat]}' trades.csv

 

# Average price per product

awk -F',' '{sum[$2]+=$5; cnt[$2]++} END {for (p in sum) print p, sum[p]/cnt[p]}' sales.csv

```

 

**NR/FNR for multi-file joins:**

 

```bash

# Join two files on first column (file1 = lookup, file2 = data)

# NR==FNR runs only while processing the FIRST file

awk -F',' 'NR==FNR {map[$1]=$2; next} {print $0, map[$1]}' lookup.csv data.csv

```

 

**Skipping headers:**

 

```bash

# Skip header line (NR > 1)

awk -F',' 'NR > 1 {print $2, $5}' trades.csv

 

# Print only the header (NR == 1)

awk 'NR==1' trades.csv

```

 

### Production Edge Cases, Pitfalls & Optimization Flags

 

- **Floating-point precision**: `awk` uses C `double` internally. For financial calculations (summing trade values), accumulated floating-point error across millions of records can be significant. Use Python `decimal.Decimal` or SQL `NUMERIC(18,4)` for final aggregation; use `awk` only for filtering/routing.

- **Field count variation**: If a record has a missing delimiter, `NF` will be less than expected. Always validate: `awk -F',' 'NF != 10 {print NR, "bad record:", $0}' trades.csv` before processing.

- **Embedded delimiters in quoted fields**: `awk -F','` will incorrectly split `"Smith, John"` in a CSV. For properly-quoted CSV, use Python `csv` module or `csvkit`. `awk` cannot handle RFC 4180 quoting.

- **Large associative arrays**: `awk`'s `count[$3]++` pattern stores all unique values of `$3` in memory. For a file with 50M unique trade IDs, this will exhaust RAM. Sort first, then use `awk` on the sorted stream.

 

### Concrete Example / Coding Scenario

 

**Scenario**: A pipe-delimited settlement file has columns: `trade_id|desk|currency|notional|status`. You need to: (1) find all non-SETTLED records, (2) sum notional per desk for PENDING records, (3) count records per currency.

 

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

 

## TOPIC 4: `chmod` â€” Permission Arithmetic & Special Bits

 

### Core Concept & Internal Mechanics

 

Linux file permissions are stored as a 12-bit mode field in the inode. The classic 9-bit permission field (three groups of `rwx`) maps directly to octal notation. Each permission group (owner/group/others) is a 3-bit field:

 

```

r = 4 (100 binary)

w = 2 (010 binary)

x = 1 (001 binary)

```

 

**Common modes**:

 

| Octal | Symbolic | Meaning | Finance Use Case |

|-------|----------|---------|-----------------|

| `755` | `rwxr-xr-x` | Owner: full; Group+Others: read+execute | ETL script accessible by service accounts |

| `644` | `rw-r--r--` | Owner: read+write; Others: read-only | Config files, data files readable by all |

| `600` | `rw-------` | Owner only: read+write | Private keys, credentials files |

| `700` | `rwx------` | Owner only: full | Scripts with embedded credentials |

| `777` | `rwxrwxrwx` | Everyone: full | **NEVER in production â€” security violation** |

| `400` | `r--------` | Owner: read-only | Immutable reference data after write |

| `444` | `r--r--r--` | Everyone: read-only | Published settlement files |

 

### Missing Gaps & Deep Extensions

 

**Special permission bits (the 3 bits above the 9 standard bits):**

 

| Bit | Octal | Name | Effect |

|-----|-------|------|--------|

| SUID | `4xxx` | Set User ID | Executes as file's **owner**, not caller. e.g., `4755` |

| SGID | `2xxx` | Set Group ID | On dirs: new files inherit group. On executables: runs as group |

| Sticky | `1xxx` | Sticky bit | On dirs: only owner can delete their own files (e.g., `/tmp`) |

 

```bash

# SUID executable (runs as root regardless of who calls it)

chmod 4755 /usr/local/bin/privileged_etl

 

# SGID on a shared ETL output directory (new files inherit 'etl_team' group)

chmod 2775 /data/etl_output/

 

# Sticky bit on shared directory (users can't delete each other's files)

chmod 1777 /data/shared_staging/

 

# Symbolic mode (additive/subtractive â€” safer in scripts)

chmod u+x script.sh          # Add execute for owner only

chmod go-w sensitive.conf    # Remove write from group and others

chmod a+r report.csv         # Add read for all

chmod u=rwx,g=rx,o=r script  # Set exact permissions symbolically

```

 

**`umask` â€” the hidden permission modifier**:

 

`umask` defines which bits are **cleared** from default permissions when new files are created. Defaults: files=`666`, dirs=`777`. With `umask 022`: files become `644`, dirs become `755`.

 

```bash

umask          # Show current mask

umask 027      # Set: owner=full, group=read+execute, others=nothing

               # Files: 640, Dirs: 750

```

 

In a bank environment, ETL service accounts typically run with `umask 027` so output files are not world-readable (regulatory compliance: MiFID II, SOX data access controls).

 

### Production Edge Cases, Pitfalls & Optimization Flags

 

- **`chmod -R 777 /data/`**: Catastrophic in production. Sets all files executable â€” scripts that should not be executable become executable, and all data becomes world-writable. A common junior mistake. **Never use `-R 777`**.

- **ACLs override `chmod`**: In enterprise Linux (with `acl` package), `getfacl`/`setfacl` permissions take precedence. `ls -l` shows a `+` suffix on permissions when ACLs are active. A file showing `rw-r--r--` but with a `+` may have group write access via ACL that `chmod` won't affect.

- **NFS permissions**: NFS maps UIDs numerically. If the ETL service account has UID 1001 on the app server but UID 2001 on the NFS server, `chmod` settings will be applied under the wrong identity.

 

### Concrete Example / Coding Scenario

 

**Scenario**: You are deploying an ETL script that reads a credentials file and writes output to a shared directory. Apply correct permissions.

 

```bash

# Credentials file â€” only the ETL service account (owner) can read it

chmod 600 /etc/etl/db_credentials.conf

 

# ETL script â€” owner can execute, others can read and execute (not write)

chmod 755 /opt/etl/run_pipeline.sh

 

# Output directory â€” owned by etl_group, SGID so all output files inherit the group

chown root:etl_group /data/etl_output/

chmod 2775 /data/etl_output/

 

# Verify

ls -la /etc/etl/db_credentials.conf

# Expected: -rw------- 1 etl_svc etl_group ...

 

ls -la /data/etl_output/

# Expected: drwxrwsr-x 2 root etl_group ... (note 's' in group execute = SGID)

```

 

---

 

## TOPIC 5: Pipeline Composition, Buffering & Process Internals

 

### Core Concept & Internal Mechanics

 

A shell pipeline (`cmd1 | cmd2 | cmd3`) creates processes connected by **anonymous pipes** â€” kernel ring buffers (default 64KB on Linux). Each `|` creates an `IPC_PIPE`. The kernel schedules producers and consumers concurrently; when the pipe buffer fills, the producer blocks (`SIGPIPE` or blocks on `write()`). This is the **producer-consumer pattern at the OS level**.

 

Key internal fact: processes in a pipeline run **concurrently**, not sequentially. `tail -f logfile | grep ERROR | awk '{print $1}'` â€” all three processes are alive simultaneously. `grep` reads from `tail`'s stdout as fast as `tail` writes it.

 

### Reference Material Alignment

 

Reference shows: `tail -f logfile | grep ERROR | awk '{print $1}'`. This is correct for live log monitoring. Production usage requires understanding buffering behavior.

 

### Missing Gaps & Deep Extensions

 

**`tee` â€” fan-out / audit trail pattern:**

 

```bash

# Write pipeline output to both a file AND continue streaming

tail -f /var/log/etl/pipeline.log \

  | grep -E "ERROR|WARN" \

  | tee /var/log/etl/errors_$(date +%Y%m%d).log \

  | awk '{print "[ALERT]", $0}'

 

# tee -a to append instead of overwrite

command | tee -a running_log.txt | next_command

```

 

**`xargs` â€” convert stdin to command arguments (critical for batch operations):**

 

```bash

# Find all .dat files modified in the last 24h and process them

find /data/incoming/ -name "*.dat" -mtime -1 \

  | xargs -I {} sh -c 'echo "Processing: {}"; awk -F"|" "NF!=10 {print NR}" {}'

 

# Parallel processing with -P (4 parallel workers)

find /data/feeds/ -name "*.csv" \

  | xargs -P 4 -I {} python3 /opt/etl/validate_feed.py {}

```

 

**`process substitution` â€” treat command output as a file:**

 

```bash

# Diff two query result sets without temp files

diff <(psql -c "SELECT * FROM prod_trades ORDER BY id") \

     <(psql -c "SELECT * FROM staging_trades ORDER BY id")

 

# Join sorted output without intermediate files

join <(sort -k1 file1.csv) <(sort -k1 file2.csv)

```

 

**Buffering gotcha with `grep` in pipelines:**

 

`grep` uses line-buffered output when writing to a terminal but **block-buffered** (8KB) when writing to a pipe. This means in `tail -f log | grep ERROR | awk ...`, errors may appear delayed by up to 8KB worth of output. Fix:

 

```bash

# Force line-buffered mode

tail -f log | grep --line-buffered ERROR | awk '{print $1}'

 

# Alternative: use stdbuf

tail -f log | stdbuf -oL grep ERROR | awk '{print $1}'

```

 

**Named pipes (`mkfifo`) â€” decoupled producer/consumer:**

 

```bash

# Create a named pipe (FIFO)

mkfifo /tmp/trade_feed

 

# Producer writes to it (in background)

python3 generate_trades.py > /tmp/trade_feed &

 

# Consumer reads from it

awk -F',' '{sum+=$5} END{print sum}' /tmp/trade_feed

```

 

### Production Edge Cases, Pitfalls & Optimization Flags

 

- **Broken pipe (`SIGPIPE`)**: If the consumer exits before the producer finishes (e.g., `head -n 100` in the middle of a pipeline), the producer receives `SIGPIPE` and dies. This is normal behavior â€” but unhandled in Python scripts, it raises `BrokenPipeError`. Suppress with `python3 script.py 2>/dev/null | head -10` or trap `SIGPIPE` in Python.

- **Pipeline exit codes**: `$?` captures the **last** command's exit code. If `grep` in the middle of a pipeline fails, you miss it. Use `${PIPESTATUS[@]}` (bash) to check all stages: `if [[ ${PIPESTATUS[1]} -ne 0 ]]; then echo "grep failed"; fi`

- **`/dev/null` sink**: Suppress stderr noise in automated pipelines: `command 2>/dev/null`. Redirect both stdout and stderr: `command > output.log 2>&1`.

 

---

 

## TOPIC 6: BTEQ / Teradata Shell Scripting Patterns

 

### Core Concept & Internal Mechanics

 

BTEQ (Basic Teradata Query) is Teradata's native CLI and scripting tool. It communicates with the Teradata BYNET over TCP/IP on port 1025. BTEQ executes SQL statements in **transaction mode** â€” each statement is a separate session request unless wrapped in explicit BT/ET (Begin Transaction / End Transaction) blocks. Variable substitution (`@varname`) is resolved at **script parse time**, not execution time â€” meaning the variable values are substituted as literals into the SQL text before submission.

 

BTEQ scripts run as batch processes on Unix/Linux. The typical invocation:

 

```bash

bteq < script.bteq >> /var/log/etl/bteq_$(date +%Y%m%d_%H%M%S).log 2>&1

echo "BTEQ exit code: $?"

```

 

### Reference Material Alignment

 

Reference mentions: `@path`, `@filename` variable substitution and the `INSERT INTO target_table () SELECT (source)` loading pattern. This is correct but requires full context.

 

### Missing Gaps & Deep Extensions

 

**Full BTEQ script structure with variable substitution:**

 

```sql

-- bteq_load_trades.btq

 

.LOGON ${TDSERVER}/${TDUSER},${TDPASSWORD}

 

/* Set environment */

.SET ERROROUT STDOUT

.SET TITLEDASHES OFF

.SET WIDTH 200

.SET MAXERROR 1

 

/* @path and @filename are set via shell export before invoking BTEQ */

/* Shell: export path=/data/feeds/trades; export filename=trades_20260522.dat */

 

DATABASE ${TDDB};

 

/* TRUNCATE target staging table before load */

TRUNCATE TABLE stg_trades;

 

/* Load from a FastLoad-written staging table or file path */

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

 

/* Validate record counts */

SEL COUNT(*) FROM stg_trades;

 

.GOTO END_SCRIPT

 

.LABEL ERRORHANDLER

.REMARK 'Error encountered. Rolling back.'

 

.LABEL END_SCRIPT

.LOGOFF

.QUIT 0

```

 

**Shell wrapper invoking BTEQ with variable substitution:**

 

```bash

#!/bin/bash

set -euo pipefail

 

# Configuration

TDSERVER="tdprod01"

TDUSER="etl_svc"

TDPASSWORD=$(cat /etc/etl/.td_creds)  # Never hardcode credentials

TDDB="FINANCE_DW"

FEED_PATH="/data/feeds/trades"

FEED_FILE="trades_$(date +%Y%m%d).dat"

LOG_DIR="/var/log/etl"

LOG_FILE="${LOG_DIR}/bteq_trades_$(date +%Y%m%d_%H%M%S).log"

 

# Export for BTEQ variable substitution

export TDSERVER TDUSER TDPASSWORD TDDB

export path="${FEED_PATH}"

export filename="${FEED_FILE}"

 

echo "$(date): Starting BTEQ load for ${FEED_FILE}" | tee -a "${LOG_FILE}"

 

# Validate the feed file exists and is non-empty

if [[ ! -s "${FEED_PATH}/${FEED_FILE}" ]]; then

    echo "ERROR: Feed file not found or empty: ${FEED_PATH}/${FEED_FILE}"

    exit 1

fi

 

# Run BTEQ

bteq < /opt/etl/bteq/bteq_load_trades.btq >> "${LOG_FILE}" 2>&1

BTEQ_RC=$?

 

if [[ ${BTEQ_RC} -ne 0 ]]; then

    echo "$(date): BTEQ failed with RC=${BTEQ_RC}. Check ${LOG_FILE}"

    exit ${BTEQ_RC}

fi

 

echo "$(date): BTEQ load completed successfully."

```

 

**BTEQ vs FastLoad vs MultiLoad vs TPT â€” which to use when:**

 

| Tool | Use Case | Max Records | Supports WHERE/JOIN | Locks Table |

|------|----------|-------------|---------------------|-------------|

| `BTEQ` | Small loads, DML, ad hoc | ~100K practical | Yes (full SQL) | Row-level |

| `FastLoad` | Initial bulk load (empty table) | Billions | No (load only) | Full table |

| `MultiLoad` | Bulk DML on populated table | Hundreds of millions | Yes (UPSERT) | Full table |

| `TPT` (Teradata Parallel Transporter) | Modern parallel ETL | Billions | Yes | Configurable |

 

### Production Edge Cases, Pitfalls & Optimization Flags

 

- **`TRUNCATE` vs `DELETE` in Teradata**:

  - `TRUNCATE TABLE t` â€” DDL operation. Drops and recreates the table's data space. Non-recoverable (no undo log). Faster: O(1) regardless of row count. Does NOT fire triggers. Releases all space to the filesystem immediately.

  - `DELETE FROM t` (no WHERE) â€” DML. Writes a delete record to the transaction log for every row. Fires triggers. Fully rollback-able. O(n) where n = row count. For a 500M-row table, `DELETE` can run for hours; `TRUNCATE` runs in seconds.

  - `DROP TABLE t` â€” DDL. Removes the table definition entirely. All indexes, statistics, views depending on it are invalidated.

 

- **Session mode**: BTEQ defaults to **Teradata (ANSI-ish) session mode**. `SET SESSION` controls this. ANSI mode requires explicit `COMMIT` for DML; Teradata mode auto-commits each statement. Mixing modes in a pipeline causes subtle transaction boundary bugs.

 

- **Character set**: Teradata's default character set is `LATIN`. If your feed contains UTF-8 encoded text (e.g., Asian market names), you must `.SET SESSION CHARSET UTF8` or data corruption occurs silently.

 

---

 

## TOPIC 7: `TRUNCATE` vs `DELETE` vs `DROP` â€” Deep Dive

 

### Core Concept & Internal Mechanics

 

| Operation | Category | Transaction Log | Triggers | Rollback | Speed | Recovers Space |

|---|---|---|---|---|---|---|

| `DELETE` (no WHERE) | DML | Full row log | Yes â€” fires DELETE triggers | Yes â€” full ROLLBACK | O(n) rows | No (HWM stays) |

| `DELETE` (with WHERE) | DML | Full row log for matched | Yes | Yes | O(matched rows) | No |

| `TRUNCATE` | DDL | Minimal (deallocation log) | No â€” skips triggers | **No in most DBs** | O(1) | Yes |

| `DROP` | DDL | Minimal | No | **No** | O(1) | Yes (removes all) |

 

**Teradata-specific TRUNCATE behavior**: `TRUNCATE TABLE` in Teradata deletes all rows but preserves the table structure, all indexes, collected statistics metadata, and access rights. The space is immediately reclaimed to the perm space pool.

 

**The `DELETE` high-water mark problem**: In Oracle and PostgreSQL, `DELETE` does not reclaim storage. The table's high-water mark (HWM) remains at its peak. A full table scan reads up to the HWM even though most blocks are now empty. Only `TRUNCATE` or `VACUUM FULL` (PostgreSQL) / `SHRINK SPACE` (Oracle) resets the HWM.

 

### Concrete Example

 

```sql

-- Scenario: Reset a 500M-row staging table for next ETL cycle

 

-- WRONG: This will run for 45 minutes, hold locks, and won't reclaim space

DELETE FROM stg_trades_raw;

 

-- CORRECT: Instant, releases space, no transaction log bloat

TRUNCATE TABLE stg_trades_raw;

 

-- If you need to preserve a subset (TRUNCATE doesn't support WHERE):

CREATE TABLE stg_trades_keep AS

  SELECT * FROM stg_trades_raw WHERE status = 'PENDING';

 

TRUNCATE TABLE stg_trades_raw;

 

INSERT INTO stg_trades_raw SELECT * FROM stg_trades_keep;

DROP TABLE stg_trades_keep;

```

 

---

 

## TOPIC 8 (GAP): Processing 10GB+ Files on Constrained RAM

 

### Core Concept & Internal Mechanics

 

A 10GB file cannot be loaded into memory on a 4GB-RAM server. Linux tools are streaming â€” they process data in O(1) memory by design. This is one of the most common Morgan Stanley production scenarios.

 

### Key Tools & Patterns

 

**`split` â€” divide large files into manageable chunks:**

 

```bash

# Split by line count (100K lines per chunk)

split -l 100000 trades_10gb.dat /data/chunks/trades_chunk_

# Creates: trades_chunk_aa, trades_chunk_ab, ...

 

# Split by file size (500MB chunks)

split -b 500m trades_10gb.dat /data/chunks/chunk_ --suffix-length=4 --numeric-suffixes

 

# Split by line count with original extension

split -l 100000 --additional-suffix=.csv trades.csv /data/chunks/trades_

 

# Process all chunks in parallel (8 workers)

ls /data/chunks/trades_* | xargs -P 8 -I {} python3 /opt/etl/process_chunk.py {}

```

 

**`sort` with external merge â€” sort files larger than RAM:**

 

```bash

# GNU sort uses external merge-sort: spills sorted runs to disk, merges at the end

# -T: temp directory (fast local disk, not NFS)

# -S: memory buffer (use 80% of available RAM)

# --parallel: number of sort threads

sort -t',' -k1,1 -k2,2n \

     --temporary-directory=/local/tmp/sort \

     --buffer-size=2G \

     --parallel=4 \

     trades_10gb.csv > trades_sorted.csv

 

# Compress sorted output immediately to save disk

sort ... trades_10gb.csv | gzip > trades_sorted.csv.gz

```

 

**`wc -l` â€” fast record count validation:**

 

```bash

# Count lines (records) â€” fast, streaming, no memory overhead

wc -l trades_10gb.dat

 

# Count records and compare with trailer expected count

ACTUAL=$(wc -l < trades_10gb.dat)

EXPECTED=$(tail -1 trades_10gb.dat | cut -d'|' -f2)  # Trailer stores expected count

if [[ "$ACTUAL" != "$((EXPECTED + 2))" ]]; then  # +2 for header and trailer

    echo "RECORD COUNT MISMATCH: expected=$EXPECTED actual=$ACTUAL"

    exit 1

fi

```

 

**Memory-safe Python processing using generators:**

 

```python

import csv

from decimal import Decimal

from collections import defaultdict

 

def process_large_file(filepath: str, chunksize: int = 50_000):

    """

    Process a 10GB+ CSV file in constant memory using generator pattern.

    Never loads more than `chunksize` rows into memory at once.

    """

    desk_totals = defaultdict(Decimal)

    record_count = 0

    error_count = 0

 

    with open(filepath, 'r', newline='', encoding='utf-8') as fh:

        reader = csv.DictReader(fh)

        chunk = []

 

        for row in reader:

            try:

                notional = Decimal(row['notional'])

                desk_totals[row['desk']] += notional

                record_count += 1

            except (KeyError, ValueError) as e:

                error_count += 1

                # Log bad record without stopping the pipeline

                print(f"Bad record at line {reader.line_num}: {e}")

                continue

 

            chunk.append(row)

            if len(chunk) >= chunksize:

                yield chunk

                chunk = []  # Release memory

 

        if chunk:  # Yield final partial chunk

            yield chunk

 

    print(f"Processed {record_count} records, {error_count} errors")

    print("Desk totals:", dict(desk_totals))

 

 

# Usage

for batch in process_large_file('/data/trades_10gb.csv'):

    for record in batch:

        pass  # Your per-record processing here

```

 

---

 

## TOPIC 9 (GAP): Process & Job Control

 

### Core Concept & Internal Mechanics

 

ETL pipelines are long-running processes. Morgan Stanley's batch windows (overnight processing, end-of-day settlement) require precise job management.

 

```bash

# Run in background, immune to terminal disconnect

nohup python3 etl_pipeline.py > /var/log/etl/pipeline.log 2>&1 &

ETL_PID=$!

echo "ETL running as PID $ETL_PID"

 

# Wait for multiple background jobs before proceeding

python3 load_trades.py &   PID1=$!

python3 load_bonds.py &    PID2=$!

python3 load_fx.py &       PID3=$!

 

wait $PID1; RC1=$?

wait $PID2; RC2=$?

wait $PID3; RC3=$?

 

if [[ $RC1 -ne 0 || $RC2 -ne 0 || $RC3 -ne 0 ]]; then

    echo "One or more load jobs failed. RC: $RC1 $RC2 $RC3"

    exit 1

fi

echo "All loads complete."

 

# Kill a process gracefully, then forcefully if needed

kill -SIGTERM $ETL_PID       # Graceful shutdown signal

sleep 10

kill -0 $ETL_PID 2>/dev/null && kill -SIGKILL $ETL_PID  # Force-kill if still alive

```

 

**Trap â€” cleanup on exit/error (critical for ETL reliability):**

 

```bash

#!/bin/bash

set -euo pipefail

 

LOCK_FILE="/var/run/etl_pipeline.lock"

TEMP_DIR="/tmp/etl_$$"

 

cleanup() {

    echo "Cleaning up..."

    rm -f "$LOCK_FILE"

    rm -rf "$TEMP_DIR"

}

 

# Register cleanup for: normal exit, errors, SIGTERM, SIGINT (Ctrl+C)

trap cleanup EXIT SIGTERM SIGINT

 

# Prevent duplicate runs

if [[ -f "$LOCK_FILE" ]]; then

    echo "ERROR: ETL already running (lock file exists: $LOCK_FILE)"

    exit 1

fi

touch "$LOCK_FILE"

mkdir -p "$TEMP_DIR"

 

# ... rest of ETL logic ...

```

 

**`cron` scheduling â€” common interview pattern:**

 

```bash

# crontab -e syntax: minute hour day month weekday command

# Run ETL every weekday at 6:30 AM

30 6 * * 1-5 /opt/etl/run_daily_load.sh >> /var/log/etl/cron.log 2>&1

 

# Run every 15 minutes during market hours (8 AM - 6 PM)

*/15 8-18 * * 1-5 /opt/etl/run_intraday_feed.sh

 

# Run at end of month (last day â€” use a script check)

0 22 28-31 * * [ "$(date -d tomorrow +\%d)" = "01" ] && /opt/etl/month_end.sh

```

 

---

 

## TOPIC 10 (GAP): `sed` for ETL Transformations

 

### Core Concept & Internal Mechanics

 

`sed` (stream editor) applies transformation rules to input line-by-line without loading the file into memory. It uses the `substitute` (`s/`) command as its most common operation.

 

```bash

# Replace all pipe delimiters with commas (convert format)

sed 's/|/,/g' trades.dat > trades.csv

 

# In-place editing with backup (-i.bak creates trades.dat.bak)

sed -i.bak 's/|/,/g' trades.dat

 

# Delete lines matching a pattern (strip comments and blank lines)

sed '/^#/d; /^$/d' config.ini > config_clean.ini

 

# Extract lines between two markers (e.g., between HEADER and TRAILER)

sed -n '/^HEADER/,/^TRAILER/p' feed.dat

 

# Replace only on lines matching a pattern (conditional substitution)

sed '/^TRADE/ s/PENDING/PROCESSING/g' trades.dat

 

# Remove Windows-style carriage returns (CRITICAL â€” files transfer via SFTP)

sed 's/\r$//' windows_feed.dat > unix_feed.dat

# In-place:

sed -i 's/\r//' feed.dat

 

# Mask account numbers in log files before archiving (data security)

sed -E 's/ACC-[0-9]{10}/ACC-XXXXXXXXXX/g' trading_log.txt > trading_log_masked.txt

```

 

**Critical production note**: Files transferred from Windows systems via SFTP often contain `\r\n` line endings. Teradata and Unix tools treat `\r` as part of the last field value, causing **silent data corruption**. Always normalize line endings as the first step in any ingestion pipeline.

 

---

 

## TOPIC 11 (GAP): `find` for File Management

 

```bash

# Find all .dat files modified in the last 24 hours

find /data/feeds/ -name "*.dat" -mtime -1

 

# Find files older than 7 days and delete them (archive cleanup)

find /data/archive/ -name "*.dat" -mtime +7 -delete

 

# Find and move today's files to processing directory

find /data/incoming/ -name "trades_$(date +%Y%m%d)*.dat" \

  -exec mv {} /data/processing/ \;

 

# Find files over 1GB (identify disk hogs)

find /data/ -type f -size +1G -exec ls -lh {} \;

 

# Find files with incorrect permissions (security audit)

find /etc/etl/ -type f -perm /o+w -ls   # World-writable config files = security violation

 

# Find and count records across all today's feed files

find /data/feeds/ -name "$(date +%Y%m%d)*.dat" -print0 \

  | xargs -0 wc -l \

  | sort -rn

```

 

---

 

## TOPIC 12 (GAP): `sort`, `uniq`, `cut`, `wc` â€” Data Validation Pipeline

 

These are the core tools for quick data validation without writing a single line of Python/Java.

 

```bash

# Count distinct values in column 3 (pipe-delimited)

cut -d'|' -f3 trades.dat | sort | uniq -c | sort -rn

 

# Find duplicate trade IDs (column 1)

cut -d'|' -f1 trades.dat | sort | uniq -d

 

# Count total records and distinct trade IDs (should match for uniqueness)

wc -l trades.dat

cut -d'|' -f1 trades.dat | sort -u | wc -l

 

# Find all distinct statuses

cut -d'|' -f5 trades.dat | sort -u

 

# Sum notional (column 4) â€” quick sanity check

cut -d'|' -f4 trades.dat | awk '{s+=$1} END{print s}'

 

# Complete validation pipeline

echo "=== Feed Validation Report ===" ; \

echo "Total records:      $(wc -l < trades.dat)" ; \

echo "Distinct trade_ids: $(cut -d'|' -f1 trades.dat | sort -u | wc -l)" ; \

echo "Statuses:" ; cut -d'|' -f5 trades.dat | sort | uniq -c | sort -rn

```

 

---

 

## TOPIC 13 (GAP): Shell Scripting Constructs â€” Production ETL Patterns

 

### `set -euo pipefail` â€” the most important line in any ETL script

 

```bash

set -e       # Exit immediately on any non-zero exit code

set -u       # Error on undefined variable (catches typos: $FLIEPATH vs $FILEPATH)

set -o pipefail  # Pipeline fails if ANY stage fails (not just the last)

set -x       # (Debug mode) Print every command before executing

```

 

**Without `set -euo pipefail`**: If `grep` fails in the middle of a pipeline, the script continues as if nothing happened. In ETL, this means silently processing empty output and inserting zero records into Teradata while reporting success.

 

### Exit codes and error propagation

 

```bash

#!/bin/bash

set -euo pipefail

 

run_step() {

    local step_name="$1"

    shift

    echo "$(date): Starting: $step_name"

    "$@"

    local rc=$?

    if [[ $rc -ne 0 ]]; then

        echo "$(date): FAILED: $step_name (RC=$rc)"

        return $rc

    fi

    echo "$(date): Completed: $step_name"

}

 

run_step "Extract feeds"      /opt/etl/extract_feeds.sh

run_step "Validate records"   /opt/etl/validate.sh

run_step "Load to staging"    /opt/etl/bteq_stage_load.sh

run_step "Transform & merge"  /opt/etl/transform.sh

run_step "Load to warehouse"  /opt/etl/bteq_dw_load.sh

```

 

### `case` statement for feed routing

 

```bash

#!/bin/bash

# Route incoming feed files to the correct processing pipeline

 

FEED_TYPE=$(head -1 "$1" | cut -d'|' -f1)

 

case "$FEED_TYPE" in

    "TRADE")

        /opt/etl/process_trades.sh "$1"

        ;;

    "BOND")

        /opt/etl/process_bonds.sh "$1"

        ;;

    "FX")

        /opt/etl/process_fx.sh "$1"

        ;;

    *)

        echo "ERROR: Unknown feed type: $FEED_TYPE"

        exit 1

        ;;

esac

```

 

---

 

## MASTER PRACTICE CHALLENGE â€” End-to-End ETL Shell Script

 

**The interviewer says**: *"We receive daily trade files dropped into `/data/incoming/`. Each file is pipe-delimited with 10 columns. Files can be 2â€“15GB. Write a shell script that: validates the file exists and has correct column count, strips Windows line endings, counts records, loads to Teradata staging via BTEQ, and logs everything. It must be safe to run in production."*

 

```bash

#!/bin/bash

# daily_trade_load.sh â€” Production ETL shell script

set -euo pipefail

 

# ============================================================

# Configuration

# ============================================================

FEED_DIR="/data/incoming"

ARCHIVE_DIR="/data/archive"

PROCESSING_DIR="/data/processing"

LOG_DIR="/var/log/etl"

BTEQ_SCRIPT="/opt/etl/bteq/load_trades.btq"

LOCK_FILE="/var/run/etl_daily_trade.lock"

EXPECTED_COLUMNS=10

TD_SERVER="tdprod01"

TD_USER="etl_svc"

TD_PASS=$(cat /etc/etl/.td_pass)  # Never hardcode

TD_DB="FINANCE_STAGING"

 

FEED_DATE="${1:-$(date +%Y%m%d)}"

FEED_FILE="${FEED_DIR}/trades_${FEED_DATE}.dat"

LOG_FILE="${LOG_DIR}/trade_load_${FEED_DATE}_$(date +%H%M%S).log"

 

exec >> "$LOG_FILE" 2>&1  # Redirect all output to log

 

log() { echo "[$(date '+%Y-%m-%d %H:%M:%S')] $*"; }

 

# ============================================================

# Prevent duplicate execution

# ============================================================

if [[ -f "$LOCK_FILE" ]]; then

    log "ERROR: Script already running. Lock: $LOCK_FILE"

    exit 1

fi

trap 'rm -f "$LOCK_FILE"; log "Cleanup done."' EXIT SIGTERM SIGINT

touch "$LOCK_FILE"

 

# ============================================================

# 1. Validate feed file

# ============================================================

log "Validating feed file: $FEED_FILE"

 

if [[ ! -f "$FEED_FILE" ]]; then

    log "ERROR: Feed file not found: $FEED_FILE"

    exit 1

fi

 

if [[ ! -s "$FEED_FILE" ]]; then

    log "ERROR: Feed file is empty: $FEED_FILE"

    exit 1

fi

 

RECORD_COUNT=$(wc -l < "$FEED_FILE")

log "Record count (including header/trailer): $RECORD_COUNT"

 

if [[ $RECORD_COUNT -lt 3 ]]; then

    log "ERROR: File has fewer than 3 lines (header+data+trailer minimum)"

    exit 1

fi

 

# ============================================================

# 2. Normalize line endings and validate column count

# ============================================================

log "Normalizing line endings..."

CLEAN_FILE="${PROCESSING_DIR}/trades_${FEED_DATE}_clean.dat"

sed 's/\r$//' "$FEED_FILE" > "$CLEAN_FILE"

 

log "Validating column count (expected: $EXPECTED_COLUMNS)..."

BAD_LINES=$(awk -F'|' -v expected="$EXPECTED_COLUMNS" \

    'NR>1 && NF != expected {print NR, NF, $0}' "$CLEAN_FILE" | head -20)

 

if [[ -n "$BAD_LINES" ]]; then

    log "ERROR: Bad column counts detected:"

    echo "$BAD_LINES"

    exit 1

fi

log "Column validation passed."

 

# ============================================================

# 3. Load to Teradata via BTEQ

# ============================================================

log "Starting BTEQ load to $TD_DB..."

export TDSERVER="$TD_SERVER"

export TDUSER="$TD_USER"

export TDPASSWORD="$TD_PASS"

export TDDB="$TD_DB"

export feed_file="$CLEAN_FILE"

 

bteq < "$BTEQ_SCRIPT"

BTEQ_RC=$?

 

if [[ $BTEQ_RC -ne 0 ]]; then

    log "ERROR: BTEQ failed with RC=$BTEQ_RC"

    exit $BTEQ_RC

fi

log "BTEQ load completed successfully."

 

# ============================================================

# 4. Archive and cleanup

# ============================================================

log "Archiving feed file..."

gzip -c "$FEED_FILE" > "${ARCHIVE_DIR}/trades_${FEED_DATE}.dat.gz"

rm -f "$CLEAN_FILE"

 

log "=== Daily trade load COMPLETE. Records processed: $((RECORD_COUNT - 2)) ==="

```

 

---

 

## RAPID-FIRE VERBAL ANSWERS

 

**Q: What's the difference between `tail -f` and `tail -F`?**

`-f` follows the inode (file handle). If the file is rotated (deleted and recreated), it silently stops receiving output. `-F` follows the filename â€” it reopens the file if it disappears and reappears. Always use `-F` in production monitoring scripts where log rotation is active.

 

**Q: Why does `grep -r "ERROR" /var/log/` sometimes skip files?**

Binary files are skipped by default (`"Binary file X matches"` message). Add `-a` to treat all files as text. Symlinks are also not followed by default â€” add `-L` to follow them.

 

**Q: What does `2>&1` mean? What is the wrong order?**

Redirect file descriptor 2 (stderr) to the same destination as file descriptor 1 (stdout). Order matters: `command > file.log 2>&1` is correct. `command 2>&1 > file.log` is wrong â€” it redirects stderr to the current stdout (terminal), then stdout to the file, leaving stderr on the screen.

 

**Q: What is the difference between `TRUNCATE` and `DELETE` in Teradata?**

`TRUNCATE` is DDL â€” O(1), non-recoverable, releases perm space, does not fire triggers. `DELETE` is DML â€” O(n), writes a log record per row, rollback-able, fires triggers. For staging table resets in ETL batch jobs, always use `TRUNCATE`.

 

**Q: What does `set -euo pipefail` do?**

`-e`: exit on any non-zero exit code. `-u`: treat undefined variables as errors (catches typos). `-o pipefail`: the entire pipeline fails if any stage returns non-zero (not just the last command). Essential in ETL scripts to prevent silent failures.

 

**Q: A 10GB file needs to be processed on a 4GB RAM server. How?**

Stream it â€” `awk`, `sed`, `grep`, `cut`, `sort` are all O(1) memory streaming tools. For sorting, use `sort -S 2G -T /fast/local/tmp` (external merge-sort, spills to disk). For Python, use a generator with `chunksize` â€” never `pd.read_csv()` on a large file without `chunksize`. For parallel processing, `split` the file first, then `xargs -P` to process chunks in parallel.

 

**Q: Write a one-liner to find all unique values in column 3 of a pipe-delimited file with counts, sorted by frequency.**

```bash

cut -d'|' -f3 trades.dat | sort | uniq -c | sort -rn

```

 

**Q: How do you prevent an ETL shell script from running twice simultaneously?**

Use a lock file: check if it exists at startup (`if [[ -f "$LOCK_FILE" ]]`), create it if not, and use `trap` to delete it on `EXIT`, `SIGTERM`, and `SIGINT`. This ensures cleanup even on crashes.

 

**Q: What is the BTEQ command to handle errors inside a script?**

`.IF ERRORCODE <> 0 THEN .GOTO ERRORHANDLER` â€” checks the error code after each SQL statement and jumps to an error label. `.SET MAXERROR 1` forces BTEQ to abort after the first error.

 

**Q: What does `chmod 2775` on a directory do?**

Sets SGID bit (`2`) + owner full (`7`) + group read-execute-write (`7`) + others read-execute (`5`). The SGID bit means all newly created files in that directory inherit the directory's group â€” critical for shared ETL output directories where multiple service accounts write files.
