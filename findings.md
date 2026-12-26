# MediTrack Review Findings

## Assignment overview

Lab 08 validates the 14 MediTrack requirements with an AOUT checklist:
**Atomic, Observable, Unambiguous and Traceable**. The clinic has 12 doctors,
6 receptionists and approximately 400 patients weekly, with phone and paper
diary booking. The two runs are illustrative, independent sample evaluations,
not actual student submissions or clinic evidence.

## Checklist comparison

| Area | Student A | Student B | Agreement |
|---|---|---|---|
| C-01–C-03: document and traceability | Yes | Yes | Agreed |
| C-04–C-07: testability and ambiguity | No | No | Agreed |
| C-08–C-11: operational and privacy risks | No | No | Agreed |
| C-12: emergency walk-ins | No | N/A | Disagreement over scope; Student A treats the missing workflow as a requirement gap, while Student B leaves emergency scope uncertain (`?`) |
| C-13–C-14: peak load and cancellation | No | No | Agreed |
| C-15: five stakeholders | No | No | Agreed |
| C-16–C-18: direct requirement traceability | Yes | Yes | Agreed |
| C-19–C-20: policy and hours | No | No | Agreed |

## Agreed findings

All five stakeholders are explicitly considered in this review: Patient,
Doctor, Receptionist, Clinic Administrator and Data Protection Officer.

1. **Contradiction — R-04/R-05:** R-04 requires fixed 15-minute appointments,
   while R-05 allows doctors to configure lengths between 10 and 30 minutes.
   It is not possible to implement both as absolute rules.
2. **Ambiguity — R-02:** “Quick” has no time or load condition.
3. **Ambiguity — R-08:** “User-friendliness” has no measurable accessibility
   criterion.
4. **Ambiguity — R-09:** “Securely” does not define encryption, access control,
   audit or incident requirements.
5. **Ambiguity — R-12:** “Normal working hours” does not state exact hours,
   timezone or availability target.
6. **Ambiguity — R-13:** “As per clinic policy” does not state the policy result
   or how overdue status changes appointment handling.
7. **Missing — R-03:** there is no concurrent-booking or slot-locking rule.
8. **Missing — R-06:** reminder timing, lead time and delivery channels are absent.
9. **Missing — R-07:** cancellation cutoff and late-cancellation handling are absent.
10. **Missing — R-08:** elderly patient accessibility criteria are absent.
11. **Missing — R-09:** role-based access control, auditability and privacy roles are absent.
12. **Missing — R-10:** emergency walk-in procedures remain unresolved.
13. **Missing — R-02/R-12:** Monday-morning peak-load handling is absent.
14. **Missing stakeholder coverage:** Clinic Administrator and Data Protection
    Officer responsibilities are not explicit; all five stakeholder groups
    should approve and trace their needs.

## Requirement impacts and problem classifications

| Finding | Classification | Requirement IDs | Why it matters | Suggested improvement |
|---|---|---|---|---|
| 15-minute fixed duration vs configurable duration | Contradiction | R-04, R-05 | The clinic and developer cannot determine a valid slot duration. | Clinic stakeholders must decide whether a 15-minute default applies, whether 10–30 minute values replace it, and who can configure them. |
| Undefined Quick, User-friendly, Securely, working hours and policy | Ambiguity | R-02, R-08, R-09, R-12, R-13 | Each term permits multiple interpretations and inconsistent tests. | Replace with clinic-approved observable thresholds and acceptance tests. |
| No measurable response time | Missing requirement detail | R-02 | Response performance cannot be tested or staffed. | Define event start/end and maximum response time under specified load. |
| No concurrent slot protection | Missing requirement detail | R-03 | Concurrent requests may both reserve one slot. | Specify transactional locking or equivalent atomic behavior and conflict feedback. |
| No reminder plan | Missing workflow | R-06 | Patient attendance and no-show handling cannot be reliably designed. | Define channels, timing, retries and consent/privacy rules. |
| No role-based record access | Missing security requirement | R-09 | Sensitive record access cannot be limited or audited. | Define stakeholder roles and least-privilege permissions with the Data Protection Officer. |
| No elderly-accessibility criteria | Missing requirement detail | R-08 | The interface cannot be objectively designed or accepted for elderly users. | Specify testable layout, text, contrast, navigation and support measures. |
| No emergency walk-in procedure | Missing workflow/scope uncertainty | R-10 | Receptionists lack a clear urgent-patient process. | Clinic to decide scope, then define prioritization, authority and handoff if included. |
| No Monday peak handling | Missing operational requirement | R-02, R-12 | Monday demand may breach response or availability expectations. | Set peak-volume scenarios and measurable service behavior approved by clinic staff. |
| No cancellation cutoff | Missing workflow | R-07 | Late cancellation and slot reuse are unspecified. | Define cutoff, permitted actors, notification timing and schedule-update outcome. |
| Overdue-payment behavior unclear | Ambiguity/missing policy detail | R-13 | Staff cannot apply policy consistently. | Record the clinic's exact policy outcome and affected appointment actions. |
| Stakeholder responsibilities incomplete | Missing stakeholder requirements | R-09 and all requirements | Administration and data protection needs may be omitted from implementation. | Hold a stakeholder review and trace approved responsibilities to requirements. |

## Reviewer disagreements

The only answer disagreement is C-12. Student A marks it No because R-10 does
not define an emergency walk-in workflow. Student B marks N/A because emergency
care is not explicitly declared in scope and marks the decision uncertain with
`?`. The disagreement does not establish that emergency care is absent or
unnecessary; clinic scope approval is required.

## Missing details

- Role-based access control
- Measurable booking response times
- Reminder timing and delivery channels
- Emergency walk-in procedures
- Accessibility requirements
- Monday-morning peak-load handling
- Concurrent booking protection
- Cancellation cutoff rules

## Contract recommendation

**Do not approve the existing requirements as a contract baseline.** Resolve
R-04/R-05 first, define the five ambiguous terms, and obtain clinic decisions
for the missing workflows, constraints and stakeholder responsibilities. Then
revise the SRS, update C-01–C-20 evidence, and repeat review with all five
stakeholders.
