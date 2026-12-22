## 1. Set up AURA to save images

In AURA's settings, turn on **saving images locally**, set the path to a folder of its own (here `/aura-staging`
inside the AURA container), and set the name templates. Since AURA 1.1.x, AURA can name the folder after the
movie's or show's **folder on disk** (`{{FolderName}}`), the name Kometa uses; that's the recommended setup:

| Image | Name template (recommended, AURA 1.1.x) | Or by TMDb ID (any AURA version) |
|---|---|---|
| Poster | `/{{LibraryTitle}}/{{FolderName}}/poster` | `/{{LibraryTitle}}/{{TMDBID}}/poster` |
| Backdrop | `/{{LibraryTitle}}/{{FolderName}}/background` | `/{{LibraryTitle}}/{{TMDBID}}/background` |
| Season poster | `/{{LibraryTitle}}/{{FolderName}}/Season{{SeasonNumber}}` | `/{{LibraryTitle}}/{{TMDBID}}/Season{{SeasonNumber}}` |
| Special season poster | `/{{LibraryTitle}}/{{FolderName}}/Season00` | `/{{LibraryTitle}}/{{TMDBID}}/Season00` |
| Title card | `/{{LibraryTitle}}/{{FolderName}}/S{{SeasonNumber}}E{{EpisodeNumber}}` | `/{{LibraryTitle}}/{{TMDBID}}/S{{SeasonNumber}}E{{EpisodeNumber}}` |
| Logo | `/{{LibraryTitle}}/{{FolderName}}/logo` | `/{{LibraryTitle}}/{{TMDBID}}/logo` |
| Square art | `/{{LibraryTitle}}/{{FolderName}}/square` | `/{{LibraryTitle}}/{{TMDBID}}/square` |
| Season backdrop | `/{{LibraryTitle}}/{{FolderName}}/Season{{SeasonNumber}}_background` | `/{{LibraryTitle}}/{{TMDBID}}/Season{{SeasonNumber}}_background` |
| Special season backdrop | `/{{LibraryTitle}}/{{FolderName}}/Season00_background` | `/{{LibraryTitle}}/{{TMDBID}}/Season00_background` |
| Collection poster | `/{{LibraryTitle}}/{{Title}}/collection-poster` | |
| Collection backdrop | `/{{LibraryTitle}}/{{Title}}/collection-backdrop` | |
| Collection logo | `/{{LibraryTitle}}/{{Title}}/collection-logo` | |
| Collection square art | `/{{LibraryTitle}}/{{Title}}/collection-square` | |

- **By folder name** the staging folders mirror Kometa's own names, and each edition of a movie (its own folder) gets
  its own images. **By TMDb ID** the script asks Plex which item has that ID; every folder with that ID gets the image.
  For editions by ID: `/{{LibraryTitle}}/{{TMDBID}}-{{Edition}}/poster` (the item without an edition gets `<ID>-`).
  Both kinds can be in staging at the same time, so switching templates needs nothing else.
- AURA's own default names work too: `season1-backdrop` and `season-specials-backdrop` are read as `Season01_background`
  and `Season00_background`. A template without a leading `/` still saves into staging (under the library's root folder
  name and the item's folder). `--check` reads AURA's templates and flags any whose file names the hand-off can't place.
- Logos, square art and season backdrops are new image types in AURA 1.1.2; Kometa uses them as `logo`, `square` and
  `Season01_background`. AURA's **thumb** has no Kometa asset, so it's left alone; don't select it, or leave its name.
- Collections: use `{{LibraryTitle}}` (the library's name), not AURA's default `{{LibraryFolderName}}` (a folder on
  disk). Both work, but with the library's name collections sort into the right library.

If you set AURA up with a `config.yaml`, the same in its format (AURA reads this file on its first start; after that,
change settings in the web UI):
```yaml
Images:
  SaveImagesLocally:
    Enabled: true
    Path: "/aura-staging"
    NameTemplates:
      Poster: "/{{LibraryTitle}}/{{FolderName}}/poster"
      Backdrop: "/{{LibraryTitle}}/{{FolderName}}/background"
      SeasonPoster: "/{{LibraryTitle}}/{{FolderName}}/Season{{SeasonNumber}}"
      SpecialSeasonPoster: "/{{LibraryTitle}}/{{FolderName}}/Season00"
      Titlecard: "/{{LibraryTitle}}/{{FolderName}}/S{{SeasonNumber}}E{{EpisodeNumber}}"
      Logo: "/{{LibraryTitle}}/{{FolderName}}/logo"
      SquareArt: "/{{LibraryTitle}}/{{FolderName}}/square"
      SeasonBackdrop: "/{{LibraryTitle}}/{{FolderName}}/Season{{SeasonNumber}}_background"
      SpecialSeasonBackdrop: "/{{LibraryTitle}}/{{FolderName}}/Season00_background"
      CollectionPoster: "/{{LibraryTitle}}/{{Title}}/collection-poster"
      CollectionBackdrop: "/{{LibraryTitle}}/{{Title}}/collection-backdrop"
      CollectionLogo: "/{{LibraryTitle}}/{{Title}}/collection-logo"
      CollectionSquareArt: "/{{LibraryTitle}}/{{Title}}/collection-square"
```
`{{LibraryTitle}}` is the Plex library's name, which is how the script knows which library to look in. A top folder
named after one of the library's **root folders** works too (AURA's `{{LibraryFolderName}}`, e.g. `movies-4k` for
`/data/movies-4k` in "4K Movies"), so a library with several root folders can be saved under any of them.

## 2. The folders

AURA's staging folder needs to be a folder on your server that AURA can write to and the hand-off can see:
```yaml
  aura:
    image: ghcr.io/mediux-team/aura:latest
    volumes:
      - /srv/aura/config:/config
      - /srv/aura/staging:/aura-staging          # AURA saves here
```
**Docker:** mount that folder at `/aura-staging` and Kometa's config folder at `/kometa` (see [Install](Install#docker-recommended)).
The hand-off reads `/kometa/config.yml` (Plex url/token, Discord webhook) and writes to `/kometa/assets`.

**Inside Kometa's container** (the ZIP): add the staging folder to Kometa's volumes with the same path, then recreate
Kometa (`docker compose up -d kometa`):
```yaml
  kometa:
    image: kometateam/kometa
    volumes:
      - /srv/kometa/config:/config               # config.yml, assets/, and aura-handoff/ from the ZIP
      - /srv/aura/staging:/aura-staging          # add this: the same folder, same path
```

## 3. Settings

Every setting is optional; with Kometa's usual layout, the defaults already fit. Set them in either place:
- **`aura-handoff.ini`**: copy `aura-handoff.ini.example`. Docker: put it in `/data`; ZIP: next to the script.
- **Environment variables**, which win over the file: `HANDOFF_` + the setting's name in capitals
  (`HANDOFF_AURA_DB`, `HANDOFF_HOLD_HOURS`, `HANDOFF_LAYOUT`…), `HANDOFF_PLEX_URL` / `HANDOFF_PLEX_TOKEN` for `[plex]`,
  and `HANDOFF_LIBRARIES=Movies=Movies; 4K Movies=Movies` for `[libraries]`. Settings are read again on every run.

In the Docker image the path defaults are `/aura-staging`, `/kometa/assets`, `/kometa/config.yml` and `/data`; the
table shows the ZIP's defaults:

| Setting | Default | Meaning |
|---|---|---|
| `[paths] staging` | `/aura-staging` | AURA's save folder |
| `[paths] assets` | `/config/assets` | Kometa's asset folder |
| `[paths] kometa_config` | `/config/config.yml` | Plex url/token and a Discord webhook are read from it |
| `[paths] data` | the script's folder | where `state.json`, `protected.txt` and `replaced/` live |
| `[plex] url`, `token` | from Kometa's config | only if you want other values. `<<PLEX_TOKEN>>`-style Kometa variables are read from the environment |
| `[options] layout` | `flat` | `flat` for `asset_folders: false`, `folders` for `asset_folders: true` |
| `[options] keep_replaced_days` | `14` | how long replaced assets are kept |
| `[paths] aura_db` | empty (off) | AURA's `AURA.db`, read-only, to remove [leftovers](Leftovers-from-an-older-set#leftovers-from-an-older-set) |
| `[options] staging_days` | `0` | days an image stays in staging after the hand-off (`0` = deleted in the same run, `never` = kept) |
| `[options] discord_webhook` | `kometa` | `kometa` = the first Discord webhook in Kometa's `run_end`, `error` or `changes`; `aura` = the webhook of AURA's own Discord notification (AURA Settings → Notifications), read from `aura_db` on every run, Kometa's if AURA has none; or a webhook URL; or `none` |
| `[options] hold_hours` | `24` | hours an image that can't be placed stays in staging before it's moved to `replaced/<date>/Unplaced/`; `never` = keep retrying. Collection images waiting for their collection have no limit |
| `[options] leftovers_in_plex` | `reset` | `reset` = when a [leftover](Leftovers-from-an-older-set#leftovers-from-an-older-set) is removed, put Plex's own image back so Plex stops showing it (see [Leftovers in Plex](Leftovers-from-an-older-set#leftovers-in-plex)); `keep` = leave Plex as it is |
| `[options] aura_collections` | `keep` | `delete` = delete the Plex collections AURA creates itself, so only Kometa's count. Needs `aura_db`; see [Collections AURA creates](Collections-new-in-AURA-110#collections-aura-creates) |
| `[options] episode_matching` | `on` | checks where each season/episode image belongs and holds [special cases](Special-cases-episodestxt#special-cases-episodestxt); `off` = copy by number like before 1.7.0. Needs a TMDb API key |
| `[options] fetch_skipped` | `on` | fetches the title cards and season images AURA [skips](Special-cases-episodestxt#images-aura-skips) because Plex has no episode with that number, so they can be placed by TMDb; rechecked for Auto Download sets when Plex adds episodes. Needs `aura_db`, episode matching and a TMDb key |
| `[tmdb] apikey` | Kometa's | TMDb API key for episode matching (and numeric collection names); read from Kometa's `tmdb: apikey` when not set |
| `[options] collections` | `Collections` | folder under assets for collection images (must be in Kometa's `asset_directory`); `.` = the assets folder. needs AURA 1.1.0 or later, see [Collections](Collections-new-in-AURA-110#collections-new-in-aura-110) |
| `[libraries]` | empty | empty = every library AURA saves, into the asset subfolder of the same name. Otherwise `<Plex library> = <folder under assets>` per library: only those are handed off. An empty value is the assets folder itself |

Examples for `[libraries]`:
```ini
[libraries]
# all libraries share one asset folder
Movies =
TV Shows =

# or: Plex library "4K Movies" uses the assets/Movies folder
4K Movies = Movies
```

Your Kometa config must look in the same folders, for example:
```yaml
libraries:
  Movies:
    settings:
      asset_directory: config/assets/Movies
```

## 4. Test it

```
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --check
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --dry-run
# ZIP inside Kometa's container:
docker exec kometa python3 /config/aura-handoff/aura-kometa-handoff.py --check
```
`--check` shows each folder, whether Plex answers, which libraries are in staging and where they'll go. Lines marked
`FIX` say what to change. `--dry-run` lists every copy it would make. Then save one poster in AURA, run the script
without `--dry-run`, and look for the file in your assets.

## 5. How often it runs

**Docker:** every `INTERVAL` (default `15m`; `90s`, `1h`… work too, at least 1 minute), starting when the container
starts. `docker stop` stops it straight away. To try something without waiting, run it once next to the running
container: `docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py` (overlapping runs are fine: a run
that starts while another is busy just exits). To start it in dry-run mode, set the command to `--loop --dry-run`.

**ZIP:** from the host's cron, `crontab -e`:
```
*/15 * * * * docker exec -u 1000:1000 kometa python3 /config/aura-handoff/aura-kometa-handoff.py >> /srv/kometa/config/aura-handoff/aura-handoff.log 2>&1
```
`-u 1000:1000` makes the new files belong to your user (use the owner of your asset folder: `ls -ln`). Without it,
the files are owned by the container's user, often root. Or run it with Python directly, with the paths in
`aura-handoff.ini` set to your host folders:
```
*/15 * * * * python3 /srv/aura-handoff/aura-kometa-handoff.py >> /srv/aura-handoff/aura-handoff.log 2>&1
```
Or keep it running with `python3 aura-kometa-handoff.py --loop` (uses `INTERVAL` from the environment).
Kometa picks the images up on its next run.
