# Payment Management System

A small PHP + MySQL website that tracks who has paid for a group event. It was built for a friends' iftar party of Kuliarchar Pilot High School (June 2018): a public page lists every member with **Paid** or **Unpaid**, and a simple admin area lets the organiser add, edit and delete members and their payment amounts.

- **Made by:** Al Mamun ([asifulmamun](https://github.com/asifulmamun))
- **When:** October to November 2018 (first commit 2018-10-25, last code change 2018-11-20; a GitHub Actions file was added on 2020-06-28)
- **Stack:** plain PHP (procedural, `mysqli`), MySQL/MariaDB, Bootstrap 3, jQuery, Font Awesome, WOW.js
- **Status:** old personal project, not maintained. See [docs/analysis.md](docs/analysis.md) for known problems before using it anywhere public.

## Features

- Public member list (`index.php`) with name, date, amount and a Paid/Unpaid badge. A member counts as paid when the amount is at least `$paidMax` (100) from `function/function.php`.
- Admin login (`admin/`) with a session.
- Add a member, edit or delete a member (found by name + mobile), full list with mobile numbers.
- Event text, page title and slider images are set in `function/function.php`.

## Run it locally (step by step)

You need PHP 7.4 or newer with the `mysqli` extension (checked: every file passes `php -l` on PHP 8.3) and MySQL or MariaDB. XAMPP, Laragon or WAMP work fine.

1. Clone the repo:
   ```bash
   git clone https://github.com/asifulmamun/payment-management-system.git
   ```
2. Put the folder where your web server can serve it **as the site root** (for example a virtual host, or copy its contents into `htdocs/`). The admin login form posts to `/admin/log_in.php` and logout sends you to `/`, so the app must sit at the domain root, not in a subfolder.
3. Create a database named `iftar` (or any name) and create the table:
   ```sql
   CREATE TABLE `member` (
     `ID` INT(20) NOT NULL AUTO_INCREMENT,
     `NAME` VARCHAR(300) NOT NULL,
     `MOBILE` VARCHAR(15) NOT NULL,
     `DATE` DATE NOT NULL,
     `PAYMENT` INT(10) NOT NULL,
     PRIMARY KEY (`ID`),
     UNIQUE (`MOBILE`)
   ) ENGINE = InnoDB;
   ```
4. Open `function/connection.php` and set `$servername`, `$username`, `$password` and `$dbname` for your database.
5. Edit `function/function.php` for your event: page title, marquee text, slider image URLs and `$paidMax`.
6. Open the site in a browser, for example `http://localhost/`.
7. Go to `/admin`, log in, then use **Add Member**, **Edit/Delete Member** and **List Of Member**. The admin username and password are hardcoded in `admin/log_in.php`; change them there before use.

Quick test without Apache (from the repo root): `php -S localhost:8000`, then open `http://localhost:8000/`.

The original install notes are in [documentation.txt](documentation.txt).

## Project docs

- [docs/analysis.md](docs/analysis.md): what the code does, known problems and risks
- [docs/architecture.md](docs/architecture.md): request flow, pages and database
- [docs/structure.md](docs/structure.md): every file and folder
- [AGENTS.md](AGENTS.md): rules for AI coding agents working on this repo
