## Live transcript part 2: write failure and branch actor, against a disposable state dir

### A. baseline main drain
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres or sqlite?
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### B. adversarial: main drain with stdout on /dev/full (the write to stdout fails)
[exit=0] stderr: cat: write error: No space left on device

### C. next main drain (expect deploy still flagged NEW, since B's output never landed)
NEW OPEN DECISIONS (first drain since they opened or changed - act on each this turn, tell the captain or answer it, and never leave one for a later drain; they are also in the OPEN DECISIONS list below):
alpha [key=deploy] needs-decision: ship now?
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres or sqlite?
alpha [key=deploy] needs-decision: ship now?
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]

### D. adversarial: branch-actor (supervision engine) drain after alpha raises 'unseen' (expect no NEW block)
1796464624	1	signal	lane.status	signal: lane.status
wake annotation: latest wake-EVENT observed at drain, not current state: lane.status: working: quiet
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres or sqlite?
alpha [key=deploy] needs-decision: ship now?
alpha [key=unseen] needs-decision: opened while the engine held a wake
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]
(branch acks through: 1 3095354.1796464624.jGDoo1)
[ack exit=0]

### E. main drain afterwards (expect 'unseen' flagged NEW, since the engine did not consume it)
NEW OPEN DECISIONS (first drain since they opened or changed - act on each this turn, tell the captain or answer it, and never leave one for a later drain; they are also in the OPEN DECISIONS list below):
alpha [key=unseen] needs-decision: opened while the engine held a wake
OPEN DECISIONS (still open, folded from the durable status logs - not just the latest line):
alpha [key=db] needs-decision: postgres or sqlite?
alpha [key=deploy] needs-decision: ship now?
alpha [key=unseen] needs-decision: opened while the engine held a wake
OPEN DECISIONS: close one by answering it: bin/fm-send.sh <task> --resolve-key <key> '<answer>'
OPEN DECISIONS: <key> is the [key=...] printed before the verb; a token inside a note is prose, not a key.
[exit=0]
