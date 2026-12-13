# Validation Run — Student A
- **Start Time:** 10:00 AM
- **End Time:** 10:24 AM

| ID | Answer | Notes / Requirement ID & Reason |
| :--- | :--- | :--- |
| CHK-01 | No | R-02 states "respond quickly" with no numeric time or unit. |
| CHK-02 | No | R-04 states every appointment lasts 15 minutes, contradicting R-05 (doctors set length between 10–30 minutes). |
| CHK-03 | No | R-12 states "normal working hours" without specifying exact start/end times or days of the week. |
| CHK-04 | No | R-13 references "clinic policy" for overdue payments without defining what that policy is. |
| CHK-05 | No | R-03 says "prevent double bookings" but gives no locking or concurrency mechanism for simultaneous requests. |
| CHK-06 | No | R-06 says "before appointments" without specifying how many hours or days in advance. |
| CHK-07 | No | R-06 mentions "reminders" without specifying SMS, email, or phone call. |
| CHK-08 | No | R-07 explicitly allows patients to cancel "at any time" with no cutoff restriction. |
| CHK-09 | No | R-10 allows booking walk-ins, but omits how emergency walk-ins override or fit into full schedules. |
| CHK-10 | No | No requirement defines peak load capacity (400 patients/week, Monday morning surge). |
| CHK-11 | No | R-08 says "user-friendly for all age groups" with no measurable accessibility standards. |
| CHK-12 | No | No requirement mentions rescheduling existing appointments (only booking in R-01 and cancelling in R-07). |
| CHK-13 | No | R-05 and R-14 cover duration and viewing schedules, but omit blocking off leave/break times. |
| CHK-14 | No | R-07 says "notify the receptionist" without specifying the notification mechanism. |
| CHK-15 | No ? | R-10 covers walk-ins; unsure if phone bookings fall under walk-ins or are completely missing. |
| CHK-16 | No | No requirements exist for the Clinic Administrator role or reporting features. |
| CHK-17 | No | R-09 says "stored securely" without defining role-based access rules for medical records. |
| CHK-18 | No | R-09 states records shall be "stored securely" without specifying encryption standards. |
