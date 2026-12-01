# Course catalog (PHP + MySQL) - reference solution

## Setup
1. Import `courses.sql` (creates the database, the table, 14 courses and a read-only user).
2. Put `index.php`, `db.php`, `styles.css` and `script.js` in the same folder of your web server.
3. Open `index.php`.

## Selector used for each CSS point

| # | Requirement | Selector | Why |
|---|---|---|---|
| 1 | Zebra effect | `article:nth-child(odd of :not([hidden]))` | Alternates colours and ignores cards hidden by the search |
| 2 | First card of each row | `article:nth-child(3n+1 of :not([hidden]))` | Starts a new row (`clear: left`) every 3 visible cards |
| 3 | External links and PDFs | `a[href^="http"]::after`, `a[href$=".pdf"]::before` | Adds an icon without extra classes |
| 4 | Colour by category | `[data-category="web"]` (and networks, systems) | PHP prints the category in a `data-` attribute |
| 5 | Non-featured cards | `article:not(.featured)` | Less opacity for the rest of the cards |
| 6 | Featured cards | `article:has(.badge)` | Gold border if the card contains a badge |
| 7 | Siblings | `h2 + p`, `h2 ~ span` | Description style and level/price pills |
| 8 | Interaction and decoration | `:focus-visible`, `:hover`, `::before`, `::after`, `nav a[aria-current="page"]` | Keyboard focus, hover effect, badge star, active filter |

## Good practices included
- PDO with a prepared statement; the category is validated against a whitelist.
- Every printed value goes through `htmlspecialchars()`.
- Connection and query errors are logged, and the visitor only sees a friendly message.
- Category links are normal links, so filtering works without JavaScript.
- JavaScript only adds search, counter, sorting, dark mode and the FAQ accordion.
