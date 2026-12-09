# Evals: what "good" means and how it is measured

The agents grade themselves every Monday against the owner's own decisions. Nothing in this file is opinion about the owner's choices; the choices are the ground truth, and the agents are what is being measured. The eval task (`tasks/10-evals.md`) writes one document per run to the `evals` collection; the Scorecard page renders the latest.

## Ground truth

- **The owner's tier** (`myTier`, set by clicking a lead's tier badge) outranks everything.
- Otherwise, **status** is the label: `interested` or `applied` means a good fit (the agents should have tiered it 1 or 2); `passed` means a poor fit (3 or 4). `closed` and `new` carry no fit label.
- For stored-tier metrics the eval uses `tierAtDecision` (the tier the owner saw when they chose) rather than the current tier, so later re-tiering by research or the Chrome check cannot hide a miss.
- Leads the owner added by hand count only through `myTier`, since no agent tiered them.

## Suite 1: fit and tiering (runs in the cloud)

| Metric | Means | Target (`config.evals.targets`) |
|---|---|---|
| `missedGoodRate` | Share of leads the owner marked Interested or Applied that the agents had tiered 3 or 4 | ≤ 0.10 |
| `falseTier1Rate` | Share of Tier 1 leads the owner passed on | ≤ 0.15 |
| `myTierExact` | Agreement between the agent's tier and the owner's own tier, exact | ≥ 0.60 |
| `myTierWithinOne` | Same, within one tier | ≥ 0.90 |

A blind re-grade: a sub-agent that has not seen the stored tiers re-tiers up to `regradeMaxLeads` recent leads from the posting text and the current fit rules, and the eval reports where the blind grade disagrees with the stored one. Disagreements that cluster (the same domain, the same title pattern) become proposals.

## Suite 2: open/closed accuracy (needs Chrome)

| Metric | Means | Target |
|---|---|---|
| `openPrecision` | Of a random sample of `openAuditSample` leads marked open, the share that are really open when checked in a real browser | ≥ 0.95 |
| `fixedClosedCasesPassed` | Leads in `config.evals.fixedVerificationCases` (postings known to be closed that a text fetch once called open) still read as closed | all |

Leads found closed in the audit sample are closed by the eval; that is the one write it makes to `leads`.

## Proposals, never edits

The eval may propose changes to the fit rules, the search queries or the tier definitions, with the disagreements that motivated each one. It never edits `config/settings` itself. The owner approves or rejects each proposal on the Scorecard; an approved change is applied through Search setup like any other edit, with a changelog entry.

## Reading the Scorecard

- Red on a metric means the target was missed that week; the proposals underneath usually explain why.
- A target that is never met for three weeks is a sign the rule, not the agent, is wrong: look at `tiering.coreMatchDomains` and `hardGaps` first.
- The usage sweep (`tasks/11-usage.md`) and the voice review (`tasks/12-voice.md`) share the Scorecard but are separate measurements: where the agents spend time, and how the owner's edits differ from the agents' drafts.

## Turning it off

Set `evals.schedule` to empty or delete the task. The system runs without it; the Scorecard's eval tiles stay blank.
