## Live transcript: bin/fm-wake-drain.sh (main actor) against disposable state dir

### 1. first main drain with one decision already open (expect baseline, no NEW block)
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres or sqlite?
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]
record file: 1 line(s)

### 2. a worker raises a new decision (expect NEW block with beta/creds only)
NEW OPEN DECISIONS (first drain since they opened or changed - act on each this turn, tell the captain or answer it, and never leave one for a later drain; they are also in the OPEN DECISIONS list below):
beta [key=creds] blocked: need API token
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres or sqlite?
beta [key=creds] blocked: need API token
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### 3. drain again with nothing changed (expect no NEW block, both still in standing list)
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres or sqlite?
beta [key=creds] blocked: need API token
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### 4. alpha changes its note (expect NEW for alpha/db)
NEW OPEN DECISIONS (first drain since they opened or changed - act on each this turn, tell the captain or answer it, and never leave one for a later drain; they are also in the OPEN DECISIONS list below):
alpha [key=db] needs-decision: postgres, sqlite, or duckdb?
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres, sqlite, or duckdb?
beta [key=creds] blocked: need API token
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### 5. creds resolved (expect no NEW, creds gone from standing list)
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres, sqlite, or duckdb?
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### 6. creds reopens after a drain saw it resolved (expect NEW for beta/creds)
NEW OPEN DECISIONS (first drain since they opened or changed - act on each this turn, tell the captain or answer it, and never leave one for a later drain; they are also in the OPEN DECISIONS list below):
beta [key=creds] blocked: need API token
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres, sqlite, or duckdb?
beta [key=creds] blocked: need API token
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### 7. adversarial: output consumer closes early (head -c 1), drain output lost
(output discarded)

### 8. next drain after lost output (expect deploy still shown as NEW)
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres, sqlite, or duckdb?
alpha [key=deploy] needs-decision: ship now?
beta [key=creds] blocked: need API token
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### 9. adversarial: branch-actor drain (FM_SUPERVISION_ACTOR=branch) after alpha raises branchonly (expect no NEW block)
wake drain: no branch-eligible row snapshot at /tmp/fm-drain-live-01M92/state/.branch-eligible-rows; refusing to guess what this actor may consume
[exit=1]

### 10. main drain afterwards (expect branchonly flagged NEW)
NEW OPEN DECISIONS (first drain since they opened or changed - act on each this turn, tell the captain or answer it, and never leave one for a later drain; they are also in the OPEN DECISIONS list below):
alpha [key=branchonly] needs-decision: engine sees first
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres, sqlite, or duckdb?
alpha [key=deploy] needs-decision: ship now?
alpha [key=branchonly] needs-decision: engine sees first
beta [key=creds] blocked: need API token
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

NOTE (tester): steps 7-8 are a harness artifact, not a product failure. The drain's output fits in the
pipe buffer, so the write succeeded before `head -c 1` closed the pipe, and no writer could detect
that loss. live-drain-transcript-part2.md (step B) repeats the case with a real stdout write
failure (/dev/full), and there the decision correctly stays NEW for the next drain.
Step 9 refused because no branch grant was set up. Part 2 (step D) covers the branch actor with a
real grant.
