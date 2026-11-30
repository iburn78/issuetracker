# Run Issuetracker on macOS with Apache

This setup serves `http://localhost/` through Apache on port 80. Apache serves
static and uploaded files; Gunicorn runs Django on `127.0.0.1:8001`. It avoids
building or loading `mod_wsgi` into Apache.

## One-time setup

1. Install Python 3.14 and make sure the project, database, and media files are
   in a location accessible to your macOS account. Copy `db.sqlite3` and the
   contents of `media/` from the Linux host if you want to keep your existing
   data and uploads. Keep a backup of the database before upgrading Django.
2. From the project directory, create an isolated environment and install the
   current dependencies:

   ```sh
   python3.14 -m venv venv
   source venv/bin/activate
   python -m pip install --upgrade pip
   python -m pip install -r requirements.txt
   ```

3. The existing `issuetracker/config.json` supplies `SECRET_KEY` and the Gmail
   credentials (`EMAIL_USER` and `EMAIL_PASS`). Keep that file on the Mac when
   copying the project; Git intentionally ignores it. Environment variables
   override its values. Then start locally:

   ```sh
   python manage.py migrate
   python manage.py collectstatic --noinput
   ```

   Gunicorn runs in the background through the per-user LaunchAgent in
   `deploy/com.andy.issuetracker.gunicorn.plist`; it binds only to loopback.
   Install it with:

   ```sh
   cp deploy/com.andy.issuetracker.gunicorn.plist ~/Library/LaunchAgents/
   launchctl bootstrap gui/$(id -u) ~/Library/LaunchAgents/com.andy.issuetracker.gunicorn.plist
   ```

   To stop it, run `launchctl bootout gui/$(id -u)/com.andy.issuetracker.gunicorn`.
   Logs are written under `~/Library/Logs/`.

   If you choose to supply `DJANGO_SECRET_KEY` through the environment instead,
   keep it persistent between restarts. Email can also be configured with
   `EMAIL_HOST_USER` and `EMAIL_HOST_PASSWORD`; SMTP defaults to Gmail on port
   587 with TLS. Without SMTP credentials, pages still load, but mail features
   cannot send messages.

4. Configure Apple's built-in Apache. Copy
   [`deploy/macos-httpd.conf.example`](deploy/macos-httpd.conf.example) to
   `/etc/apache2/extra/issuetracker.conf`, then add this line to
   `/etc/apache2/httpd.conf`:

   ```apache
   Include /private/etc/apache2/extra/issuetracker.conf
   ```

   The fragment loads Apache's proxy modules, serves static and media files,
   and forwards the app to Gunicorn. This Mac already has `Listen 80`; don't
   add another one. Validate and restart Apache:

   ```sh
   sudo apachectl configtest
   sudo apachectl restart
   ```

5. Open `http://localhost/`. Apache and Gunicorn must both be running. The
   Apache config requires local clients, and Gunicorn binds only to loopback.

## Assessment and remaining migration work

- Django 4.1 and its October 2022 dependency pins were a poor fit for a current
  Python install. The refreshed requirements target Django 5.2 LTS, Python 3.14,
  current template/image dependencies, and Gunicorn; unused old numerical,
  OpenCV, AWS, and tooling packages were removed after checking imports.
- `config.json` is present in this workspace and supplies the secret and mail
  settings. It is ignored by Git, so transfer it separately with the project.
  Settings now also start without it; a random key is used only when neither
  the environment nor config provides one.
- The project previously ignored migration files. Baseline migrations for the
  current `users` and `board` schema are now generated and preserved in Git.
  The copied database already recorded those initial migrations and taggit
  0005; applying Django 5.2's taggit 0006 only renames an index. Keep a database
  backup, and treat databases from older intermediate schema states as a
  separate migration before using this baseline.
- Test the copied database and uploaded images before switching over. Django's
  jump from 4.1 to 5.2 is a major upgrade; this localhost config makes the
  runtime available, but does not certify all app behavior against the new
  framework.
- This configuration is for a private Mac localhost service. It is not set up
  for access from other devices or the public internet.
- The Linux host does not automatically inherit this Mac environment. If you
  pull these changes there, the Linux Python must satisfy `requirements.txt`
  (Python 3.10 or newer for Django 5.2); older Python 3.8/3.9 environments
  cannot run it. Keep Linux-specific secrets, allowed hosts, Apache settings,
  and virtualenv on that host. Back up its database, review/apply migrations
  there deliberately, and do not copy the Mac SQLite file back over a live DB.
