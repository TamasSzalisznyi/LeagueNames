## What this is

LeagueNames is a small database workshop example that collects fantasy league name proposals and displays submitted names. It was created for an LTP Hack Night databases lesson and demonstrates a basic browser-to-PHP-to-MySQL flow.

### Stack
- **Language(s):** HTML, JavaScript, PHP, SQL, CSS
- **Framework / runtime:** Plain PHP with MySQL and static Bootstrap/jQuery assets
- **Notable libraries:** Bootstrap 3, jQuery 2.2.1, legacy `mysql_*` PHP API

## How it’s organized

```text
index.html          Main submission form and proposed-name table
css/
  bootstrap/        Bundled Bootstrap stylesheet
  coolstuff.css     Application-specific dark theme
js/
  bootstrap/        Bundled Bootstrap JavaScript
  jQuery/           Bundled jQuery
  LeagueName.js     AJAX submission, loading, and character counting
scripts/
  GetNames.php      Reads and renders distinct names from MySQL
  NewName.php       Inserts a submitted name
seed.sql            Creates the league-name table and sample data
DatabasesSlides.*   Presentation files for the database lesson
```

**How it fits together:** `index.html` loads `LeagueName.js`, jQuery, Bootstrap, and the custom stylesheet. On load, the script calls `GetNames.php`, which queries MySQL and returns a generated HTML table. Submitting the form sends the name via AJAX to `NewName.php`, then reloads the name table. `seed.sql` defines the `leaguename` table with `NameID` and `ProposedName` columns.

## How to run it

This repository has no README or manifest, so setup is implicit:

```bash
mysql -u <user> -p < seed.sql
php -S localhost:8000
```

Open `http://localhost:8000/index.html`.

The PHP scripts currently expect a local MySQL server and hard-code these credentials:

- Host: `localhost`
- User: `fantasy`
- Password: `JustLikeRonSwanson`
- Database: `fantasy`
- Port: `3306`

The database user must have permissions to read and write the `leaguename` table. Both PHP scripts use the legacy `mysql_*` API and require PHP/MySQL compatibility appropriate for that API.
