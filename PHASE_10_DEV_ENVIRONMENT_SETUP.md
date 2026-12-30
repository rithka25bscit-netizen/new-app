# Phase 10: Development Environment Setup — Mealiva Application

## 1. Verified Installed Tools
The following core development tools are installed and verified on this machine:
- **Node.js:** `v26.15.0`
- **Git:** `git version 2.56.1.windows.2`
- **Remote Repository:** Connected to `https://github.com/rithka25bscit-netizen/new-app.git` (`origin/master`)

---

## 2. Repository & Project Configuration
- **`.gitignore`:** Configured to exclude `node_modules/`, `dist/`, `build/`, `.env` files, and logs.
- **Prototype:** Ready to preview in `prototype/index.html`.

---

## 3. Next Steps for Full-Stack Setup
When ready to scaffold the React + Node.js application:
1. **Initialize Frontend (React + Vite + Tailwind CSS):**
   ```powershell
   npm.cmd create vite@latest client -- --template react
   cd client
   npm.cmd install
   ```
2. **Initialize Backend (Node.js + Express + Prisma):**
   ```powershell
   mkdir server
   cd server
   npm.cmd init -y
   npm.cmd install express cors dotenv prisma @prisma/client
   ```
3. **Environment Variables (`.env`):**
   - `DATABASE_URL` (PostgreSQL connection string)
   - `JWT_SECRET` (Authentication secret)
   - `PORT=5000`
