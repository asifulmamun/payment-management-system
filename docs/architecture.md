# Architecture

## Overview

Plain multi-page PHP. Each page is a PHP file that includes a shared header and footer, runs its own SQL with `mysqli`, and prints HTML. There is no router, no classes and no build step.

```
Browser
  |
  |-- /index.php ------------> header.php -> function/connection.php ($conn)
  |                                       -> function/function.php  (texts, $paidMax)
  |                            slider.php, footer.php
  |                            SELECT * FROM member -> table with Paid/Unpaid
  |
  |-- /admin/index.php ------> login form -> POST /admin/log_in.php
  |                              hardcoded check -> $_SESSION['username'] -> dashboard.php
  |
  |-- /admin/dashboard.php --> links: add.php, edit.php, show.php
  |-- /admin/add.php --------> POST add-process.php -> INSERT -> tempshow.php
  |-- /admin/edit.php -------> POST edit-process.php (find by NAME + MOBILE)
  |                              -> POST edit-process-step-2.php
  |                                   ACTION=1 UPDATE / ACTION=0 DELETE -> dashboard.php
  |-- /admin/show.php -------> full list with mobile numbers
  |-- /admin/log_out.php ----> session_destroy -> /
```

## Configuration

| File | What it holds |
|---|---|
| `function/connection.php` | `$servername`, `$username`, `$password`, `$dbname`; opens `$conn` |
| `function/function.php` | `title()`, `memberText()`, `sliderImage1..3()` echo helpers, unused `admin()`/`password()`, `$paidMax = 100` |
| `admin/log_in.php` | Admin username and password (hardcoded) |

## Database

One table, `member`:

| Column | Type | Notes |
|---|---|---|
| `ID` | INT(20) | Primary key, auto increment |
| `NAME` | VARCHAR(300) | |
| `MOBILE` | VARCHAR(15) | Unique |
| `DATE` | DATE | Payment or join date |
| `PAYMENT` | INT(10) | Amount paid; Paid when `>= $paidMax` |

The default database name in the code and docs is `iftar`.

## Auth

A single admin. `log_in.php` sets `$_SESSION['username']` (and the password). Pages `add.php`, `dashboard.php`, `edit.php`, `show.php`, `tempshow.php` check `$_SESSION['username']`. The `*-process*.php` handlers do not. See [analysis.md](analysis.md) for the risks.

## Front end

Bootstrap 3 grid and navbar, Font Awesome icons, a Bootstrap carousel (`slider.php`), WOW.js initialised in `assest/js/main.js`. The home page also embeds three Facebook page plugins and three YouTube videos.
