# Slate (Demo)

A frictionless, local-first budgeting app — log transactions in one line
or bulk-import a bank statement (CSV/PDF), see spending by category, track
savings/debt/spending-limit goals, and flip between months.

**Try it live:** https://1nephi1414.github.io/slate-demo/

This is a public demo build with no login and no backend — everything you
add is stored only in your own browser's `localStorage`, never sent
anywhere. Refresh and it's still there; switch browsers or devices and
it won't be, since nothing syncs in this build. Feel free to add a few
transactions, drop in a sample statement, or set a goal to see how it
works.

Built as a single self-contained HTML file — no build step, no
dependencies beyond a small local copy of PDF.js (in `vendor/`) for
in-browser PDF statement parsing.
