# X Planner

A responsive, 3D-inspired study planner for engineering students, built with HTML, Tailwind CSS (CDN), and vanilla JavaScript.

**Developer: THE AKKI**

## Features

- Branch selection: CS, ECE, EE, and Civil Engineering
- Dashboard with daily goals and weekly study progress
- Drag-and-drop weekly study-block calendar
- Weekly class timetable and next-class countdown
- In-app reminder 15 minutes before a scheduled class
- 75% attendance tracker
- Pomodoro focus timer and subject-wise session analytics
- Exam-date revision schedule generator
- Resource vault for notes, PYQs, lab manuals, and assignments
- Dark/light appearance toggle
- Responsive desktop and mobile navigation
- Local browser storage for demo persistence

## Run locally

No build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern browser.

The Tailwind CSS and Google Fonts assets are loaded from CDNs, so an internet connection is needed for those external assets.

## Deploy to GitHub Pages

1. Create a new GitHub repository, for example `x-planner`.
2. Upload `index.html`, `README.md`, and `.gitignore` to the repository root.
3. Open **Settings → Pages** in the repository.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then click **Save**.
6. Wait for the Pages deployment to finish. GitHub will show your live site URL in the Pages section.

Alternatively, push the files with Git:

```bash
git init
git add .
git commit -m "Initial X Planner release"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/x-planner.git
git push -u origin main
```

Then enable GitHub Pages using the steps above.

## Important prototype notes

- Data is stored in the current browser using `localStorage`; it is not synced across devices or users.
- Resource Vault currently stores resource metadata and the selected file name, not the actual uploaded file bytes.
- Class reminders work while the app is open in the browser. They are not background push notifications.
- The exam strategy generator creates a basic topic schedule; it is not connected to a live AI service.
- For production use, add authentication and a backend (such as Supabase or Firebase), cloud file storage, and server-backed notifications.

## License

MIT — see [LICENSE](LICENSE).
