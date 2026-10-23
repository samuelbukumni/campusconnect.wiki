## Roadmap & Development Phases

* [x] **Phase 1: Foundation & Authentication** (Completed)
  * Project architecture, TypeORM setup, PostgreSQL config.
  * JWT Authentication, Student Registration, Resend OTP Email Verification.
  * Swagger documentation & unified error interceptors.
* [x] **Phase 2: Courses & Topic Search Engine** (Completed)
  * Course catalog & topic search (e.g. MTH 102 ➔ Integration).
  * High-demand metrics (count of learners needing help vs available tutors).
  * Pre-populated catalog seed endpoint.
* [x] **Phase 3: Tutoring Sessions & Scheduling** (Completed)
  * 1-on-1 and group tutorial booking.
  * Campus physical meetup points & Google Meet scheduling.
  * Session status lifecycle (`SCHEDULED` ➔ `CONFIRMED` ➔ `COMPLETED` ➔ `CANCELLED`).
* [x] **Phase 4: Study Partners & Reshuffling** (Completed)
  * Peer study partner matching algorithm based on course requirements and meetup preferences.
  * Partner reshuffling when schedules or goals are incompatible.
* [x] **Phase 5: Academic Materials & Resources** (Completed)
  * Resource sharing for lecture notes, past exam questions, slides, lab reports.
  * Keyword search, syllabus topic filtering, and download tracking.
* [x] **Phase 6: Reviews, Safety & Notifications** (Completed)
  * 1-to-5 star ratings, testimonials, and automatic recalculation of tutor ratings.
  * Disciplinary reporting for misconduct, scams, and no-shows with admin resolution.
  * Real-time in-app notification badge and alert system.
* [x] **Phase 7: Cloud Deployment on Render.com** (Ready to Deploy)
  * Free managed PostgreSQL instance & Node.js Web Service on Render.
