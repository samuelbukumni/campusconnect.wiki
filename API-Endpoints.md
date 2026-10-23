##  API Endpoints Reference

All endpoints are versioned with the `/api/v1` prefix.

### 1. Health Status
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/health` | Public | System health check |

### 2. Authentication & Verification (`/api/v1/auth`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/auth/register` | Public | Register new student & send 6-digit OTP via Resend |
| `POST` | `/api/v1/auth/verify-otp` | Public | Verify 6-digit OTP code, activate account & receive JWT |
| `POST` | `/api/v1/auth/resend-otp` | Public | Resend OTP (rate-limited with 60-second cooldown) |
| `POST` | `/api/v1/auth/login` | Public | Authenticate verified student & receive JWT |
| `GET` | `/api/v1/auth/me` | Bearer JWT | Current student session with full profile details |

### 3. Students & Profiles (`/api/v1/users`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/users` | Bearer JWT | Browse/filter student tutors & learners |
| `GET` | `/api/v1/users/profile/me` | Bearer JWT | View current user profile |
| `PATCH`| `/api/v1/users/profile/me` | Bearer JWT | Update profile, bio, or courses |
| `GET` | `/api/v1/users/:id` | Bearer JWT | View any student's public profile and stats |

### 4. Courses & Topics Catalog (`/api/v1/courses`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/courses` | Public | Browse all courses with live tutor & learner demand counts |
| `GET` | `/api/v1/courses/search?q=integration` | Public | Search by course code, title, or syllabus topic |
| `GET` | `/api/v1/courses/:id` | Public | View course details, curriculum topics, and verified peer tutors |
| `POST` | `/api/v1/courses` | Bearer JWT | Register a new course (code, title, department, level) |
| `POST` | `/api/v1/courses/:id/topics` | Bearer JWT | Add a syllabus topic to a course |
| `POST` | `/api/v1/courses/seed` | Public | Seed 6 standard university courses & topics for testing |

### 5. Tutoring Sessions & Bookings (`/api/v1/tutoring`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/tutoring/book` | Bearer JWT | Book a 1-on-1 or group session (location, time, course) |
| `POST` | `/api/v1/tutoring/:id/join` | Bearer JWT | Join an open group tutoring session |
| `GET` | `/api/v1/tutoring/my-sessions` | Bearer JWT | List sessions where user is tutor or learner |
| `GET` | `/api/v1/tutoring/group/open` | Bearer JWT | List open upcoming group sessions (optional course filter) |
| `GET` | `/api/v1/tutoring/:id` | Bearer JWT | View full session details & attendees |
| `PATCH`| `/api/v1/tutoring/:id/status` | Bearer JWT | Update session status (`CONFIRMED`, `COMPLETED`, `CANCELLED`) |

### 6. Study Partners Matching (`/api/v1/partners`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/partners/match` | Bearer JWT | Request a peer study partner for a course |
| `GET` | `/api/v1/partners/my-partners` | Bearer JWT | List all active and past study partner pairings |
| `POST` | `/api/v1/partners/:id/reshuffle` | Bearer JWT | Reshuffle match if incompatible & find new peer |

### 7. Academic Materials Hub (`/api/v1/materials`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/materials` | Bearer JWT | Upload lecture notes, slides, or past question metadata |
| `GET` | `/api/v1/materials` | Public | Browse and filter materials by course, topic, or keyword |
| `GET` | `/api/v1/materials/:id` | Public | View material details |
| `POST` | `/api/v1/materials/:id/download` | Public | Record download count & retrieve file link |
| `DELETE`| `/api/v1/materials/:id` | Bearer JWT | Delete material (uploader or admin only) |

### 8. Reviews & Ratings (`/api/v1/reviews`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/reviews` | Bearer JWT | Submit 1-5 star review and testimonial for completed session |
| `GET` | `/api/v1/reviews/tutor/:tutorId` | Public | View all reviews, ratings, and testimonials for a tutor |

### 9. Safety & Disciplinary Reports (`/api/v1/reports`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `POST` | `/api/v1/reports` | Bearer JWT | Submit safety or misconduct report against a user/session |
| `GET` | `/api/v1/reports/my-reports` | Bearer JWT | View reports submitted by current student |
| `GET` | `/api/v1/reports` | Admin JWT | View all incident reports across campus |
| `PATCH`| `/api/v1/reports/:id/status` | Admin JWT | Update resolution status (`INVESTIGATING`, `RESOLVED`, `DISMISSED`) |

### 10. In-App Notifications (`/api/v1/notifications`)
| Method | Endpoint | Auth | Description |
| :--- | :--- | :---: | :--- |
| `GET` | `/api/v1/notifications` | Bearer JWT | Retrieve student notifications (optional `unreadOnly=true`) |
| `GET` | `/api/v1/notifications/unread-count` | Bearer JWT | Get badge counter of unread notifications |
| `PATCH`| `/api/v1/notifications/:id/read` | Bearer JWT | Mark a single notification as read |
| `PATCH`| `/api/v1/notifications/read-all` | Bearer JWT | Mark all student notifications as read |


