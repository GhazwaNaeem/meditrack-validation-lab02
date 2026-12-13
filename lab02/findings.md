# MediTrack SRS Validation Findings

## 1. Contradictions
- **Appointment Duration Conflict (R-04 vs. R-05):** R-04 mandates a fixed 15-minute duration for every appointment, whereas R-05 allows doctors to set appointment lengths between 10 and 30 minutes. These two requirements cannot both be satisfied.

## 2. Ambiguous & Untestable Requirements
- **Unquantified Performance (R-02):** "Respond quickly" cannot be objectively tested; it requires a concrete metric (e.g., within 2 seconds under peak load).
- **Undefined Availability Window (R-12):** "Normal working hours" is ambiguous and excludes patients trying to book online in the evenings or weekends. Exact operating hours and 24/7 online booking availability must be separated.
- **Unmeasurable Usability (R-08):** "User-friendly for all age groups" is subjective and fails to address elderly patients' needs (e.g., WCAG AA contrast, minimum font sizes, simplified navigation).
- **Vague Security & Privacy (R-09):** "Stored securely" lacks enforceable security controls, encryption standards (at rest and in transit), and role-based access control (RBAC) for the Data Protection Officer's compliance needs.
- **Undefined Cancellation Notification (R-07):** "Notify the receptionist" does not specify whether this is an in-app alert, email, or dashboard highlight, risking missed updates at a busy front desk.

## 3. Incomplete / Missing Requirements (Clinic Risks & User Needs)
- **Concurrency & Double-Booking Prevention (R-03):** Stating the goal ("prevent double bookings") without specifying slot-locking mechanisms leaves the clinic vulnerable when receptionists and online patients book simultaneously.
- **Emergency Walk-In Prioritization (R-10):** While receptionists can book walk-ins, there is no workflow or override mechanism for urgent/emergency walk-ins when a doctor's schedule is full.
- **Unrestricted Cancellation Cutoff (R-07):** Allowing patients to cancel "at any time" (even 1 minute before the appointment) creates unfillable gaps and lost revenue.
- **Missing Reminder Timing & Channels (R-06):** Without specifying *when* (e.g., 24 hours prior) and *how* (SMS/email) reminders are sent, the clinic cannot verify whether no-shows will actually be reduced.
- **Missing Peak Load / Monday Morning Capacity:** No non-functional requirement addresses concurrent load during Monday morning surges across 12 doctors and 6 receptionists.
- **Undefined External Policy (R-13):** Referencing an external "clinic policy" for overdue payments without including the rules (e.g., blocking bookings after X unpaid visits) makes the requirement unimplementable.
- **Missing User Role Capabilities:**
  - **Receptionist:** No requirement covers booking appointments over the phone for elderly or offline patients (R-10 only specifies walk-ins).
  - **Doctor:** Doctors can view schedules (R-14) but cannot block off breaks, meetings, or leave.
  - **Patient:** Patients cannot reschedule an existing appointment without cancelling and rebooking, and R-11 ("3 active appointments") lacks rules on whether family bookings count toward the limit.
  - **Clinic Administrator:** Completely omitted from the SRS; no reporting, user management, or clinic configuration requirements exist.

## 4. Checklist Improvements Identified (From "?" Items)
- **CHK-12 & CHK-15:** During individual runs, reviewers marked `?` on whether rescheduling and phone bookings were intentionally out of scope or missing. Future checklist versions (`v0.2`) should verify scope boundaries against a business context section before marking missing features as defects.
