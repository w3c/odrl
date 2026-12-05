# D2 Prohibition with an `and` of Constraints, one without a value

Case 2 of the [comment of 23 November 2026](https://github.com/w3c/odrl/issues/175#issuecomment-7095008846) on issue [#175](https://github.com/w3c/odrl/issues/175). A proposal, not a result of the current semantics; the rules are in the README of folder D.

Policy D2 is policy A2 with its own identifiers and one more Constraint, `purpose` `eq` `ex:marketing`. The two, D2-1 and D2-2, are combined in a LogicalConstraint with `and`. In D21 the Evaluation Request gives the current date-time 2026-03-01T10:00:00, and neither the request nor the State of the World gives a purpose. The request gives the action, the target and the party of the Prohibition, and there are no Refinements, so conditions 2 to 5 of "Semantics of Prohibitions" hold.

| D21 | Current semantics | Proposal |
|---|---|---|
| Constraint D2-1 (`dateTime` `lt` 2025-01-01) | not covered: the page has no semantics for the operands of a LogicalConstraint; the comparison alone gives not-satisfied | not-satisfied |
| Constraint D2-2 (`purpose` `eq` `ex:marketing`) | not covered: an operand of a LogicalConstraint; its value is also given nowhere | unknown |
| LogicalConstraint D2-and | not covered: the page has no semantics for a LogicalConstraint | not-satisfied, whatever the purpose is |
| Prohibition D2, activation state | not covered: its only Constraint is a LogicalConstraint | inactive |
| Action, target and party (`typeReport`, `targetReport`, `partyReport`) | true, true, true | true, true, true |
| `archive` by `assignee:55` of `photoAlbum:55`, control state | not covered: it depends on the activation state | not-prohibited |

The result is the same for every value the purpose may turn out to have, so the proposal reports it as definite.
