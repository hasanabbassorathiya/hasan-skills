# Outbound & Activation loops — full specs

Full nine-part specs for the loops indexed in `loop-catalog.md`. The catalog's universal rules apply to every spec here — read them before running or adapting a loop.

## Outbound

### The signal-sweep loop
- **Check cadence**: Daily (product-usage signals: on trigger, within minutes)
- **Acts when**: A new signal fires on an ICP-fit account that isn't already in a sequence, a customer, or suppressed.
- **Purpose**: Reach accounts while the reason to reach them is fresh.
- **Skills used**: `prospecting`, `cold-email`
- **Loop body**:
  1. Pull new signals since the last run: job posts, job changes of past champions, identified website visits, funding, product-usage triggers, social engagement.
  2. Drop accounts outside the ICP, already in a sequence, customers, open deals, and anything on the suppression list.
  3. Score and tier the rest; find and verify the contact who owns the problem.
  4. Match each to its play (see the prospecting skill's signal plays reference). For gap plays, check the gap and save the evidence (date, URL or screenshot); no evidence means no gap play.
  5. Stage the first touch.
- **Self-check**: Is the signal inside its freshness window? For gap plays, was the gap verified within the last 7 days? Does the account still pass the ICP check? Is the email verified within the last 7 days?
- **State / idempotency**: Key on account + signal type + signal date; never enroll the same account twice for the same signal, and respect a cooldown after any previous sequence.
- **Stop / bail-out**: No fresh signals → log "no action." Halt if a signal source fails rather than acting on partial data. First touches for Tier 1 go to a human for approval.
- **Output**: Enrolled or staged contacts, each with its signal, tier, and play.

### The reply-triage loop
- **Check cadence**: Every 15–30 minutes during business hours
- **Acts when**: A new reply arrives on any outbound channel.
- **Purpose**: Turn replies into meetings fast and stop every other channel the moment someone answers.
- **Skills used**: `cold-email`, `revops`
- **Loop body**:
  1. Collect new replies from the sending tool, LinkedIn tool, and dialer notes.
  2. Classify each (positive, information request, objection, not now, referral, out of office, wrong person, unsubscribe, bounce).
  3. Stop all sequences for that contact on every channel.
  4. Act on the safe types directly (suppress unsubscribes and bounces, pause for out-of-office, set reminders for not-now) and draft responses for the rest.
  5. Alert a human immediately on positive replies.
- **Self-check**: Is the classification confident? Anything ambiguous goes to a human. Does a draft make any claim not in the approved sources?
- **State / idempotency**: Track processed message IDs; never answer the same reply twice.
- **Stop / bail-out**: No new replies → exit quietly. Never send a drafted response to a positive, objection, or referral reply without approval until the agent's accuracy has been proven.
- **Output**: Updated CRM stages, suppression updates, drafted responses, and positive-reply alerts. See the cold-email skill's reply handling reference.

### The cold-domain health loop
- **Check cadence**: Daily for bounces; weekly for placement and reputation
- **Acts when**: A sending domain or mailbox crosses a stop-loss threshold.
- **Purpose**: Protect cold sending infrastructure before a bad week burns domains.
- **Skills used**: `cold-email`
- **Loop body**:
  1. Pull per-mailbox and per-campaign bounce rates, spam complaints, and reply rates.
  2. Weekly: run seed placement tests, check Google Postmaster Tools and Microsoft SNDS, and check blocklists.
  3. Pause campaigns over 2% bounces; pull mailboxes under ~70% inbox placement into warmup; flag domains on blocklists.
  4. Swap in spare warmed domains to keep volume steady.
- **Self-check**: Is the drop one bad list or the infrastructure? A single campaign's bounces point at the list; every campaign on a domain dropping points at the domain.
- **State / idempotency**: Track each mailbox's status (active, warming, paused, retired) with dates.
- **Stop / bail-out**: All healthy → log. Escalate immediately on spam complaints near 0.1% or a primary-domain problem.
- **Output**: A health table and the actions taken. Thresholds are in the cold-email skill's deliverability reference. (For lifecycle and marketing email, use the email-deliverability loop.)

### The sequence-retro loop
- **Check cadence**: Weekly
- **Acts when**: Sequences have enough new sends to compare (roughly 300+ per variant).
- **Purpose**: Keep what works, kill what doesn't, and learn which signals, segments, and channels produce meetings.
- **Skills used**: `cold-email`, `prospecting`, `analytics`
- **Loop body**:
  1. Pull, per sequence, step, segment, signal, and channel: sends, replies, positive replies, meetings.
  2. Compare against the previous period and against each other.
  3. Read the no-reasons and objections from the reply log.
  4. Propose: retire losing sequences, test one new variant, and shift volume toward the best signal-and-segment pairs.
- **Self-check**: Are the samples big enough? Did deliverability change in the period (check the cold-domain health log) before blaming copy?
- **State / idempotency**: Keep each week's results; log which recommendations were adopted.
- **Stop / bail-out**: Too few sends to judge → report volumes only. Never judge on open rates.
- **Output**: A one-screen retro with 3 recommendations.

### The reply-fed expansion loop
- **Check cadence**: Monthly
- **Acts when**: Roughly 30 or more positive replies and booked meetings have built up since the last run, enough to see a pattern.
- **Purpose**: Let the people who actually reply correct who gets targeted next, and source new accounts that look like them.
- **Skills used**: `prospecting`, `cold-email`, `revops`
- **Loop body**:
  1. Pull positive replies and booked meetings from the reply-triage log since the last run, each with its sequence, segment, and signal.
  2. Enrich each replier: role, seniority, company size, industry, stack, and the signal that was live when they replied.
  3. Compare the repliers with everyone who was sent to. For each trait, set its share of positive replies against its share of sends.
  4. Group the over-represented traits into two to four micro-segments, each sharing one trait and one pain. Drop any group built on fewer than about 8 repliers.
  5. Source lookalike accounts for each micro-segment (see the prospecting skill's sourcing reference). Remove customers, open deals, accounts already in a sequence, and everyone on the suppression list.
  6. Propose each as a named segment with its size, the evidence behind it, and a draft angle built on what its repliers said. Stage it for approval.
- **Self-check**: Is the trait over-represented among repliers, or just common on the list? Were the replies positive, or only polite? Did one campaign, one sender, or one week produce most of them? Does the micro-segment still pass the ICP's disqualifiers?
- **State / idempotency**: Tag each expansion segment with the run date and the repliers behind it. Never source the same lookalike set twice. Record which segments were approved, so the sequence-retro loop reports them separately from the base list.
- **Stop / bail-out**: Too few positive replies → log "not enough replies yet" and exit. No trait over-represented → report "repliers match the ICP" and change nothing. Never enroll an expansion segment without human approval, and never re-add anyone who opted out or received a breakup email. Retire an expansion segment that trails the base list after about 300 sends.
- **Output**: One table: micro-segment, defining trait, repliers behind it, share of sends against share of positive replies, lookalike count, and draft angle. Add one line if the evidence says the ICP itself should change.

*Adapted from Julien Lieben's autoresearch loop playbook (ColdIQ, November 2026).*

---

## Activation

### The onboarding drop-off loop
- **Check cadence**: Weekly
- **Acts when**: An onboarding step's drop exceeds benchmark or regresses vs. last period.
- **Purpose**: Find and fix the biggest leak between signup and first value.
- **Skills used**: `onboarding`, `analytics`, `cro`
- **Loop body**:
  1. Pull the activation funnel step-by-step (signup → key action → aha).
  2. Identify the worst-dropping step vs. benchmark and last period.
  3. Diagnose likely cause; propose one focused fix + how to measure it.
- **Self-check**: Enough new users through the funnel for step rates to be significant?
- **State / idempotency**: Track which fixes were already proposed/shipped; measure their effect before re-touching.
- **Stop / bail-out**: Sample too small → widen window or skip.
- **Output**: One prioritized activation fix with a measurement plan.

### The signup-funnel-leak loop
- **Check cadence**: Weekly
- **Acts when**: A signup/checkout step regresses vs. baseline.
- **Purpose**: Keep the signup/checkout path converting as the site changes.
- **Skills used**: `signup`, `cro`, `analytics`, `ab-testing`
- **Loop body**:
  1. Pull conversion by step across the signup/checkout flow.
  2. Compare to baseline; flag regressions (a deploy or copy change may have hurt it).
  3. Draft a hypothesis + test for the worst step (hand test execution to `ab-testing`).
- **Self-check**: Rule out tracking breakage before declaring a real drop.
- **State / idempotency**: Track open regressions + running tests; don't start a conflicting test.
- **Stop / bail-out**: No regression and no test-worthy idea → skip.
- **Output**: A prioritized experiment brief for `ab-testing`.

### The lead-capture-asset loop
- **Check cadence**: Monthly
- **Acts when**: A lead magnet, free tool, or opt-in underperforms on capture rate.
- **Purpose**: Keep top-of-funnel capture assets (lead magnets + free tools) converting visitors to leads.
- **Skills used**: `lead-magnets`, `free-tools`, `cro`, `popups`
- **Loop body**:
  1. Pull view → capture conversion for each lead magnet, free tool, and opt-in.
  2. Flag underperformers vs. benchmark; diagnose (offer, placement, form friction, targeting).
  3. Propose a fix or refresh (new angle, better placement, reduced friction).
- **Self-check**: Enough traffic per asset for the capture rate to be meaningful?
- **State / idempotency**: Track last-optimized date per asset; cooldown before re-touching.
- **Stop / bail-out**: All assets healthy → skip.
- **Output**: A prioritized fix per underperforming asset.

### The feature-adoption loop
- **Check cadence**: Weekly
- **Acts when**: A sticky/valuable feature is underused by a segment that would benefit.
- **Purpose**: Drive adoption of the features that correlate with retention.
- **Skills used**: `onboarding`, `emails`, `analytics`
- **Loop body**:
  1. Identify high-retention-correlated features and the segments not using them.
  2. Pick the highest-leverage feature × segment.
  3. Draft an in-app nudge or email to drive adoption.
- **Self-check**: Is the feature genuinely valuable to that segment, or would the nudge be noise? Don't push features people rationally skip.
- **State / idempotency**: Track who's already been nudged for which feature; enforce a cooldown; suppress adopters.
- **Stop / bail-out**: No clear feature × segment gap → skip.
- **Output**: A staged adoption nudge.

