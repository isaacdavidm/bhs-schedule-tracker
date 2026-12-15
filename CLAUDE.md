# Agent instructions for BHS Bell

BHS Bell is a static site (plain HTML, CSS and JavaScript, no build step), live at
bhsbell.com. See `README.md` for the pages and how `scheduleData.json` drives them.

## Run it locally

- Start the site with the `site` configuration in `.claude/launch.json`. It serves the
  repository root at http://127.0.0.1:8080 with `python3 -m http.server`.
- Do not open the HTML files directly (`file://`). `script.js` and `countdown.js` load
  `scheduleData.json` with `fetch`, which fails without a server.
- There is nothing to install and no build step. Reload the page to see edits.

## Check changes live before pushing

Before any commit or push:

1. Start (or reuse) the `site` preview and open each page the change affects.
2. Check the result yourself, and check the browser console for errors.
3. Tell the user which pages and states to look at, and wait for their OK before you
   commit or push.

Home depends on the date and time, so a change to period logic or `scheduleData.json`
can look different on a weekend, a holiday or a special-schedule day. Say which day
types you checked and which you did not.
