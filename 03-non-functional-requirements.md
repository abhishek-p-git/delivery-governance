# Non-Functional Requirements — CareSlot

| ID | Category | Requirement | Measure |
|---|---|---|---|
| NFR-001 | Performance | Availability search and booking respond quickly | p95 < 500 ms, p99 < 1.5 s at peak load |
| NFR-002 | Capacity | Peak load (Monday 08:00–10:00) | 500 concurrent users, 30 bookings/minute |
| NFR-003 | Availability | Patient-facing booking | 99.5% monthly, excluding announced maintenance (Sun 01:00–03:00) |
| NFR-004 | Recovery | Backups and restore | RPO ≤ 15 min, RTO ≤ 4 h; daily restore test in staging |
| NFR-005 | Security | Transport and storage | TLS 1.2+ everywhere; data encrypted at rest (AES-256) |
| NFR-006 | Security | Authentication | Passwords hashed with Argon2id; staff accounts require MFA; lockout after 5 failed attempts for 15 min |
| NFR-007 | Security | Authorisation | Role-based, enforced server-side on every request (see roles in BR §8) |
| NFR-008 | Privacy | UK GDPR | Data stored in AWS eu-west-2 only; DPIA completed before go-live; data processing agreements with Twilio and AWS |
| NFR-009 | Privacy | Audit | Every read or change of a patient record by staff is logged (who, what, when); logs kept 6 years, tamper-evident |
| NFR-010 | Privacy | Retention | Appointment records kept 8 years after last appointment, then anonymised |
| NFR-011 | Accessibility | Patient web app | WCAG 2.2 AA; usable on a 360 px wide phone screen |
| NFR-012 | Usability | Booking flow | A returning patient books in ≤ 4 steps and ≤ 90 seconds |
| NFR-013 | Compatibility | Browsers | Latest 2 versions of Chrome, Safari, Edge, Firefox; iOS Safari 16+ |
| NFR-014 | Observability | Monitoring | Structured logs, metrics and alerts on error rate > 2% or p95 > 1 s for 5 minutes |
| NFR-015 | Maintainability | Quality | Automated tests in CI; ≥ 80% line coverage on domain logic; no critical static-analysis findings |
| NFR-016 | Time | Time zones | All times stored in UTC and shown in Europe/London, correct across daylight-saving changes |
| NFR-017 | Cost | Running cost | Infrastructure ≤ £600/month at expected load (excluding SMS) |
