# Structure

```
payment-management-system/
├── index.php                 Public home: payment info, slider, Facebook embeds, member list
├── header.php                Public header: includes function/*, CSS, navbar
├── footer.php                Public footer and JS includes
├── slider.php                Bootstrap carousel with 3 images from function.php
├── style.css                 Styles for public pages
├── documentation.txt         Original install notes (database setup)
├── README.md                 Project overview and run steps
├── AGENTS.md                 Main file for AI coding agents
├── CLAUDE.md                 Links to AGENTS.md
├── admin/
│   ├── index.php             Login form (posts to /admin/log_in.php)
│   ├── log_in.php            Checks login, sets session
│   ├── log_out.php           Destroys session, redirects to /
│   ├── dashboard.php         Admin menu
│   ├── add.php               Add member form
│   ├── add-process.php       INSERT handler (no session check)
│   ├── tempshow.php          Full list shown for 5 s after an insert
│   ├── edit.php              Form: find member by name + mobile
│   ├── edit-process.php      Shows edit and delete forms for the match (no session check)
│   ├── edit-process-step-2.php  UPDATE (ACTION=1) or DELETE (ACTION=0) handler (no session check)
│   ├── show.php              Full list with mobile numbers
│   ├── header.php            Admin header and navbar
│   ├── footer.php            Admin footer and JS includes
│   └── style.css             Admin styles
├── function/
│   ├── connection.php        mysqli connection settings
│   └── function.php          Site texts, slider image URLs, $paidMax
├── assest/                   Third-party assets (folder name spelled "assest")
│   ├── css/                  bootstrap.min.css, font-awesome.min.css, animate.min.css, style.css
│   ├── js/                   jquery.min.js, bootstrap.min.js, wow.js, main.js
│   └── fonts/                Font Awesome and Glyphicons fonts
├── .github/workflows/php.yml Template "PHP Composer" workflow (fails: no composer.json)
├── docs/
│   ├── analysis.md           What it does, history, known problems
│   ├── architecture.md       Request flow, config, database, auth
│   ├── structure.md          This file
│   ├── plans/                Plans (none yet)
│   ├── tasks/index.md        Task table (empty)
│   └── logs/                 Work logs and index (do not read unless needed)
└── skills/
    └── task-log-manage/SKILL.md  How to manage tasks, plans and logs
```
