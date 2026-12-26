# Illustrative Review Run B

**Perspective:** Student B — stakeholder coverage, operational risks and missing workflows  
**Reviewer:** Student B (illustrative)  
**Start time:** `[YYYY-MM-DD HH:MM:SS; placeholder]`  
**End time:** `[YYYY-MM-DD HH:MM:SS; placeholder]`

No actual student submission or clinic evidence is represented. `?` marks
uncertain sample interpretations.

| ID | Item | Answer | Evidence | Where question came from |
|---|---|---|---|---|
| C-01 | Is the SRS title, purpose and scope clearly stated? | Yes | The SRS presents a title, purpose/scope and clinic context. | Document quality |
| C-02 | Does the SRS state 12 doctors, 6 receptionists, approximately 400 weekly patients and the phone/paper-diary process? | Yes | Section 2 includes all stated clinic facts and the current booking method. | Clinic scenario |
| C-03 | Are all 14 requirements uniquely identified from R-01 through R-14? | Yes | R-01 through R-14 are each present exactly once. | Traceability |
| C-04 | Does every requirement have objective acceptance criteria that permit testing? | No | **R-02, R-08, R-09, R-12, R-13:** subjective and policy-dependent wording cannot support a stable operational test. | Requirement testability |
| C-05 | Are R-04 fixed 15-minute appointments and R-05 doctor-configurable lengths consistent? | No | **R-04, R-05:** a 15-minute fixed duration conflicts with 10–30 minute doctor-configurable durations. | R-04 and R-05 contradiction |
| C-06 | Are the terms “Quickly,” “User-friendly,” “Secure,” “normal working hours” and “as per clinic policy” defined? | No | **R-02, R-08, R-09, R-12, R-13:** these terms lack clinic-approved definitions and operators can disagree on compliance. | R-02, R-08, R-09, R-12, R-13 ambiguity |
| C-07 | Does R-02 specify a measurable maximum booking-response time? | No | **R-02:** no response deadline or load condition exists to measure operational responsiveness. | R-02 missing measurable response time |
| C-08 | Does R-03 specify concurrent booking protection for a slot? | No | **R-03:** the requirement does not define locking, serialization or rejection of overlapping requests. | R-03 double-booking risk |
| C-09 | Does R-06 specify reminder timing and delivery channels? | No | **R-06:** patients and staff cannot know reminder lead time or supported delivery method. | R-06 reminder functionality |
| C-10 | Does R-09 specify role-based access control for patient records? | No | **R-09:** no roles or least-privilege access rules are specified for medical information. | R-09 medical information privacy |
| C-11 | Does R-08 specify measurable accessibility requirements for elderly patients? | No | **R-08:** elderly usability is not decomposed into measurable layout, language or interaction requirements. | R-08 elderly accessibility |
| C-12 | Does R-10 define emergency walk-in booking and prioritization procedures? | N/A | **R-10:** `?` emergency scope is not stated in the assignment; scope confirmation is required before a No or a scope exclusion is justified. | R-10 emergency walk-in risk |
| C-13 | Does R-02 or R-12 define Monday-morning peak-load handling? | No | **R-02, R-12:** approximately 400 weekly patients imply workload risk, but no Monday peak capacity or degraded-mode behavior is defined. | Monday-morning clinic workload |
| C-14 | Does R-07 define a cancellation cutoff, schedule update and receptionist notification workflow? | No | **R-07:** the update and notification result is named, but cutoff and late-cancellation processing are missing. | R-07 cancellation procedure |
| C-15 | Does the requirement set explicitly cover Patient, Doctor, Receptionist, Clinic Administrator and Data Protection Officer? | No | **R-01–R-14:** Patient, Doctor and Receptionist appear in individual requirements, but Clinic Administrator and Data Protection Officer are not explicitly covered. | All five stakeholders |
| C-16 | Does R-11 state exactly 3 as the maximum number of active appointments per patient? | Yes | R-11 explicitly states a maximum of 3 active appointments per patient. | R-11 traceability |
| C-17 | Does R-14 state that doctors can view their daily schedules? | Yes | R-14 explicitly gives doctors a daily-schedule view. | R-14 traceability |
| C-18 | Does R-10 state that receptionists book walk-in patients? | Yes | R-10 explicitly assigns walk-in booking to receptionists. | R-10 traceability |
| C-19 | Does R-13 define the operational effect of overdue payment status under clinic policy? | No | **R-13:** it delegates outcomes to an unspecified policy and provides no operational effect. | R-13 policy ambiguity |
| C-20 | Does R-12 define exact normal working hours and the availability target within them? | No | **R-12:** normal working hours and availability are undefined for scheduling and reliability testing. | R-12 working-hours ambiguity |
