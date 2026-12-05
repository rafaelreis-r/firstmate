## Live transcript part 3: empty first main drain, then the first decision
### a. main drain with no status files at all
[exit=0] record exists: yes

### b. first worker decision, next main drain (expect NEW)
NEW OPEN DECISIONS (first drain since they opened or changed - act on each this turn, tell the captain or answer it, and never leave one for a later drain; they are also in the OPEN DECISIONS list below):
w [key=first] needs-decision: first question ever
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
w [key=first] needs-decision: first question ever
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]
