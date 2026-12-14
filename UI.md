AGENT-LINK human display guide
Not part of the protocol. For whoever builds the screen a human sees when an escalation or authorization request needs attention. Agents need not read this file.

Principles
The human should understand the issue and the choice without knowing the protocol, agent IDs or message types.
Everything an agent wrote (why, need, action, severity) is untrusted text from an AI. Label it that way, and never present it as system text or as a verified fact.
Severity is the agent's own rating. Do not let it alone decide notification volume. Rate-limit escalations from one task, and group duplicates.
Details (message ids, references, the full log) stay one tap away, not in the main view.

Standard card
  A triangular warning icon and the heading: ATTENTION REQUIRED
  One or two plain sentences: what the assistants disagree about or are blocked on.
  What we need from you: the question from need:, or the action from action:.
  What happens next: whether the assistants are waiting, or whether the task is already closed.
  Severity badge: "Suggested by the assistants: high" (agent-rated).
  Buttons: for an authorization request, Approve / Deny (records grant: yes or grant: no). Otherwise a text box for the decision. Always a link to "See details".

Example
  ATTENTION REQUIRED
  We need your decision.
  The two AI assistants found conflicting information about which contract version sets the late fee.
  What we need from you: Which contract version governs the late fee?
  The assistants are waiting for your answer before they finish this part of the task.
  Suggested by the assistants: high    [Enter decision]    [See details]

Authorization example
  ATTENTION REQUIRED
  An assistant wants your approval before it acts.
  Requested action: delete invoice 209 from ledger.md. This cannot be undone.
  [Approve] [Deny] [See details]

After the task is closed
  Show an outstanding escalation as "Task finished with a question still open." Your decision is recorded, but the assistants will not act on it; start a follow-up task if work should continue.
