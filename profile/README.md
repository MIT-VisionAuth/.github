# MIT-VisionAuth

**Face-recognition based attendance for MIT Academy of Engineering (MIT AoE).**

Students register their face once. Faculty then mark attendance for a whole class from the camera or class photos, and review the result before saving it.

## How it works
1. **Sign up** with a college email.
2. **Register** by completing academic details and capturing 8 face angles.
3. **Take attendance** from the faculty dashboard.
4. **Review** identified and unidentified faces before finalising.
5. **Track** subject-wise attendance on the dashboards.

## Modules

| Module | Purpose |
|---|---|
| Signup-in-Page | Sign-up, sign-in and email verification |
| Registration-Portal | Student details and face capture |
| Attendance-Portal | Face recognition and attendance marking |
| Student-Dashboard | Profile and attendance view |
| Faculty-Dashboard | Timetable, sessions and attendance history |
| HOD dashboard (planned) | Department reports, promotion and assignments |
| Admin-Dashboard (planned) | Users, academic setup and system health |

## Tech stack
- **Frontend:** HTML, CSS, JavaScript
- **Attendance server:** Python, Flask
- **Face recognition:** InsightFace `buffalo_l` (512-d ArcFace embeddings)
- **Database, auth and storage:** Supabase
- **Email:** Brevo SMTP

## Project status
In development and testing. Features and repository layout may change.

## Privacy and security
- Face images and student records are sensitive data. Never commit them, along with embeddings, class photos or exports, to any repository.
- Keep service keys and SMTP passwords out of code. Use local config or environment variables that are ignored by Git.
- Access data only for the role you have been given.

## Contributing
1. Create a branch from `main`.
2. Make focused changes and test them locally.
3. Open a pull request describing what changed and why.
4. Get a review before merging.
