# Project Brief — CareSlot: Clinic Appointment Booking

| | |
|---|---|
| Sponsor | Operations Director, Northbridge Physio Group |
| Product owner | Head of Patient Services |
| Date | December 2026 |
| Engagement | Greenfield (no existing system to replace; phone + paper diary today) |

## 1. Background
Northbridge Physio Group runs 4 physiotherapy clinics (Leeds Central, Headingley, Harrogate, York) with 22 therapists
and 9 front-desk staff. All appointments are booked by phone and kept in a shared spreadsheet per clinic.

## 2. Problem
- Front desk spends about 3 hours per clinic per day on booking calls; 18% of calls go unanswered at peak (08:00–10:00).
- 12% of appointments are no-shows; each costs about £55 in lost revenue (~£190k per year across the group).
- Double bookings happen 3–5 times a month because the spreadsheets are edited at the same time.
- Managers have no reliable utilisation or no-show figures; reports are compiled by hand monthly.

## 3. Vision
Patients book, move and cancel appointments online at any time. Staff see one live schedule. Automatic reminders
halve no-shows. Managers see utilisation weekly without manual work.

## 4. Objectives and success measures (12 months after go-live)
| # | Objective | Measure | Target |
|---|---|---|---|
| OBJ-1 | Shift booking online | Share of bookings made online | ≥ 60% |
| OBJ-2 | Cut no-shows | No-show rate | ≤ 6% (from 12%) |
| OBJ-3 | Free front-desk time | Booking call time per clinic per day | ≤ 1 hour |
| OBJ-4 | Remove double bookings | Double bookings per month | 0 |
| OBJ-5 | Management visibility | Weekly report available without manual work | Yes, every Monday 07:00 |

## 5. Scope
**In scope (release 1):** patient registration and sign-in; availability search; booking, rescheduling and
cancellation; email and SMS reminders; staff schedule and attendance marking; therapist availability management;
manager reports; audit log.

**Out of scope (release 1):** payments and insurance claims; clinical notes / electronic health records; video
consultations; native mobile apps (the web app must work well on phones); integration with the accounting system.

## 6. Stakeholders
| Role | Interest |
|---|---|
| Patients | Book quickly, get reminders, change plans easily |
| Front-desk staff | Fewer calls, one schedule, quick phone bookings on behalf of patients |
| Therapists | Accurate daily list, control over their working hours and leave |
| Clinic managers | Utilisation, no-shows, staff cover |
| Operations Director | Revenue protection, cost of running the system |
| Data Protection Officer | UK GDPR compliance for health-related data |

## 7. Constraints
- Budget: a team of 3 developers + 1 part-time designer for 4 months; go-live before 1 May 2027.
- Hosting: AWS, eu-west-2 (London) region. Data must stay in the UK.
- Stack preference: TypeScript (web and API), PostgreSQL.
- SMS through an existing Twilio account; email through Amazon SES.

## 8. Key assumptions
- Patients have an email address or a mobile number (almost all do today).
- Each appointment is with one therapist, at one clinic, for one treatment type.
- Treatment types have fixed durations (see business requirements).

## 9. Risks
| Risk | Mitigation |
|---|---|
| Older patients prefer the phone | Front desk books on their behalf in the same system |
| SMS costs higher than expected | Reminders by email first; SMS only if the patient opted in |
| Data protection breach | Encryption, least-privilege access, audit log, DPIA before go-live |
