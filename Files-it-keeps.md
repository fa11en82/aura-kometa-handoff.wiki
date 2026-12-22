In the `data` folder (`/data` in Docker, the script's folder for the ZIP):

| File | What |
|---|---|
| `aura-handoff.ini` | your settings |
| `protected.txt` | protected items, if you made one |
| `state.json` | what has been handed off, reported and is waiting for its collection, so each image is copied and posted once. Delete it and the next run checks everything again (identical files aren't copied twice) |
| `replaced/<date>/<library>/` | assets it replaced, named `<name> [YYYY-MM-DD HHMM].<ext>`, kept 14 days. To undo, copy one back under its original name |
| `replaced/<date>/Unplaced/` | images that couldn't be placed within `hold_hours`, named after their staging path |
| `.lock` | stops two runs at once |
| `.last-run` | when the last run finished; the Docker healthcheck reads it |
