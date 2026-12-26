# Mayyu Secondary School Management System

A responsive React + Vite school-management frontend starter.

## Included
- Responsive admin dashboard
- Student, teacher, staff and class directories
- Search and basic filters
- Add student / teacher / staff records
- Upload profile photos (stored in this browser's localStorage for demo use)
- Attendance overview, results, timetable, reports and settings screens
- English / Afaan Oromoo interface toggle
- Mobile-friendly sidebar

## Run locally
1. Install Node.js (LTS).
2. Extract this project.
3. Open a terminal in this folder.
4. Run:
   ```bash
   npm install
   npm run dev
   ```
5. Open the local URL shown in the terminal.

## Deploy to GitHub Pages
1. Create a GitHub repository named `mayyu-secondary-school`.
2. Upload the contents of this folder (not the ZIP itself).
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **GitHub Actions**.
5. Create `.github/workflows/deploy.yml` with the workflow below, then push.
6. Wait for the Pages workflow to finish. Your site URL will appear in Settings → Pages.

The workflow is included in this project.

## Important production note
This is a frontend MVP/demo. Records and uploaded images are stored in the current browser only; they are not shared between devices and can be lost if browser data is cleared. Do not enter real student personal data yet. For a live school system with secure accounts, shared database, permissions, backups and private photo storage, connect a backend such as Supabase or a hosted API before real-world use. GitHub Pages hosts static frontend files; it is not a database or secure authentication server.
