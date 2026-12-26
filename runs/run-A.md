# Illustrative Review Run A

**Perspective:** Student A — contradictions, ambiguity and testability  
**Reviewer:** Student A (illustrative)  
**Start time:** `[YYYY-MM-DD HH:MM:SS; placeholder]`  
**End time:** `[YYYY-MM-DD HH:MM:SS; placeholder]`

No actual student submission or clinic evidence is represented. `?` marks
uncertain sample interpretations.

| ID | Item | Answer | Evidence | Where question came from |
|---|---|---|---|---|
| C-01 | Is the SRS title, purpose and scope clearly stated? | Yes | The title, purpose and clinic scope are stated in the SRS. | Document quality |
| C-02 | Does the SRS state 12 doctors, 6 receptionists, approximately 400 weekly patients and the phone/paper-diary process? | Yes | Section 2 records all clinic context facts. | Clinic scenario |
| C-03 | Are all 14 requirements uniquely identified from R-01 through R-14? | Yes | The requirement table lists R-01 through R-14 once each. | Traceability |
| C-04 | Does every requirement have objective acceptance criteria that permit testing? | No | **R-02, R-08, R-09, R-12, R-13:** vague terms and absent thresholds prevent consistent pass/fail tests. | Requirement testability |
| C-05 | Are R-04 fixed 15-minute appointments and R-05 doctor-configurable lengths consistent? | No | **R-04, R-05:** R-04 fixes 15 minutes while R-05 permits 10–30 minute doctor-configurable lengths; these rules contradict. | R-04 and R-05 contradiction |
| C-06 | Are the terms “Quickly,” “User-friendly,” “Secure,” “normal working hours” and “as per clinic policy” defined? | No | **R-02, R-08, R-09, R-12, R-13:** none of these terms is accompanied by an approved definition or measurement. | R-02, R-08, R-09, R-12, R-13 ambiguity |
| C-07 | Does R-02 specify a measurable maximum booking-response time? | No | **R-02:** “Quick” provides no seconds, minutes or workload condition for an objective test. | R-02 missing measurable response time |
| C-08 | Does R-03 specify concurrent booking protection for a slot? | No | **R-03:** prevention of double bookings is stated, but atomic concurrency behavior is omitted. | R-03 double-booking risk |
| C-09 | Does R-06 specify reminder timing and delivery channels? | No | **R-06:** it does not say when, how or through what channel a reminder is sent. | R-06 reminder functionality |
| C-10 | Does R-09 specify role-based access control for patient records? | No | **R-09:** secure storage is asserted without roles, permissions or access verification. | R-09 medical information privacy |
| C-11 | Does R-08 specify measurable accessibility requirements for elderly patients? | No | **R-08:** all-age user-friendliness is subjective and provides no elderly-accessibility criterion. | R-08 elderly accessibility |
| C-12 | Does R-10 define emergency walk-in booking and prioritization procedures? | No | **R-10:** walk-in booking is assigned to receptionists, but emergency identification and prioritization are undefined. Scope uncertainty: ? | R-10 emergency walk-in risk |
| C-13 | Does R-02 or R-12 define Monday-morning peak-load handling? | No | **R-02, R-12:** no peak volume, response target or Monday-morning capacity is stated. | Monday-morning clinic workload |
| C-14 | Does R-07 define a cancellation cutoff, schedule update and receptionist notification workflow? | No | **R-07:** schedule updates and notification are named, but cutoff and late-cancellation behavior are missing. | R-07 cancellation procedure |
| C-15 | Does the requirement set explicitly cover Patient, Doctor, Receptionist, Clinic Administrator and Data Protection Officer? | No | **R-01–R-14:** patient, doctor and receptionist needs are touched, while no explicit Clinic Administrator or Data Protection Officer requirement is present. | All five stakeholders |
| C-16 | Does R-11 state exactly 3 as the maximum number of active appointments per patient? | Yes | R-11 explicitly gives the maximum of 3 active appointments per patient. | R-11 traceability |
| C-17 | Does R-14 state that doctors can view their daily schedules? | Yes | R-14 explicitly states that doctors can view their daily schedules. | R-14 traceability |
| C-18 | Does R-10 state that receptionists book walk-in patients? | Yes | R-10 explicitly assigns booking for walk-in patients to receptionists. | R-10 traceability |
| C-19 | Does R-13 define the operational effect of overdue payment status under clinic policy? | No | **R-13:** clinic policy is unnamed and the resulting booking or cancellation behavior is unspecified. | R-13 policy ambiguity |
| C-20 | Does R-12 define exact normal working hours and the availability target within them? | No | **R-12:** neither opening hours nor a measurable availability percentage or outage allowance is defined. | R-12 working-hours ambiguity |
