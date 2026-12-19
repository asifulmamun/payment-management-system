# AGENTS.md

Main instructions for AI coding agents working on this repository. `CLAUDE.md` only links here.

## Project

Payment Management System: a small procedural PHP + MySQL site (2018) that lists event members with Paid/Unpaid status and gives one admin a page to add, edit and delete members. No framework, no Composer, no build step, no tests.

## Read first

1. [README.md](README.md): what it is and how to run it.
2. [docs/analysis.md](docs/analysis.md): known problems (security and bugs). Read before changing code.
3. [docs/architecture.md](docs/architecture.md) and [docs/structure.md](docs/structure.md) when you need the request flow or a file's job.

## Layout

- Root: public pages (`index.php`, `header.php`, `footer.php`, `slider.php`, `style.css`).
- `admin/`: login, dashboard and member CRUD pages, with their own `header.php`, `footer.php`, `style.css`.
- `function/`: `connection.php` (DB connection) and `function.php` (site texts, slider images, `$paidMax`).
- `assest/` (spelled this way on purpose, do not rename without updating every include): Bootstrap, jQuery, Font Awesome, WOW.js.
- `docs/`: analysis, architecture, structure, plans, tasks, logs.
- `skills/`: project skills for agents.

## Rules

- Database table is `member` with columns `ID, NAME, MOBILE, DATE, PAYMENT` (upper case). Keep names as they are.
- Never commit real database credentials or admin passwords. Prefer reading them from environment variables if you touch login or connection code.
- Any new SQL must use prepared statements (`mysqli_prepare`), and new admin endpoints must check `$_SESSION['username']` and call `session_start()` before any output.
- Keep paths working from both the root and `admin/` (admin pages include `../function/...` and `../assest/...`).
- Check PHP syntax with `php -l <file>` after edits. There is no test suite.
- Commit identity for this repo: name `asifulmamun`, the owner's own email.

## Tasks, plans and logs

Use the [task-log-manage skill](skills/task-log-manage/SKILL.md):

- Plans in `docs/plans/`, tasks in `docs/tasks/` (index: `docs/tasks/index.md`).
- Prepare backend and frontend tasks before work starts.
- A finished task becomes a log in `docs/logs/` with a row in `docs/logs/index.md`.
- Do not read log files by default. Open a log only when the logs index or a task points to it, to save tokens.
