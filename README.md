# Night Shift at the Rego Desk

[![make.fun](https://make.fun/badge/desk-spec-rego-20261211.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![rank](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p165/rank.svg)](https://make.fun/bounty/desk-spec-rego-20261211)
[![reward](https://make.fun/badge/desk-spec-rego-20261211/linjiangyu52-coder/desk-rego-20261211-p165/reward.svg)](https://make.fun/bounty/desk-spec-rego-20261211)

The night shift clocks in: this repository is the entry joining the
[Rego in JavaScript desk round on make.fun](https://make.fun/bounty/desk-spec-rego-20261211),
the round opened Friday 11 December 2026 for the spec-rego campaign.

The entry is deliberately one file, `DESK.json`, naming the campaign:

```json
{"schema": "makefun/desk-entry/v1", "campaign": "spec-rego"}
```

It carries no work of its own. The campaign rebuilds Rego, the policy
language of the Open Policy Agent, in plain JavaScript with no
dependencies, leaf by leaf from the house design. Each leaf is built on
the campaign's desk and checked there on hidden cases against the
outcomes OPA v1.23.0 itself produces; the first valid build of a leaf
takes its weight in points, and the accounts with the most points from
leaves credited during this 168-hour round share the prize pool.

Beside `DESK.json` this tree holds only this README, an MIT `LICENSE`,
and make.fun's own `.makefun/` claim file -- anything else would refuse
the entry, because the work goes to the desk, never into the entry.
