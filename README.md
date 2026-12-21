# Master Scheduling demo (static)

A static, backend-free demo of the Pluma Master Scheduling app.

**This is a demo, not the live product.**

- All schools, staff, and students are made up.
- The schedules were generated in advance. The real solver does not run here,
  so imports, new solver runs, publication, and sign-in are not available.
- Edits on the board (moving sections, changing rooms, undo, history) are
  simulated in the browser. They are not saved and reset when the page reloads.

## What is in it

- Two sample schools: Maple Grove Elementary and Cedar Valley Middle & High.
- Two roles to switch between: scheduler and district admin.
- A baseline scenario and a what-if scenario per school, with pre-generated
  solver candidates.

Use the School and Role switchers in the demo bar, and "Reset demo" to start over.
A direct link to a view looks like `?school=secondary&role=district_admin#scenarios/board`.

## Running it

It is plain static files. Serve this folder with any static file server, for example:

```
python3 -m http.server 8300
```

Then open http://localhost:8300/. It also works from a sub-path such as GitHub Pages.

## Layout

- `index.html`, `assets/`: the built app.
- `demo-data/`: recorded, synthetic data the app reads in place of a backend.

This folder is build output. Do not edit the files by hand.
