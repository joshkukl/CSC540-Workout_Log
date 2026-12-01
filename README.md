# CSC540 Workout Log

A web app for logging workouts and tracking training history, built for CSC 540. Users log in, land on a personal dashboard, record workouts (strength and cardio), and look back through their history and progress charts. Admins manage accounts and the shared lists of exercises and equipment.

It runs on a local XAMPP stack: PHP, MariaDB, and Apache, with Bootstrap 5.3 for the front end and Chart.js for the history charts.

## Project Status

| Feature | Status |
|---|---|
| Login, logout, and account roles (admin, user, guest) | Done |
| User dashboard (this week's workouts, total time, day streak, recent workouts) | Done |
| Log a workout (create with your own name and bodyweight, add sets, start from a past workout) | Done |
| Workout history (charts of your training, then every workout newest first) | Done |
| Edit workouts: edit or delete a set, delete a workout, remove an exercise from a workout, add and delete your own exercises | Done |
| Your own machines, with the equipment recorded on each set | Done |
| Account settings (name, email, password) and deactivate account | Done |
| Admin: suspend and reactivate accounts, manage built-in exercises and equipment | Done |
| Forgot password | Not started (form points to a page that doesn't exist yet) |

## Setup

1. **Install XAMPP** from [apachefriends.org](https://www.apachefriends.org/index.html).
2. **Clone the repo into XAMPP's web folder** so the folder name stays `CSC540-Workout_Log`:
   ```bash
   cd /opt/lampp/htdocs          # Windows: C:\xampp\htdocs
   git clone https://github.com/joshkukl/CSC540-Workout_Log.git
   ```
   On Linux, don't clone with `sudo`, or the files will be owned by root and git will refuse to work in the folder. If `htdocs` isn't writable, create the empty folder with `sudo mkdir`, `sudo chown` it to yourself, then clone into it.
3. **Start Apache and MySQL** from the XAMPP control panel, or on Linux:
   ```bash
   sudo /opt/lampp/lampp start
   ```
4. **Create the database** by visiting:
   http://localhost/CSC540-Workout_Log/php/start.php

   This creates a database called `login_db` and fills it with the test accounts below.
   **Running it again deletes every table in `login_db` and starts over**, so only run it for a fresh install.
5. **Open the app** at http://localhost/CSC540-Workout_Log/

If your MySQL root user has a password, copy `php/config.local.example.php` to `php/config.local.php` and set it there. That file isn't committed, and both the app and `start.php` read it.

## Test Accounts

| Username | Password | Role | Lands on |
|---|---|---|---|
| `johndoe` | `SCSU2024` | Administrator | `/admin` (manage accounts) |
| `janesmith` | `SCSU2025` | User | `/user` (workout dashboard) |
| `charliebrown` | `SCSU2026` | Guest | `/guest` |

Use `janesmith` to see the workout dashboard.

## Project Structure

```
CSC540-Workout_Log/
├── index.php            Login page
├── create_account.php   Sign-up form
├── forgot_pass.php      Account recovery form (not working yet)
├── failed.html          Shown when a session is missing, then redirects to login
├── template.php         Blank starting point for new pages
├── settings.php         Account settings for every role
├── admin/               Administrator pages: accounts, exercises and equipment
├── user/                Workout dashboard for regular users
├── guest/               Guest landing page
├── include/             Shared page parts: head, nav bar, footer
├── php/                 Back end: config, login, sessions, role checks, DB setup
├── css/style.css        App styles and colours
├── js/main.js           App JavaScript
└── img/                 Images and favicon
```

## Adding a Page

Copy the structure of `user/index.php`:

1. Include `php/session.php` and `php/path.php` at the top.
2. Include the role check for who should see the page, e.g. `php/check_user.php`.
3. Set `$page_name` and `$page_title`.
4. Use `include/head.php`, `include/header.php`, and `include/footer.php` for the shared layout.

Use `BASE_URL` (or `SRC_PATH` for files in `php/`) when linking to other pages or files, so links work from any folder.

If you rename the project folder, update `$directory` in `php/path.php` to match.

## Configuration

- **Database connection:** `php/config.local.php` (copy it from `php/config.local.example.php`)
- **Project folder name:** `php/path.php`
- **Timezone:** `php/config.php`, currently `America/New_York`
- **Colours:** the variables at the top of `css/style.css`

## Credits

Built on a login template by Joshua Connor (connorj4@southernct.edu) for Southern Connecticut State University coursework. The template is meant as a learning tool for school projects only, not for production use.
