# StudyOS — Final GitHub Build Project

This is the complete Android/WebView project for the StudyOS Personalized Study Tracker & Reminder app.

## Included features
- Mobile-first dark/purple StudyOS UI
- Home dashboard with daily goal, streak, progress and today's schedule
- Syllabus: subjects + topics, editable targets, statuses and progress
- Accurate study timer: start/pause/resume/reset; completed time updates topic target
- Smart Study Coach / What to Study Next recommendations
- Weekly analytics: study hours, topics, syllabus progress and study breakdown
- Tasks section with task list, timer and reminders
- Smart Android reminders: morning, night, daily-goal check, task reminders and timer-complete alerts
- Reminder rescheduling after phone restart/app update
- Notes with subject/topic linking and photo attachments
- Import/export JSON backup
- Offline local storage
- Android notification permission support

## Important GitHub build note
The repository does NOT need `gradlew`. GitHub Actions installs Gradle 8.7 through the included workflow and builds `:app:assembleDebug`.

## Phone upload
1. Download and extract this ZIP.
2. Open your GitHub repository.
3. Upload the **contents of the extracted folder**, not the ZIP file itself.
4. Make sure these paths exist at repository root:
   - `.github/workflows/build-apk.yml`
   - `app/build.gradle`
   - `app/src/main/...`
   - `build.gradle`
   - `settings.gradle`
5. Open **Actions → Build StudyOS APK**.
6. Wait for **Success**.
7. Open the successful run → **Artifacts → StudyOS-debug-apk**.
8. Download the artifact ZIP, extract it, and install `app-debug.apk`.

## If a build fails
Open the failed **Build StudyOS APK** job and send the screenshot of the first red error line. Do not create a second workflow with the same purpose.
