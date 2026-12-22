```
AURA ── saves by TMDb ID ──▶ <staging>/Movies/348/poster.jpg
                                        │
aura-kometa-handoff.py (every 15 min):  │ asks Plex: TMDb 348 in Movies = folder "Alien (1979)"
                                        ▼
                             <assets>/Movies/Alien (1979).jpg ──▶ Kometa applies it on its next run
```

| AURA saves | Kometa `asset_folders: false` (`layout = flat`) | Kometa `asset_folders: true` (`layout = folders`) |
|---|---|---|
| `poster` | `Alien (1979).jpg` | `Alien (1979)/poster.jpg` |
| `background` | `Alien (1979)_background.jpg` | `Alien (1979)/background.jpg` |
| `Season01` (`Season00` = specials) | `Severance (2022)_Season01.jpg` | `Severance (2022)/Season01.jpg` |
| `S01E02` (title card) | `Severance (2022)_S01E02.jpg` | `Severance (2022)/S01E02.jpg` |

What it takes care of:
- **Replacing safely:** an asset it replaces (same name, any image type: `.jpg`, `.png`, `.webp`…, any case) is moved
  to `replaced/<date>/` and kept 14 days, so a change of mind costs nothing.
- **Protected items:** list items or single images in `protected.txt` and they're never replaced (see
  [below](Protecting-your-own-artwork#protecting-your-own-artwork)).
- **Problems are reported once:** an image whose TMDb ID isn't in that Plex library, with an unexpected name, or in no
  library or collection folder, is posted to Discord once and retried every run for 24 hours (`hold_hours`). If it
  still can't be placed, it's moved out of staging to `replaced/<date>/Unplaced/` and listed once more.
- **Collections that don't exist yet:** a collection image waits in staging, with no time limit, until the collection
  exists (see [below](Collections-new-in-AURA-110#waiting-for-a-collection)).
- **Newest wins:** if AURA saved the same image twice (for example a collection under two library folders), the one
  it saved last is used and the older one is skipped.
- **Staging tidies itself:** an image is deleted from staging as soon as it's handed off (since 1.3.0; set
  `staging_days` to keep them longer). Protected and unmatched images stay until they can be applied.
- **Leftovers from an older set (optional):** when an item gets a new set, its older images that the new set doesn't
  cover are moved to `replaced/` too, and Plex's own image is put back so Plex stops showing them (see
  [Leftovers](Leftovers-from-an-older-set#leftovers-from-an-older-set)). Needs `[paths] aura_db`.
- **The same movie twice** (two editions in two folders): both folders get the image.
- **Unfinished files:** an image younger than 60 seconds is left for the next run, in case AURA is still writing it.
- `--dry-run` shows what it would do and changes nothing; `--check` tests your setup.

It only writes into your asset folders and its own folder. It doesn't change AURA. In Plex it changes only two things:
for a [leftover it removed](Leftovers-from-an-older-set#leftovers-in-plex) it puts Plex's own image back (`leftovers_in_plex`), and with
[`aura_collections = delete`](Collections-new-in-AURA-110#collections-aura-creates) it deletes the Plex collections AURA creates itself.
