# AccuKnox - Product Management Trainee assignment

## The assignment

AccuKnox's Product Management Trainee process asks for a short product assignment: pick one of three topics, write a short problem statement with the persona read, sketch a 2-3 screen wireframe with notes, and add a one-page write-up covering features, prioritisation and success metrics.

The three topics offered were:

1. Cloud Posture Dashboard
2. Alert Triage Workflow
3. IAM Permissions Explorer

## Topic chosen: Alert Triage Workflow

Chosen over the other two because triage is an operations problem rather than a visualisation problem. A posture dashboard and a permissions explorer both start from "show the data well". Triage starts from "someone has to decide, under time pressure, whether to close this alert", and that decision is where a security product earns or loses its user's trust.

The problem as framed in the one-pager: a 200-alert queue is usually about 38 questions. It is sorted by severity, which measures how bad the alert would be if it were real, not the chance the analyst gets it wrong. The context needed to decide lives in five other tools, so four minutes of a five-minute decision is spent fetching. And the close is a click with no reason attached, so the same alert returns next week and gets investigated again by someone else. Detection is not the bottleneck; the decision is.

The persona: a first or second-year cloud security analyst on a three-person team at a 300-1,500 person company. Security is part of her job, not all of it. She rotates on-call weekly and has not seen most of these alerts before.

The design position taken:

- Sort the queue on the risk of a wrong close, not on raw severity, using four rules printed on the screen: changed in the last 24 hours, never fired on this workload, no owner, then age.
- Put the evidence for one decision on one screen, and say plainly what the tool could not check instead of looking complete.
- Make the close produce a record (reason code, what was checked, a frozen copy of the evidence) and a narrow, expiring suppression rule that previews what it would have hidden over the last 90 days before it can be saved.

The one-pager also covers what would be built first and in what order, what would not be built yet (auto-remediation, an ML risk score as the primary sort, a query language, case management, more detection rules), the 90-day success metrics, the main risk being designed against (a rule that quietly hides a real attack), and the development action items.

## Files

- `accuknox-one-pager-d1f6b002.pdf` - the one-page write-up: problem, persona, features, prioritisation, success metrics, risks, action items.
- `accuknox-01-queue-4a0018e1.png` - screen 1, the shift queue: 214 alerts grouped into 38 decisions, sorted by risk of a wrong close, with the sort rules shown.
- `accuknox-02-decision-e8e86d9a.png` - screen 2, the decision screen: what happened in order, what it touched, what changed in 24 hours, what the rule has done before, what the tool could not read, and the three outcomes with a reason code.
- `accuknox-03-closeout-8a0546af.png` - screen 3, the close: the narrow rule with its conditions, the 90-day preview of what it would have hidden, who approves and when it expires, and the record kept.

## Note on the wireframes

The wireframes were rendered from a simple design file rather than built in Figma.
