# D Evaluation with unknown values (proposal for issue #175)

These three examples follow up issue [#175](https://github.com/w3c/odrl/issues/175) and the three cases of the [comment of 23 November 2026](https://github.com/w3c/odrl/issues/175#issuecomment-7095008846). They are a proposal for the Community Group to discuss. Their compliance reports are proposed expected reports, not results of the current semantics.

The [formal semantics](https://w3c.github.io/odrl/formal-semantics/), as of commit `912607f` of 3 December 2026, assumes that all values required to calculate the conditions are known, and it does not define a result for an input where one is not. In [#175](https://github.com/w3c/odrl/issues/175#issuecomment-7307984309) Nicoletta Fornara put this as "it is impossible to provide a result". The column "Current semantics" of each example says this. The page has no semantics for a LogicalConstraint, and the Community Group has not defined `and` and `or` between known and unknown values (#175, 1 December). The column "Proposal" gives the result that the rules below compute.

## Where an unknown value comes from

A Constraint is unknown when the value of its left operand is given neither in the Evaluation Request nor in the State of the World. The evaluator does not take a value from anywhere else, such as the current date-time from its own clock. This is the only source of unknown in these examples. A value that is given but is null, and a value of an entity that does not exist, are outside them.

In the examples A21, A22, B11 and B12 a value is given as a request parameter whose `describesFeature` names what it describes, `sotw:CurrentXSDDateTime` for the current date-time in A21 and A22, a DBpedia resource in B11 and B12. D21 and D31 give such a parameter for the date-time and none for a purpose. As in A2, the right operand 2025-01-01 is an `xsd:date` and the request parameter an `xsd:dateTime`; the date-times of D21 and D31 are months away from that day.

## How unknown propagates

| Level | Satisfied, active or prohibited | Not-satisfied, inactive or not-prohibited | Unknown |
|---|---|---|---|
| A Constraint | the value is given and the comparison holds | the value is given and the comparison does not hold | the value is given nowhere |
| A LogicalConstraint with `and` or `or` | by the tables of strong Kleene logic below | by the same tables | by the same tables |
| The activation state of a Prohibition, over the Constraints and LogicalConstraints it refers to with `odrl:constraint` | every one is satisfied | at least one is not-satisfied | otherwise |
| The control state of action a | the Prohibition is active and conditions 2 to 5 of "Semantics of Prohibitions" hold | the Prohibition is inactive, or one of conditions 2 to 5 fails (within the scope below) | otherwise: a is neither prohibited nor not-prohibited |

Strong Kleene logic is used because it gives a definite result only when that result is the same for every value of the unknown operands. With S for satisfied, N for not-satisfied and U for unknown:

| `and` | S | N | U |
|---|---|---|---|
| S | S | N | U |
| N | N | N | N |
| U | U | N | U |

| `or` | S | N | U |
|---|---|---|---|
| S | S | S | S |
| N | S | N | U |
| U | S | U | U |

An unknown operand does not make the result unknown when the other operand decides it, so a definite result stays the same whatever value the unknown one turns out to have. In D2 the `and` is not-satisfied whatever the purpose is, and in D3 the `or` is satisfied whatever it is. The tables can also give unknown where every value would give the same result, as for `dateTime lt d` `or` `dateTime gteq d` without a date-time. Such cases are outside these examples.

## What the compliance reports contain

The reports have the form of the ProhibitionReport of A21 and A22, with `report:sotw` and a Boolean `report:partyReport` as in C21. Two parts of them belong to the proposal. The value `report:unknown` of `satisfactionState`, `activationState` and `controlState` is not in the current report vocabulary. The ConstraintReport of a LogicalConstraint holds a ConstraintReport for each of its operands, which the current vocabulary does not define either; it reuses the property `constraintReport`, and the name is open. `report:unknown` is not `report:not-checked` of A11 and C21, which marks a part that the evaluator did not evaluate: unknown marks a Constraint that it evaluated and could not decide. The reports show every operand. Whether an evaluator may skip an operand once the result is decided, and report it as `report:not-checked`, is left open. The identifiers in each report start with its Evaluation Request (`policy-report/D11/…`), while the reports of A21 and A22 share `policy-report/A2`.

## Scope

Each example has one Prohibition, no Permission and no conflict between Rules, and its request gives the action, the target and the party. There are no Refinements. A missing party, target or value of a Refinement, the operators `xone` and `andSequence`, and how an unknown control state enters the result of a Policy under the closed or the open Behaviour are not covered. The proposal does not report an unknown control state as not-prohibited. These examples have no Behaviour file, and their reports have no `result`, which the page marks as pending to be written, so the default closed Behaviour changes no value in them. A comparison that the vocabulary does not decide, such as `isA` without a stated relation (V1-2 in #175), hierarchies and mappings between vocabularies are outside these examples.

Each example has its policy in its folder and a subfolder (D11, D21, D31) with the Evaluation Request, the State of the World and the compliance report, named like `evaluationrequestA22.json`, `stateC23.json` and `compliancereportA22.json`.

| Example | Policy | What it shows |
|---|---|---|
| D1 | D1, policy A2 with its own identifiers | The value is missing, and the result is unknown at every level. |
| D2 | D2, an `and` of a Constraint with the content of the Constraint of A2 and `purpose` `eq` `ex:marketing` | An unknown operand of `and` that does not change the result. |
| D3 | D3, Constraints with the content of those of D2, with `or` | An unknown operand of `or` that does not change the result. |

Author: Dmitri Chistyakov.
