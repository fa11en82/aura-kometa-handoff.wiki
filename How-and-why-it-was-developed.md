## The problem

[AURA](https://github.com/mediux-team/aura) makes choosing MediUX artwork easy: browse the sets, click, done. But
AURA applies the images to Plex directly, and my posters are managed by **Kometa** from its asset folders. On its
next run Kometa put my assets back over everything I had picked in AURA, and nothing I picked in AURA ended up in my
assets, which are also my artwork backup.

Without AURA, the usual way to get MediUX artwork into Kometa is to copy each set's **Kometa YAML** from MediUX
into a metadata file, one block per show or movie, and repeat that whenever a set changes, a creator adds title cards
for a new season, or you pick a different set. With dozens or hundreds of sets that's a lot of copying, and the
YAML only covers what it held on the day you copied it. I wanted to choose artwork by clicking in AURA and have
Kometa keep up by itself: no YAML lists to fetch, paste or maintain, and sets with **Auto Download** in AURA bringing
their updates (new title cards, replaced posters) into Kometa's assets on their own.

AURA can save the images to a folder as well. The catch is the file names. Kometa finds an asset by the item's
**folder name** in your media library (`Alien (1979).jpg`), and in my libraries about 1 in 4 folders differ from the
Plex title: a different year, an edition, `{tmdb-…}` tags, punctuation. AURA's name templates couldn't use the
folder name then, but they could use the **TMDb ID**. So AURA saved by ID, and this tool asks Plex which item has that
ID and what its folder is called, and copies the image to the name Kometa looks for. (AURA 1.1.x added
`{{FolderName}}`; both ways work now.)

## How it grew

It started as a script on my own server and grew one real problem at a time. Each version fixed something that
actually happened:

| Version | What happened | What it does about it |
|---|---|---|
| 1.0 | Images picked in AURA never reached Kometa; the alternative was fetching each set's YAML from MediUX by hand and keeping it up to date | Looks each TMDb ID up in Plex and copies the image under Kometa's name. A replaced asset is kept 14 days in `replaced/`, my own artwork can be protected (`protected.txt`), and a problem is posted to Discord once instead of every run |
| 1.0 | `Alien (1979).jpg` and `Alien (1979).png` side by side: Kometa picked one at random | Other formats of the same asset are moved aside, so there is only ever one file per image |
| 1.1 – 1.2 | AURA 1.1.0 started saving **collection** images, in folders named after the collection | Any folder with `collection-*` images is a collection; its name is matched to Kometa's collection asset or Plex collection. Titles that are numbers (`300`) are tried as names before TMDb IDs |
| 1.3 | AURA's save folder kept growing: every image existed twice | Staging files are deleted as soon as they're handed off |
| 1.3 | An item that got a new set kept images from the old set (old background, Season 3 the new set doesn't have) | Optional leftover cleanup from AURA's own database: what the new set doesn't cover goes to `replaced/` |
| 1.4 | AURA started naming folders after a library's **root folder** (`movies-d`) instead of the library | A root folder's name counts as its library |
| 1.4 | The same collection arrived twice (two root folders) and the older one could win | Newest wins |
| 1.4 | Images AURA saved that could never be placed piled up in staging forever | Held 24 hours (`hold_hours`), then moved to `replaced/<date>/Unplaced/`, never just deleted |
| 1.4 | A collection image arrived before Kometa had made the collection (Kometa skips collections below `minimum_items`) | It waits, with no time limit, and goes in once the collection exists |
| 1.4 | AURA **created its own Plex collections** ("The Avengers Collection") next to Kometa's ("The Avengers"), and locked the movies' Collection field | Optional: those collections are ignored and deleted, and the field is unlocked again |
| 1.5 | Running it meant a cron line on the host and `docker exec` into Kometa; it couldn't run on Windows at all | Its own Docker image with a schedule and healthcheck; settings as environment variables; Windows support with a `.bat` launcher |
| 1.6 | Its Discord posts belonged in AURA's channel, not Kometa's | `discord_webhook = aura` reads AURA's own webhook |
| 1.8 | A leftover removed from Kometa's folder kept showing in Plex: Kometa had uploaded it, and with the asset gone Kometa does nothing more | Plex's own image (from its agent) is put back for each removed leftover; `--reset-plex` does the same for any image by hand |
| 1.7 | AURA learned `{{FolderName}}` and new image types; title cards landed on the wrong episode when a library numbers episodes differently (Firefly's DVD order, anime in TVDB order), or AURA skipped them altogether; a poster-only set removed the existing background | Folder-name staging and editions; logos, square art and season backdrops; special cases wait for `episodes.txt` instead of being guessed; title cards AURA skips (Plex numbers the show differently) are fetched, and followed for Auto Download sets; leftovers only of image types you took from a set |

## What it's careful about

- **Never loses an image.** Anything it replaces or gives up on is moved to `replaced/` and kept 14 days.
- **Changes only what it's meant to.** It writes to Kometa's asset folders and its own folder. It reads AURA's
  database read-only. In Plex it only puts Plex's own image back for a [leftover it removed](Leftovers-from-an-older-set#leftovers-in-plex), and
  deletes collections only if you turn on [`aura_collections = delete`](Collections-new-in-AURA-110#collections-aura-creates).
- **Tells you once.** Each problem is posted to Discord one time, not every 15 minutes.
- **Safe to run any time.** It remembers what it handed off, skips files AURA is still writing, and a second run
  that starts while one is busy just exits. `--dry-run` shows everything it would do without doing it.

On my server it has handed several thousand images over to Kometa since December 2026.
