# SmartAttend — GitHub + Render deployment

This package contains the webcam-enabled SmartAttend school attendance website. It uses Python's standard library only.

## Important before using real student information

- This becomes a public website. Keep the repository private and share the website only with authorised school staff.
- During Render Blueprint setup, enter two strong passwords (at least 10 characters) when prompted for `SMARTATTEND_ADMIN_PASSWORD` and `SMARTATTEND_TEACHER_PASSWORD`. These are used for the first database initialisation. Keep them private.
- The Render configuration uses a **Starter web service and a 1 GB persistent disk**. Render persistent disks are paid. The disk is needed so attendance records and captured student photos survive restarts and deployments. Without persistent storage, local SQLite data can be lost when the service restarts or redeploys.
- Obtain the school's required permission before collecting or storing student photos. Limit access to authorised staff and do not upload real student data to GitHub. The database is excluded by `.gitignore`.
- The webcam is accessed by the browser on the device visiting the website. The website must be opened over HTTPS (Render provides HTTPS) and the browser must be allowed to use the camera. A webcam physically attached to your laptop is not remotely accessible to a teacher's phone; each device uses its own camera.

## 1. Create a GitHub repository

1. Sign in at https://github.com.
2. Click **New repository**.
3. Name it `SmartAttend-School-Portal`.
4. Choose **Private** (recommended), then create the repository.
5. Extract this ZIP on your computer.
6. Open the extracted `SmartAttend_Render_Website` folder.
7. Upload `app.py`, `render.yaml`, `README.md`, and `.gitignore` to the repository's main/root level. Do not upload `smartattend.db` or student photos.

## 2. Deploy with Render

1. Sign in at https://render.com.
2. Choose **New + → Blueprint**.
3. Connect your GitHub account if asked.
4. Select the `SmartAttend-School-Portal` repository.
5. Render reads `render.yaml`. Enter the two passwords when prompted. Review the paid Starter service and persistent-disk cost, then create/deploy it.
6. Wait for the deploy to finish. Render will show a website address ending in `onrender.com`. Open that address.

If you create the service manually instead of using the Blueprint, use:
- Runtime: **Python 3**
- Build command: `echo SmartAttend uses only Python standard-library modules`
- Start command: `python app.py`
- Environment variable: `SMARTATTEND_DB=/var/data/smartattend.db`
- Set `SMARTATTEND_ADMIN_PASSWORD` and `SMARTATTEND_TEACHER_PASSWORD` before the first run.
- Add a persistent disk mounted at `/var/data` (1 GB).

## 3. First login and webcam

1. Open the Render HTTPS website.
2. Sign in with the admin password you entered for `SMARTATTEND_ADMIN_PASSWORD` (username: `admin`). Teacher username is `teacher`; use the teacher password you entered.
3. Add student records, then open **Attendance**.
4. Choose a student, choose the status, select the computer's webcam if more than one is listed, and click **Start webcam**.
5. Allow camera access in the browser. Click **Capture & mark attendance**. For Present or Late, capturing the photo saves the attendance record automatically.

## Notes / limitations

- Render hosts the website; it does not connect to a camera attached to the Render server. Webcam capture happens in the user's browser.
- The app stores the SQLite database at `SMARTATTEND_DB`. The included Render Blueprint points it to the persistent disk.
- The initial passwords are only applied when the database is first created. Changing Render environment variables later will not change existing account passwords; use **Settings → Change password** while signed in.
- Test with dummy student records first and confirm that attendance and photos remain after a redeploy before any real use.
