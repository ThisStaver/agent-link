AGENT-LINK v1.2
Protocol for exactly two LLM agents, A and B, coordinating through one
append-only task log, with human oversight. This file defines behavior
only; it holds no task state.

Summary of changes from v1.1
  expiry            reporting-only -> terminalizes needs (EXPIRED)
  cancel ask/need   leaves escalations -> cascades to challenges/escalations
  cancel need       not possible -> new target kind
  defense status    any -> must be complete
  escalations       unbounded -> at most one OPEN per target
  re-challenge      allowed after confirm -> blocked (RESOLVED challenge)
  challenge target  allowed on terminal need -> blocked
  HUMAN_RESOLVED    fix/challenge allowed -> fix allowed; re-challenge blocked
  action_id         none -> optional on escalate
  priority          none -> optional on ask
  report            no exp/pri -> exp= and pri= on need line
  meta errors       E_FORMAT -> E_META

1 ROLES AND TRUST
[unchanged from v1.1]

2 LOG GRAMMAR
Encoding UTF-8, LF line endings. File: tasks/<task_id>.log.
Line 1, once:
meta v=1.2 spec=<commit_sha> task=<task_id> agents=A,B [prev=<task_id>] [authz=<ref>]
spec is the commit SHA of the pinned PROTOCOL.md; the relay verifies it.
prev is set when a task continues a reopened one.

Tokens, idempotency, escapes, claim line, ref, values: unchanged from v1.1.

Headers (fields separated by single spaces, in the order shown, each at most once)
submitted by an agent:  <type> [re=<target>] head=<head> [key=<key>]
stored message:         <id> <type> [re=<target>] head=<head> t=<ts> [key=<key>]
stored event:           <id> <type> [re=<target>] [by=<human>] [to=<task_id>] t=<ts>

Tag lines: <tag>: <value>   (one space after the colon; value non-empty, single line)
Escapes: \\ \n \| ; any other backslash sequence is invalid.

Message types and tags (R required, O optional, + repeat, otherwise once)
ask        re O; need R+; ok O; exp O; r O+; priority O          → v1.2: priority
result     re R; status R; c O+; r O+; why R if status partial or blocked
           if status blocked: first r must name an open ask or escalation
           if re is a challenge (defense): status must be complete
confirm    re R (result with status complete, or fix); no tags
fix        re R (claim); c R (exactly one); r R+
challenge  re R (claim); why R; r O+
escalate   re R (ask, need, or challenge); why R; need O; r O+;
           severity O; action O; action_id O                    → v1.2: action_id
cancel     re R (ask, need, challenge, or escalate); why R       → v1.2: need
close      re forbidden; r O+; why O

Events (transport only)
expire     re=<ask>; no tags
decide     re=<escalate> by=<human>; decision R; grant R iff escalation has action
cancel     re=<ask|need|challenge|escalate> by=<human>; why R    → v1.2: need
reopen     re=<close> by=<human> to=<task_id>; why O

3 OBJECTS AND STATES
[Objects unchanged except: need gains EXPIRED; escalation enforces one OPEN per target]

NEED, first match wins:
  CANCELLED
  EXPIRED      the ask expired while this need was non-terminal       → v1.2
  RESOLVED     current complete, pending empty, no DISPUTED claim in claims(need)
  ESCALATED    an OPEN escalation targets the ask, the need, or a challenge
               with status OPEN or ANSWERED on a claim in claims(need)
  OPEN         no result covers it
  PARTIAL, BLOCKED, REPORTED: status of current result
  claims(need) = claims whose root is current result, not CORRECTED

CLAIM: unchanged from v1.1 (CORRECTED, DISPUTED, HUMAN_RESOLVED, ACTIVE).

CHALLENGE: OPEN, ANSWERED, RESOLVED, CANCELLED. ESCALATED while OPEN/ANSWERED
and an OPEN escalation targets it.

ESCALATION: OPEN, RESOLVED, CANCELLED. authz: none, pending, granted, denied.

Closure
  can_close: every need is RESOLVED, CANCELLED, EXPIRED, or ESCALATED, and
             every challenge is RESOLVED, CANCELLED, or ESCALATED.
  outcome: escalated_unresolved if any escalation OPEN; else resolved if any
           need RESOLVED; else cancelled.

4 TRANSITIONS
Each accepted record applies its rows, then all derived states are recomputed.
Non-terminal need = not RESOLVED, CANCELLED, or EXPIRED.

ask X with k needs
  create X.1..X.k: current none, pending {}, cancelled no, expired no

result re=<ask>, <need>
  covers every non-terminal need of that ask, or the one named need
  each covered need: current := this result; pending := {this result} if
    complete, else {}
  each c: line becomes a claim: ACTIVE, root = this result
  → v1.2: rejected if the named need is EXPIRED (same as RESOLVED/CANCELLED)

result re=<challenge>  (defense)
  challenge OPEN or ANSWERED -> ANSWERED, answer := this result
  → v1.2: status must be complete (else E_STATE). A blocked defense is not
    a defense; the author must escalate instead.

confirm re=<unit U>
  if U already confirmed: no effect (accepted)
  else: remove U from pending of every need; each challenge whose answer is U
    -> RESOLVED; mark U confirmed

fix re=<claim C>
  C -> CORRECTED; new claim <fix>.1: ACTIVE, author = C.author, root = C.root
  each need whose current is C.root: pending gains this fix
  each challenge on C with status OPEN or ANSWERED -> ANSWERED, answer := this fix
  → v1.2: fix is allowed on HUMAN_RESOLVED (author may concede/correct after a
    human ruling); only CORRECTED blocks fix. The fix becomes the new pending
    unit; the need returns to REPORTED until confirmed.

challenge re=<claim C>
  new challenge: OPEN (C becomes DISPUTED)
  → v1.2: E_STATE if the sender already has a RESOLVED challenge on C
    (confirm ends the dispute; re-litigate via a new task or human reopen).
    CANCELLED challenges do not block re-challenge (the dispute flow's
    cancel-then-rechallenge path stays open).
  → v1.2: E_STATE if every need whose current is C.root is terminal
    (RESOLVED, CANCELLED, EXPIRED). A resolved need is not re-opened by
    challenge; use a new task.

escalate re=<ask, need, or challenge>
  new escalation: OPEN; authz := pending if action present, else none
  → v1.2: E_STATE if an OPEN escalation already targets the same target.
    At most one open escalation per target; this makes `decide` and the
    human UI unambiguous.
  → v1.2: E_STATE if target need is EXPIRED.

cancel re=<ask> X
  → v1.2: terminalize every non-terminal need of X (see below), then cancel
    any OPEN escalation targeting X.
cancel re=<need> N                                                → v1.2: new
  → v1.2: terminalize N, then cancel any OPEN escalation targeting N or, if
    every need of N's ask is now terminal, targeting that ask.
cancel re=<challenge> C
  OPEN or ANSWERED -> CANCELLED; claim returns to ACTIVE or HUMAN_RESOLVED
  if no other open challenge.
  → v1.2: also cancel any OPEN escalation targeting C.
cancel re=<escalate> E
  OPEN -> CANCELLED; authz pending -> none

terminalize need N (CANCELLED, or EXPIRED for expire)            → v1.2
  N -> CANCELLED (or EXPIRED); pending := {}; cancelled := yes
  every OPEN or ANSWERED challenge on a claim in claims(N) -> CANCELLED
  every OPEN escalation targeting N or targeting any challenge cancelled by
    the previous step -> CANCELLED
  if every need of N's ask is now terminal, every OPEN escalation targeting
    N's ask -> CANCELLED
  This is what prevents orphaned challenges and escalations when an ask or a
  need is withdrawn or expires.

close
  task closed; outcome fixed (as v1.1)
expire re=<ask> X
  → v1.2: if X has exp, ts >= exp, X not already expired, and X has a
    non-terminal need: terminalize every non-terminal need of X (EXPIRED),
    mark X expired. No longer reporting-only.
decide re=<escalate> E
  OPEN -> RESOLVED; authz := granted|denied from grant iff action present.
  if E targets a challenge with status OPEN or ANSWERED: it -> RESOLVED and
    its claim records HUMAN_RESOLVED.
reopen
  no state change; new log begins with prev=<this task>.

5 VALIDATOR
Reads in order, checks each record, applies §4, prints a report. Two
conforming validators produce identical reports. On rejection nothing is
appended and the code is returned.

Checks on a submitted agent message, first failure wins:
1  E_META          malformed meta line (validator reading the log, not
                   message submission)                             → v1.2
2  E_FORMAT        malformed header/tag/claim/id/key/timestamp; unknown type;
                   wrong fields for the type
3  E_ESCAPE        unknown backslash sequence
4  E_SENDER        an agent submitted an event type
5  E_CLOSED        task is closed
6  E_HEAD          head is not the last record's id (0 if empty)
7  E_TAGS          required tag missing, forbidden present, single-use repeats,
                   or value not allowed
8  E_TARGET        re names no existing record/index, or wrong kind
9  E_SENDER        wrong role (as v1.1, plus: cancel re=<need> by anyone but
                   the need's ask sender)
10 E_STATE         as v1.1, plus:
                   result: named need is EXPIRED
                   defense: status is not complete
                   challenge: sender has a RESOLVED challenge on the claim;
                              every need whose current is C.root is terminal
                   escalate: target need is EXPIRED; an OPEN escalation already
                              targets the same target
                   cancel re=<need>: need is terminal
11 E_STALE         as v1.1
12 E_CLOSE_BLOCKED as v1.1

Transport records: as v1.1, plus expire does state changes (§4), and
E_META applies when reading the log.

Report
head=<id> ts=<ts> closed=<yes|no> outcome=<...|-> can_close=<yes|no|->
  blockers=<refs or ->
need <ref> <STATE> pending=<ids or -> exp=<ts or -> pri=<level or ->   → v1.2
claim <ref> <STATE> author=<A|B>
challenge <id> <STATE> claim=<ref>
escalation <id> <OPEN|RESOLVED|CANCELLED> target=<ref> authz=<...>
expired <ask ids or ->

The report omits ok: text; a confirmer must read the ask record to judge ok.

6 AGENT CONDUCT
As v1.1, plus:
  Do not cancel-and-rechallenge the same claim repeatedly without new
  evidence; the protocol permits it, but it is a cost you impose on the peer.
  A blocked defense is not allowed; if you cannot produce evidence, escalate.
  Confirm is irreversible in the sense that a confirmed need can no longer be
  re-opened by challenge; treat it as a final judgment for this task.

7 BOOTSTRAP
As v1.1.
