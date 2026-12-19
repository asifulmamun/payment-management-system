# Analysis

Analysed on 2026-12-20 from the `master` branch (last commit `7261541`, 2020-06-28).

## What it is

A one-page payment tracker for a group event. It was made for a friends' iftar party of Kuliarchar Pilot High School (event in June 2018). Members pay by mobile money, and the organiser records each payment in the admin area. The public home page shows the member list with a Paid/Unpaid badge, so everyone can check who has paid.

## History

| Date | Commit | Change |
|---|---|---|
| 2018-10-25 | `ed848ee` | Initial commit (README) |
| 2018-10-25 | `2b92551`, `a22f674` | A zip of the project was uploaded and then deleted |
| 2018-10-25 | `43d22a8` | All source files uploaded |
| 2018-11-20 | `1281b0b` to `a41eff9` | Menu links fixed in both headers |
| 2020-06-28 | `7261541` | GitHub Actions "PHP Composer" workflow added from a template |

All commits are by Al Mamun (asifulmamun). The code itself was written before the upload, around May and June 2018 (the event text says 14 June 2018 in one place and 12 June 2018 in another).

## Stack

- PHP, procedural, `mysqli` (no framework, no Composer packages)
- MySQL or MariaDB, one table `member`
- Bootstrap 3, jQuery, Font Awesome 4, Animate.css, WOW.js, Google Fonts (Roboto, Anton)
- Facebook page plugins and YouTube embeds on the home page

## Features

- Public list of members (`index.php`): ID, name, date, amount, Paid when `PAYMENT >= $paidMax` (100).
- Admin login with a PHP session (`admin/index.php` -> `admin/log_in.php`).
- Dashboard with links to add, edit/delete and show members.
- Add member form -> `add-process.php` inserts a row, then shows a temporary full list (`tempshow.php`).
- Edit: find a member by exact name + mobile (`edit-process.php`), then update or delete (`edit-process-step-2.php`).
- Full list with mobile numbers for the admin (`show.php`).

## Known problems

Recorded only. Nothing was changed in the code.

### Security

1. **Hardcoded admin login in a public repository.** `admin/log_in.php` compares the posted username and password with literal strings. Anyone who reads the repo can log in to any live copy. `function/function.php` also has unused `admin()` and `password()` helpers holding login-looking values. Change these before any deployment and keep real values out of git.
2. **SQL injection everywhere.** Every query builds SQL by putting `$_POST` values straight into the string (`add-process.php`, `edit-process.php`, `edit-process-step-2.php`).
3. **Add, edit and delete endpoints have no login check.** `add-process.php`, `edit-process.php` and `edit-process-step-2.php` never look at the session, so anyone can POST to them and add, change or delete members.
4. **Stored XSS.** Names and other fields are echoed without `htmlspecialchars`.
5. **Plain-text session password.** `log_in.php` stores the password in `$_SESSION`.
6. **Public personal data.** The home page shows a personal mobile-money number, and the admin list shows members' phone numbers.
7. Database defaults in `function/connection.php` are `root` with an empty password (fine for local, not for a server).

### Bugs

1. `session_start()` is called after `header.php` has already printed HTML. Without PHP output buffering this gives "headers already sent" warnings, the session does not start and the `Location` redirects do not work. It only works on hosts where `output_buffering` is on.
2. Redirects with `header('Location: ...')` are not followed by `exit`.
3. `add-process.php` prints the full SQL and the MySQL error on failure.
4. The login form posts to `/admin/log_in.php`, logout and the dashboard Home button go to `/`: the app only works at a domain root.
5. On PHP 8.1+ `mysqli` throws exceptions by default, so a wrong database setting shows an uncaught exception instead of the `die()` message in `connection.php`.
6. `slider.php` uses the first image URL as the `alt` text of the third slide. Slider images are hosted on postimg.cc and may no longer load.
7. Inconsistent event date text (12 June vs 14 June 2018) and typos in the UI ("Paymnet", "Freinds").
8. The GitHub Actions workflow `.github/workflows/php.yml` runs `composer validate` and `composer install`, but the repo has no `composer.json`, so every run fails.
9. Two `style.css` files (root and `assest/css/`) plus `admin/style.css`; the root pages load only the root one.

### Things that are fine

- All PHP files pass `php -l` on PHP 8.3.
- No passwords to external services or API keys are in the code.
- The zip that was uploaded and deleted on 2018-10-25 is still in git history (about 830 KB); it is an earlier copy of the same project.
