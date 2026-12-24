> **Status:** AURA saves collection images from **version 1.1.0** (released December 2026). Older versions apply them to
> the Plex collection only, so with those this part has nothing to do. The feature is new on AURA's side, so its
> folder layout may still change; if it does, a new version of this script will follow.

AURA 1.1.0's default: `<save path>/{{LibraryFolderName}}/{{Title}}/collection-poster.<ext>`, `collection-backdrop.<ext>`
and `collection-square.<ext>`. `{{LibraryFolderName}}` is a folder name on disk (for example `movies`), **not** the
Plex library name, so the script doesn't rely on it: **any folder in staging that holds `collection-*` images is read
as a collection, named after that folder.** `collection-square` is skipped quietly (Kometa doesn't use square art) and
cleaned up with the rest of staging. Also accepted:

| In AURA's staging folder | Read as |
|---|---|
| `<anything>/<Collection Name>/collection-poster.jpg`, `collection-backdrop.jpg` | AURA 1.1.0's default |
| `<Library>/<TMDb collection ID>/collection-...` | an ID instead of the name: the folder name is always tried as a name first (titles can be digits, like `300`); only if nothing matches is TMDb asked for that collection ID's name, with Kometa's `tmdb` apikey |
| `Collections/<name>/poster.jpg`, `background.jpg` or `backdrop.jpg` | a `Collections` folder |

Where they go: one shared folder for all libraries, set by `collections` in `[options]` (default `Collections`, under the assets folder), with no library in the name.
**Kometa only finds collection assets in a folder that is in its `asset_directory` list**, for example:
```yaml
settings:
  asset_directory:
  - /config/assets/Movies
  - /config/assets/Collections
```
Kometa finds collection assets by the collection's name, so the script picks the name like this:
1. an asset that's already in the collections folder with a matching name, ignoring case and punctuation
   (`Spider-Man: Spider-Verse` from AURA → your existing `Spider-Man Spider-Verse.jpg`; a trailing " Collection"
   may be dropped);
2. otherwise a Plex collection with that title, from the library the staging folder belongs to first, then any
   other (also ones not listed in `[libraries]`: collection assets are shared by all libraries), named the way Kometa
   names files (`\ / : * ? " < > |` removed, the spaces around them kept: `Alien / Predator` → `Alien  Predator`,
   with two spaces, and so in `protected.txt` too). The log marks these as a "new collection asset name": check it is the
   collection's name in Kometa;
3. otherwise it [waits](#waiting-for-a-collection) until such a collection exists.

flat: `Spider-Man Spider-Verse.jpg`, `Spider-Man Spider-Verse_background.jpg`;
folders: `Spider-Man Spider-Verse/poster.jpg`, `Spider-Man Spider-Verse/background.jpg`.
Replaced images, protected.txt (`Collections/<name>`) and the staging cleanup work as for movies and shows.
AURA 1.1.0 also has a setting to save images without applying them in Plex; see
[Should AURA also change Plex?](Should-AURA-also-change-Plex#should-aura-also-change-plex).

## Waiting for a collection

A collection image whose collection doesn't exist yet (no matching asset, no Plex collection with that name) isn't
thrown away after `hold_hours`. It stays in staging and goes in on the first run after the collection exists, for
example once Kometa makes it (Kometa skips collections below its `minimum_items`, so a series where you own one movie
often has none). It's posted to Discord once ("waiting for their collection"). To drop one, delete it from staging.

## Collections AURA creates

When you save a MediUX collection set and AURA finds no Plex collection with TMDb's name for it, AURA creates one
itself, and locks the Collection field of the items it adds. TMDb's names usually end in "Collection" ("The Avengers
Collection") while Kometa's don't ("The Avengers"), so if Kometa manages your collections you get duplicates.

With `aura_collections = delete` (needs `[paths] aura_db`):
- collections AURA created (AURA's database lists them) don't count when matching, so the images go to Kometa's
  collection of the same name without "Collection", or [wait](#waiting-for-a-collection) until Kometa makes it;
- they are deleted from Plex once they are 10 minutes old (AURA has finished with them). Only collections AURA's
  database says it created, and only if the title still matches; protect one with `Collections/<name>`;
- before deleting, the collection's items are noted; afterwards, any whose Collection field is still locked is
  unlocked, so Plex and Kometa can still edit it. Only the lock changes. Each run that deleted something posts once.

AURA may create the same collection again the next time it saves that set; the next run deletes it again.
