# Validation Run — Student B
- **Start Time:** 10:00 AM
- **End Time:** 10:27 AM

| ID | Answer | Notes / Requirement ID & Reason |
| :--- | :--- | :--- |
| CHK-01 | No | R-02 uses the vague term "quickly" instead of a measurable response time. |
| CHK-02 | No | R-04 (fixed 15 min) directly conflicts with R-05 (configurable 10–30 min). |
| CHK-03 | No | R-12 does not define what "normal working hours" means (e.g., 8 AM–6 PM, Mon–Sat). |
| CHK-04 | No | R-13 defers to an undefined "clinic policy" for overdue payments. |
| CHK-05 | No ? | R-03 states double bookings will be prevented, but omits technical rules for simultaneous bookings. |
| CHK-06 | No | R-06 fails to state the lead time for sending reminders. |
| CHK-07 | No | R-06 does not state whether reminders are sent via SMS, email, or app push. |
| CHK-08 | No | R-07 allows cancellation "at any time", risking zero-notice cancellations. |
| CHK-09 | No | R-10 mentions walk-ins generally, with no priority rule for emergency cases. |
| CHK-10 | No | No concurrency or throughput requirement exists for Monday morning traffic. |
| CHK-11 | No | R-08 uses subjective phrasing ("user-friendly for all age groups") without testable UI criteria. |
| CHK-12 | N/A ? | Unsure if rescheduling is out of scope or a missing requirement; SRS only mentions book (R-01) and cancel (R-07). |
| CHK-13 | No | R-14 only lets doctors view schedules, not block unavailable slots. |
| CHK-14 | No | R-07 does not specify how the receptionist receives cancellation alerts. |
| CHK-15 | No | R-10 only mentions "walk-in patients", leaving telephone bookings unaddressed. |
| CHK-16 | No | The Clinic Administrator has zero functional requirements in the SRS. |
| CHK-17 | No | R-09 omits which staff roles are permitted to access private medical records. |
| CHK-18 | No | R-09 gives no technical security/encryption requirements for stored records. |
