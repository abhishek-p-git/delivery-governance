# Business Requirements — CareSlot

Priorities use MoSCoW (M = must, S = should, C = could). IDs are stable and used for traceability.

## 1. Patient account
| ID | Requirement | Priority |
|---|---|---|
| BR-001 | A patient can register with name, date of birth, email, mobile number and password. | M |
| BR-002 | The email address must be verified by a link before the first booking. | M |
| BR-003 | A patient can sign in with email + password and reset a forgotten password by email. | M |
| BR-004 | A patient can opt in or out of SMS reminders and marketing separately; marketing is off by default. | M |
| BR-005 | A patient can see upcoming and past appointments. | M |
| BR-006 | A patient can request deletion of their account; records are anonymised after the legal retention period. | S |

## 2. Availability and booking
| ID | Requirement | Priority |
|---|---|---|
| BR-010 | A patient can search availability by clinic, treatment type and (optionally) therapist, for the next 8 weeks. | M |
| BR-011 | Results show free slots by day; each slot shows time, clinic, therapist and duration. | M |
| BR-012 | A patient can book a free slot; the slot is held for 5 minutes while they confirm. | M |
| BR-013 | Two people can never book the same slot (no double booking under concurrent requests). | M |
| BR-014 | A booking confirmation is sent by email (and SMS if opted in) within 1 minute. | M |
| BR-015 | New patients can only book an "Initial assessment" before any follow-up treatment. | M |
| BR-016 | A patient may hold at most 3 future appointments at a time. | S |

Treatment types: Initial assessment (45 min), Follow-up (30 min), Sports massage (60 min), Post-surgery rehab (45 min).

## 3. Change and cancellation
| ID | Requirement | Priority |
|---|---|---|
| BR-020 | A patient can reschedule or cancel up to 12 hours before the appointment. | M |
| BR-021 | Inside 12 hours the patient sees the clinic phone number instead; staff can still change it. | M |
| BR-022 | A cancelled slot becomes available to others immediately. | M |
| BR-023 | Patients on a waiting list for that therapist/day are emailed when a slot frees up. | C |

## 4. Reminders
| ID | Requirement | Priority |
|---|---|---|
| BR-030 | A reminder is sent 24 hours before each appointment by email, and by SMS if opted in. | M |
| BR-031 | The reminder has links to confirm, reschedule or cancel (subject to BR-020). | M |
| BR-032 | Reminder sending is retried on failure; failures are visible to staff. | S |

## 5. Front desk
| ID | Requirement | Priority |
|---|---|---|
| BR-040 | Staff see a daily and weekly schedule per clinic, filterable by therapist. | M |
| BR-041 | Staff can book, reschedule and cancel on behalf of a patient, including inside the 12-hour window. | M |
| BR-042 | Staff can register a patient who has no email (mobile only); such patients get SMS only. | M |
| BR-043 | Staff mark each appointment as Attended, No-show or Late cancellation. | M |
| BR-044 | Staff can search patients by name, date of birth or phone number. | M |

## 6. Therapists
| ID | Requirement | Priority |
|---|---|---|
| BR-050 | A therapist (or manager) sets weekly working hours per clinic and breaks. | M |
| BR-051 | A therapist records leave; existing appointments in that period are flagged for staff to move. | M |
| BR-052 | A therapist sees their own daily list with patient name and treatment type. | M |

## 7. Managers and reporting
| ID | Requirement | Priority |
|---|---|---|
| BR-060 | Weekly report per clinic and therapist: booked hours, available hours, utilisation %, no-show %, online share. | M |
| BR-061 | The weekly report is emailed to managers every Monday at 07:00 and can be exported to CSV. | S |
| BR-062 | Managers manage clinics, treatment types, staff accounts and roles. | M |

## 8. Roles and permissions
| Role | Can |
|---|---|
| Patient | Own account and own appointments only |
| Front desk | Patients and appointments of their clinic(s) |
| Therapist | Own schedule, own availability and leave; read own patients' appointments |
| Manager | Everything for their clinic(s), reports, staff accounts |
| Administrator | System settings, all clinics; no access to patient data unless also a manager |
