| Message | What to do |
|---|---|
| `not found in Plex by TMDb ID` | The item isn't in that Plex library, or Plex matched it to another TMDb entry. Fix the match in Plex; the image is retried every run |
| `unexpected file name` | AURA's name templates differ from [step 1](Setup#1-set-up-aura-to-save-images) |
| `'X' in staging isn't a handled Plex library or one of its root folders` (`--check`) | The top folder isn't a Plex library's name or root folder name, or `[libraries]` leaves that library out. Only collection images in it are used |
| `in no library or collection folder` | The image isn't in a `<library>/<TMDb ID>/` or collection folder; check AURA's name templates |
| `waiting for its collection` | No collection with that name exists yet; it goes in once one does. Delete it from staging to drop it |
| `skipped …: comes from the newer …` | AURA saved the same image twice; the newer one was used |
| `no Plex url/token` | Set `kometa_config` to Kometa's `config.yml`, or fill in `[plex]` |
| `Plex: HTTP Error 401` | The token is wrong or expired |
| Copied, but Plex doesn't show it | Kometa applies assets on its next run. Check that `asset_directory` covers the folder and `layout` matches `asset_folders` |
| `special case, waiting for episodes.txt: …` | The show's title cards are numbered differently from your library. Add a line to `episodes.txt`: [step by step](Special-cases-episodestxt#deciding-what-to-write-step-by-step), [examples](Special-cases-episodestxt#worked-examples) |
| `episodes.txt line N: … line skipped` | That line has a typo; the message says what. Common: a missing space after `:`, or ranges of different lengths on both sides of `=` |
| A title card is on the wrong episode | The show needs (another) `episodes.txt` line. Fix the line, then `--fix-episodes --dry-run` and `--fix-episodes` to move cards already placed |
| A show's cards never arrive, no message | Its line says `skip`, or the cards are listed `skipped … (episodes.txt: not used)` in the log |
| `Plex: … still shows the removed image` | Plex has nothing of its own to go back to: pick an image in Plex, see [Leftovers in Plex](Leftovers-from-an-older-set#leftovers-in-plex) |
| `Plex: couldn't reset … yet` | Plex didn't answer; it's tried again on the next runs |
| `--reset-plex …: the asset is still in Kometa's folder` | Remove the asset first (it's Kometa's image while it's there), or replace it there |
| `Permission denied` | The script's user can't write to the assets folder; use `docker exec -u <uid>:<gid>` or fix the folder's owner |
