## Options

| Option | What it does |
|---|---|
| *(none)* | one run, then exit. In the Docker image the default command is `--loop` instead |
| `--check` | tests the settings, folders, Plex, AURA's database and Discord; changes nothing. Lines marked `FIX` say what to change |
| `--dry-run` | a full run that only logs what it would do: no copies, no deletions, no Discord posts, nothing saved |
| `--once` | one run, then exit (useful as the Docker command, which otherwise loops) |
| `--loop` | keeps running: one run every `INTERVAL` (default 15 minutes). `--loop --dry-run` keeps dry-running |
| `--fix-episodes` | re-sorts season/episode images already in Kometa's folders the way `episodes.txt` says, and lists special cases that have no line yet. With `--dry-run` it only lists the moves. Needs `aura_db` and a TMDb key |
| `--reset-plex IMAGE…` | puts Plex's own image back for these images, named as in `protected.txt` (`"TV Shows/Severance (2022)_Season01"`). Refuses an image whose asset is still in Kometa's folder. With `--dry-run` it only shows what it would pick. See [Leftovers in Plex](Leftovers-from-an-older-set#leftovers-in-plex) |
| `--health` | exit code 0 if a run finished within 2 × `INTERVAL` + 5 minutes, else 1 (the Docker healthcheck) |
| `--config FILE` | settings file (default: `HANDOFF_CONFIG`, else `aura-handoff.ini` next to the script) |
| `--version` | prints the version |
| `--help` | lists the options |

## One-off use

**Docker, container running** (`docker exec` uses the container's own settings and user):
```
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --check      # test the setup
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --dry-run    # what it would do now
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py              # run now, don't wait for the schedule
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --health     # when the last run finished
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --version
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --fix-episodes --dry-run   # cards on the wrong episode
docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --reset-plex "TV Shows/Severance (2022)_Season03"   # Plex still shows a removed image
docker logs aura-kometa-handoff --tail 50                                        # what it has done
docker logs -f aura-kometa-handoff                                               # follow it live
```

**Docker, without a running container** (same volumes as in the compose file; `--once` so it exits):
```
docker run --rm -u 1000:1000 -v /srv/aura/staging:/aura-staging -v /srv/kometa/config:/kometa \
  -v /srv/aura-kometa-handoff:/data ghcr.io/mediux-team/aura-kometa-handoff --check
docker run --rm -u 1000:1000 -v /srv/aura/staging:/aura-staging -v /srv/kometa/config:/kometa \
  -v /srv/aura-kometa-handoff:/data ghcr.io/mediux-team/aura-kometa-handoff --once
```

**Python on Linux or macOS** (from the folder with the script, or give its full path):
```
python3 aura-kometa-handoff.py --check
python3 aura-kometa-handoff.py --dry-run
python3 aura-kometa-handoff.py
python3 aura-kometa-handoff.py --config /srv/aura-handoff/other.ini --dry-run
HANDOFF_HOLD_HOURS=never python3 aura-kometa-handoff.py --dry-run   # try a setting without editing the ini
```

**Inside Kometa's container** (the ZIP unpacked into Kometa's config folder):
```
docker exec kometa python3 /config/aura-handoff/aura-kometa-handoff.py --check
docker exec -u 1000:1000 kometa python3 /config/aura-handoff/aura-kometa-handoff.py
```

**Windows** (Command Prompt in the unzipped folder):
```
aura-handoff.bat --check
aura-handoff.bat --dry-run
aura-handoff.bat                       :: one run, output added to aura-handoff.log
py -3 aura-kometa-handoff.py --check   :: the same without the .bat
type aura-handoff.log                  :: what it has done
```

## Scheduled use

**Docker** schedules itself: one run when the container starts, then every `INTERVAL`.
```yaml
    environment:
      - INTERVAL=15m           # 90s, 15m, 1h… (at least 1 minute)
    # command: ["--loop", "--dry-run"]    # try it out first: dry runs on the schedule
```
```
docker compose up -d aura-kometa-handoff              # start (or apply compose changes)
docker compose restart aura-kometa-handoff            # restart (settings in the ini apply without this)
docker compose stop aura-kometa-handoff               # pause the schedule
docker compose pull aura-kometa-handoff && docker compose up -d aura-kometa-handoff   # update
docker inspect --format '{{.State.Health.Status}}' aura-kometa-handoff                 # healthy / unhealthy
```
Watchtower or similar can keep it updated: `latest` follows every release, `1.8` only bug fixes of 1.8.

**cron on Linux or macOS** (`crontab -e`):
```
# Python on the host
*/15 * * * * python3 /srv/aura-handoff/aura-kometa-handoff.py >> /srv/aura-handoff/aura-handoff.log 2>&1
# or inside Kometa's container (-u: the owner of your asset folder, see ls -ln)
*/15 * * * * docker exec -u 1000:1000 kometa python3 /config/aura-handoff/aura-kometa-handoff.py >> /srv/kometa/config/aura-handoff/aura-handoff.log 2>&1
```
Remove the line again with `crontab -e` to stop it.

**systemd** (Linux, instead of cron), as your user: `~/.config/systemd/user/aura-handoff.service`
```ini
[Unit]
Description=AURA -> Kometa hand-off

[Service]
ExecStart=/usr/bin/python3 /srv/aura-handoff/aura-kometa-handoff.py --loop
Environment=INTERVAL=15m
Restart=on-failure

[Install]
WantedBy=default.target
```
```
systemctl --user daemon-reload
systemctl --user enable --now aura-handoff     # start now and at every boot (loginctl enable-linger $USER: also when logged out)
journalctl --user -u aura-handoff -f           # its log
systemctl --user disable --now aura-handoff    # stop it
```

**Windows Task Scheduler** (Command Prompt):
```
schtasks /Create /TN "AURA hand-off" /SC MINUTE /MO 15 /TR "\"C:\AURA\aura-handoff\aura-handoff.bat\""
schtasks /Run /TN "AURA hand-off"                  :: run it now
schtasks /Query /TN "AURA hand-off" /V /FO LIST    :: last and next run
schtasks /Change /TN "AURA hand-off" /DISABLE      :: pause (/ENABLE to resume)
schtasks /Delete /TN "AURA hand-off" /F            :: remove it
```
To stop a window flashing up every 15 minutes, open the task in Task Scheduler and choose *Run whether user is
logged on or not*.

**Any system, kept running in a window:** `python3 aura-kometa-handoff.py --loop` (Windows: `py -3 aura-kometa-handoff.py --loop`). Ctrl+C stops it.

## Environment variables

Every setting can be an environment variable; it wins over `aura-handoff.ini`. Empty = not set.

| Variable | Setting | Docker default |
|---|---|---|
| `INTERVAL` or `HANDOFF_INTERVAL` | time between runs with `--loop` | `15` (minutes) |
| `HANDOFF_CONFIG` | path of the settings file | `/data/aura-handoff.ini` |
| `HANDOFF_STAGING` | `[paths] staging` | `/aura-staging` |
| `HANDOFF_ASSETS` | `[paths] assets` | `/kometa/assets` |
| `HANDOFF_KOMETA_CONFIG` | `[paths] kometa_config` | `/kometa/config.yml` |
| `HANDOFF_DATA` | `[paths] data` | `/data` |
| `HANDOFF_AURA_DB` | `[paths] aura_db` | *(off)* |
| `HANDOFF_PLEX_URL`, `HANDOFF_PLEX_TOKEN` | `[plex] url`, `token` | from Kometa's config |
| `HANDOFF_LAYOUT` | `[options] layout` | `flat` |
| `HANDOFF_KEEP_REPLACED_DAYS` | `[options] keep_replaced_days` | `14` |
| `HANDOFF_STAGING_DAYS` | `[options] staging_days` | `0` |
| `HANDOFF_HOLD_HOURS` | `[options] hold_hours` | `24` |
| `HANDOFF_DISCORD_WEBHOOK` | `[options] discord_webhook` | `kometa` |
| `HANDOFF_COLLECTIONS` | `[options] collections` | `Collections` |
| `HANDOFF_LEFTOVERS_IN_PLEX` | `[options] leftovers_in_plex` | `reset` |
| `HANDOFF_AURA_COLLECTIONS` | `[options] aura_collections` | `keep` |
| `HANDOFF_EPISODE_MATCHING` | `[options] episode_matching` | `on` |
| `HANDOFF_FETCH_SKIPPED` | `[options] fetch_skipped` | `on` |
| `HANDOFF_TMDB_APIKEY` | `[tmdb] apikey` | from Kometa's config |
| `HANDOFF_LIBRARIES` | `[libraries]`, as `Movies=Movies; 4K Movies=Movies` | *(every library)* |
| `TZ` | time zone of the log | `UTC` |

## Everyday tasks

| To… | Do this |
|---|---|
| use AURA's image after all, for a protected item | remove its line from `protected.txt`; it's applied on the next run if it's still in staging |
| keep your own poster | add `<Library>/<folder name>` (or `Collections/<name>`) to `protected.txt` |
| undo a replacement | copy the file from `replaced/<date>/<library>/` back under its original name (without ` [date time]`) |
| get an image back that was moved out | it's in `replaced/<date>/Unplaced/`, named after its staging path |
| drop an image that's waiting for its collection | delete it from AURA's staging folder |
| check everything again from scratch | stop it, delete `state.json`, start it (identical files aren't copied twice; reported problems are posted again) |
| see what it remembers | `python3 -m json.tool state.json` in its data folder |
| Plex still shows an image that's no longer in Kometa's folder | `--reset-plex "<Library>/<folder name>_<image>"`, see [Leftovers in Plex](Leftovers-from-an-older-set#leftovers-in-plex) |
| see what it did | `docker logs aura-kometa-handoff`, `aura-handoff.log`, or the Discord channel |
