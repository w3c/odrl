# D1 Constrained prohibition whose Constraint has no value

Case 1 of the [comment of 23 November 2026](https://github.com/w3c/odrl/issues/175#issuecomment-7095008846) on issue [#175](https://github.com/w3c/odrl/issues/175). A proposal, not a result of the current semantics; the rules are in the README of folder D.

Policy D1 is policy A2 with its own identifiers: `archive` of `photoAlbum:55` by `assignee:55` is prohibited while `dateTime` `lt` 2025-01-01. In D11 the Evaluation Request asks about `archive` of `photoAlbum:55` by `assignee:55` and gives no request parameter, and the State of the World gives no current date-time. So the value of `dateTime` is not known. The request gives the action, the target and the party of the Prohibition, and there are no Refinements, so conditions 2 to 5 of "Semantics of Prohibitions" hold.

| D11 | Current semantics | Proposal |
|---|---|---|
| Constraint D1 (`dateTime` `lt` 2025-01-01) | no result defined | unknown |
| Prohibition D1, activation state | no result defined | unknown |
| Action, target and party (`typeReport`, `targetReport`, `partyReport`) | true, true, true | true, true, true |
| `archive` by `assignee:55` of `photoAlbum:55`, control state | no result defined | unknown: neither prohibited nor not-prohibited |

Either definite answer could be contradicted once the date-time is known: before 2025-01-01 the action is prohibited, from that day on it is not. The `dct:created` of the report is the time of the report, not a value of `dateTime`.
