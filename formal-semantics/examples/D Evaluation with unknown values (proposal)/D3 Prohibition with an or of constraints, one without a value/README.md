# D3 Prohibition with an `or` of Constraints, one without a value

Case 3 of the [comment of 23 November 2026](https://github.com/w3c/odrl/issues/175#issuecomment-7095008846) on issue [#175](https://github.com/w3c/odrl/issues/175). A proposal, not a result of the current semantics; the rules are in the README of folder D.

Policy D3 has two Constraints with the content of D2-1 and D2-2 and their own identifiers D3-1 and D3-2, combined in a LogicalConstraint with `or`. In D31 the Evaluation Request gives the current date-time 2024-06-01T10:00:00, and neither the request nor the State of the World gives a purpose. The request gives the action, the target and the party of the Prohibition, and there are no Refinements, so conditions 2 to 5 of "Semantics of Prohibitions" hold.

| D31 | Current semantics | Proposal |
|---|---|---|
| Constraint D3-1 (`dateTime` `lt` 2025-01-01) | not covered: the page has no semantics for the operands of a LogicalConstraint; the comparison alone gives satisfied | satisfied |
| Constraint D3-2 (`purpose` `eq` `ex:marketing`) | not covered: an operand of a LogicalConstraint; its value is also given nowhere | unknown |
| LogicalConstraint D3-or | not covered: the page has no semantics for a LogicalConstraint | satisfied, whatever the purpose is |
| Prohibition D3, activation state | not covered: its only Constraint is a LogicalConstraint | active |
| Action, target and party (`typeReport`, `targetReport`, `partyReport`) | true, true, true | true, true, true |
| `archive` by `assignee:55` of `photoAlbum:55`, control state | not covered: it depends on the activation state | prohibited |

The result is the same for every value the purpose may turn out to have, so the proposal reports it as definite.
