The hand-off replaces image by image. Without this option, an item that had a poster, background and season
posters from one set, and then gets a set with only a poster, keeps the old background and season posters: a mix of
two sets.

Set `[paths] aura_db` to AURA's database (`AURA.db` in AURA's config folder) and, after an item's new images are
handed off, the script reads which set each image type was saved from and what that set contains. Per type (poster,
background, logo, square art, season posters and backdrops, title cards):

| In AURA you… | Kometa's image of that type |
|---|---|
| chose it from a set | kept if the set has it, removed if not (e.g. `Season03` when the set has seasons 1-2). Title cards: only in the seasons the set has title cards for, so a set for season 1 leaves your specials alone |
| chose it, but no set has one yet (AURA's "Future" line) | kept until a set has one |
| didn't choose it | kept: it isn't from that set (before 1.7.0 it was removed when no saved set had that type, so a poster-only set removed your background) |

Removed images go to `replaced/<date>/` like replaced ones (kept 14 days). Never touched: items AURA has no saved
set for, protected items and images, collections, items whose images are still waiting in staging, and items where
an image the set should give isn't in Kometa's folder yet. Only items that get a new set from now on are cleaned.

Give the script read access to the database, for example:
```yaml
      - /srv/aura/config:/aura-config:ro          # then: aura_db = /aura-config/AURA.db (HANDOFF_AURA_DB)
```
`--check` shows whether it can read it.

## Leftovers in Plex

**Why it's needed.** Kometa doesn't show an asset by itself: it *uploads* it to Plex, and Plex keeps the uploaded
image. When an asset is later removed, Kometa has nothing to upload, does nothing, and Plex goes on showing the old
image. So without this step a removed leftover (an old background, a season the new set doesn't have) is gone from
Kometa's folder but still on screen in Plex.

**How it works** (`leftovers_in_plex = reset`, the default):
1. Right after a leftover is moved to `replaced/`, the hand-off finds its place in Plex by the item's folder: the
   movie or show, the season (`Season02`), or the episode (`S02E05`).
2. It looks at that image's list in Plex (the same list as *Edit → Poster* in Plex Web). If the selected image is an
   **upload** (what Kometa put there), it selects one of **Plex's own** instead: the agent's choice first, else
   another image from the metadata source (TMDb, TVDB…), else, for an episode, Plex's frame from the video. Uploads
   are never deleted, and nothing else changes.
3. If Plex already shows its own image, or Plex doesn't have that season or episode, there's nothing to do.
4. If Plex can't be reached, it tries again on the next runs (for `keep_replaced_days`).

The log then says `Plex: put Plex's own image back for leftover Anime/Show (2020)_Season02 (…)`. Items with Kometa
**overlays** (title cards, posters with ratings) fit in too: Kometa's next overlay run sees the asset is gone and
builds the overlay on Plex's own image.

**If it happens anyway.** Plex keeps showing a removed image when:

| Case | What you see | Fix |
|---|---|---|
| Plex has no image of its own for it (only uploads) | Discord: "removed leftover(s) still show in Plex", and `still shows the removed image` in the log | In Plex: *Edit → Poster* (or *Background*) and pick another, or *Refresh Metadata* to fetch the agent's; or put an asset you like in Kometa's folder |
| It was removed by a version before 1.8.0, or with `leftovers_in_plex = keep` | the old image in Plex, no file in Kometa's folder | `--reset-plex "<Library>/<folder name>_<image>"`, e.g. `--reset-plex "Anime/Mobile Suit Gundam Unicorn RE0096 (2016)_Season00"`. Several at once are fine. Removed leftovers are listed in the log (`removed leftover …`) and kept in `replaced/<date>/<library>/` |
| You deleted an asset yourself | the same | the same: `--reset-plex` |
| A Plex app still shows the old image, Plex Web the new one | | the app's own image cache: reopen the app or clear its cache |

`--reset-plex` refuses an image whose asset is still in Kometa's folder: Kometa owns that one, and a reset would only
last until Kometa uploads the asset again. Try it with `--dry-run` first: it shows which image it would pick.
