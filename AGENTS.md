# Twelve Shichen maintenance rules

## Project shape

This is a dependency-free, single-file static web application. `twelve-shichen.html` is the only deployable application artifact and must continue to work when opened directly or served by a basic static server.

## Product constraints

- Preserve the mapping of one shichen to two modern hours, with Zi hour spanning 23:00–01:00.
- Preserve the 2:3 composition, multilingual time explanation, moving day halo, responsive labels, and local time-zone display.
- Keep all production CSS and JavaScript inside `twelve-shichen.html`.
- Do not add a backend, build requirement, CDN font, analytics script, or external asset without explicit approval.

## Required verification

- Confirm the displayed seconds advance in a browser.
- Check the shichen boundary mapping at 23:00, 01:00, 11:00, and 13:00 when changing time logic.
- Check desktop and mobile layouts for overflow and label collisions.
- Confirm the HTML contains no external production resource references.
