# Phases 21–25: Integration, Testing, Bug Fixing, Deployment & Maintenance

## Phase 21 – Backend Integration
Connect the frontend pages (`src/pages/*.html`) to the Node.js + Express REST API and PostgreSQL database:
- **Auth Endpoints:** `POST /api/auth/register`, `POST /api/auth/login`, `GET /api/users/me`, `PUT /api/users/me`
- **Meal Endpoints:** `GET /api/meals`, `GET /api/meals/:id`, `POST /api/meals`, `PATCH /api/meals/:id`
- **Request Endpoints:** `POST /api/requests`, `GET /api/requests/incoming`, `GET /api/requests/mine`, `PATCH /api/requests/:id/status`
- **Notification Endpoints:** `GET /api/notifications`, `PATCH /api/notifications/:id/read`

---

## Phase 22 – Testing
- **Functional Testing:** Verify registration validation, login flow, meal posting, search/filter discovery, request accept/decline workflow, and notification updates.
- **Responsive Testing:** Confirm layouts render cleanly on mobile (375px), tablet (768px), and desktop (1280px+).
- **Security Checks:** Validate password hashing, JWT expiration, and address privacy (exact address hidden until request acceptance).

---

## Phase 23 – Bug Fixing
- Ensure empty search/filter states display helpful fallback messages.
- Prevent negative or zero portion requests.
- Optimize image loading and reduce redundant DOM re-renders.

---

## Phase 24 – Application Deployment
- **Frontend:** Deploy static/React build to **Vercel** or **Netlify** with automatic GitHub CI/CD.
- **Backend & Database:** Deploy Express API to **Render**/**Railway** and PostgreSQL to **Supabase**.
- **Environment:** Configure `DATABASE_URL`, `JWT_SECRET`, and `CORS_ORIGIN` in production.

---

## Phase 25 – Maintenance and Updates
- Monitor error logs, API latency, and user feedback.
- Roll out regular security patches and dependency updates.
- **Future Roadmap:** Interactive map view, in-app chat, push notifications, and community volunteer delivery coordination.
