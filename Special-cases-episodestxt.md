MediUX sets are numbered like TMDb. Your library may number episodes differently: TVDB order (most anime), DVD
order, or specials that are really regular episodes. Copied by number, a title card then lands on the wrong episode.
Since 1.7.0 the hand-off checks every show whose season or episode images it hands off:

- It looks each TMDb episode up in Plex: by its TMDb episode ID (Plex's own agent stores them), else by an air date
  only one episode has, else by air date and title (anime libraries with the TVDB agent).
- When every image belongs where its number says (almost every show), it's copied as before.
- When they don't agree, or the set's title names an order ("DVD Order", "Absolute", "TVDB"…), the show is a
  **special case**: its season and episode images wait in staging, with no time limit, and one Discord post (and the
  log) shows both layouts with Plex's episode titles. You decide with one line in **`episodes.txt`** in the data
  folder (`/data/episodes.txt` in Docker, so the `/data` folder on your host), read on every run.

Nothing is lost while a show waits: its images stay in staging until you add a line, and the rest of the run goes on.

## What the message looks like

```
special case, waiting for episodes.txt: Anime/Ghost Stories (2000) (14 image(s) belong to a different Plex episode or season than their number says)
  Anime/Ghost Stories (2000): by number S00E03 (not in Plex)  |  by TMDb episode S00E01 “The Headless Horsemen! Curse of Death”
  Anime/Ghost Stories (2000): by number S01E03 “The Curtain is Raised! The Cursed School Arts Festival: Kutabe”  |  by TMDb episode S01E04 “Requiem from the Dead: Elise”
  Anime/Ghost Stories (2000): by number S01E04 “Requiem from the Dead: Elise”  |  by TMDb episode S01E05 “The Bloody School Sports Festival: Datto”
```
Each line is one image: on the left the Plex episode it would go to **by number** (with Plex's title, or
`not in Plex`), on the right the Plex episode it belongs to **by TMDb** (with its title). Only images where the two
differ are listed. Here the cards' own titles on MediUX match the left side for the regular episodes and the right
side for the special, which gives the line in the [Ghost Stories example](#worked-examples).

## Deciding what to write, step by step

1. **Read the titles.** Open the set on MediUX (or in AURA) and compare the cards' episode titles with the two sides.
   Right side matches → `tmdb`. Left side matches → `number`. A mix → `number` (or `tmdb`) plus a mapping for the
   odd ones out.
2. **Check with your files** when you're not sure: list the show's episodes in Plex or on disk and compare a few
   titles with the set's cards on MediUX.
3. **Write the line** in `episodes.txt`:
   ```
   Anime/Ghost Stories (2000): number; S00E03 = S00E01
   ```
   The part before `:` is the Plex library name and the show's folder name, exactly as the message shows them.
4. **Dry-run it** and read where every card would go:
   ```
   docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --dry-run
   ```
   You'll see `Anime/Ghost Stories (2000): S00E03 -> S00E01 (episodes.txt)` for each card that goes somewhere other
   than its number, and `would copy … -> …` for each file. `tmdb` matches by air date and title, which can go wrong
   (see [Ghost Stories](#tmdb-guesses-wrong-ghost-stories) below), so look at the moves before
   going on.
5. **Let it run**, or run it now without `--dry-run`. The waiting images go in; anything they replace goes to
   `replaced/` for 14 days.

To change your mind later, edit the line; images already placed are moved with `--fix-episodes`
(see [below](#cards-already-placed)).

## The line, part by part

```
# <Library>/<folder name> [set <MediUX set ID>]: <how>; <cards> = <cards>; …
TV Shows/Firefly (2002): number; S00E01-S00E03 = S01E12-S01E14
Anime/Bleach (2004): tmdb
TV Shows/Lois & Clark (1993) [set 12345]: number
TV Shows/Some Show (2010): tmdb; Season00 = skip
```

| Part | Means |
|---|---|
| `number` | copy as numbered (the default when only mappings are given) |
| `tmdb` | each image goes to the Plex episode it belongs to by TMDb; a season poster to the first Plex season holding that TMDb season's episodes. A title card for a TMDb episode the library doesn't have (yet) isn't used (1.8.1; before, it went by its number, onto whatever episode Plex has there) |
| `skip` | don't use the show's season/episode images at all |
| `S00E01-S00E03 = S01E12-S01E14` | these images go there instead (same count on both sides; a range stays in one season; `S00E01-03` is short for the same) |
| `Season01 = Season02` | a season poster (and its backdrop) goes to another season |
| `S00E05 = skip` | don't use this image |
| `[set 12345]` | the line only counts for that MediUX set (the number in the Discord post); another set for the show is asked about again |
| `# …` | a comment: anything after `#` is ignored, so note why you chose it |

Mappings are always the **set's** numbers on the left and **your Plex** numbers on the right. They are applied on
top of `number` or `tmdb`: the listed images go where the mapping says, the rest by the line's `<how>`.

## Worked examples

These are real cases, each with the line that fixed it. Most special cases are one of these patterns.

**TMDb has one long season, Plex splits it in two** (common for anime with the TVDB agent). DAN DA DAN on TMDb is
one season of 24 episodes; Plex has Season 1 (12) and Season 2 (12). AURA only saves cards 1–12 (Plex has no
S01E13), and the hand-off [fetches the rest](#images-aura-skips). By TMDb, card 13 is Plex's S02E01:
```
Anime/DAN DA DAN (2024): tmdb
Anime/You and I Are Polar Opposites (2026): tmdb     # TMDb 1×25 = Plex 12 + 13
```

**TMDb splits a show in two seasons, Plex has one long season.** Turn A Gundam: TMDb 2 × 25, Plex 1 × 50. The set's
Season01 poster fits Plex's Season 1. Its Season02 poster is copied as `Season02` too, which Kometa never uses since
Plex has no Season 2 (add `Season02 = skip` if you'd rather not have the file at all):
```
Anime/Turn A Gundam (1999): number
```

**The set has one season poster, Plex has two seasons.** Mobile Suit Gundam: Iron-Blooded Orphans is one 50-episode
season on TMDb and two in Plex. By TMDb its Season01 poster would belong to both; `number` puts it on Season 1 and
leaves Season 2's poster as it is:
```
Anime/Mobile Suit Gundam Iron-Blooded Orphans (2015): number
```

**A special that your library files as a regular episode.** Make Some Noise's "Cut For Time (Season 1)" is TMDb's
S00E01, but this library files it as S01E11 and has no Specials folder:
```
TV Shows/Make Some Noise (2022): number; S00E01 = S01E11
```

**A special with a different number in Plex.** Ghost Stories: the set's S00E03 "The Headless Horsemen" is Plex's
S00E01; every regular episode matches by number:
```
Anime/Ghost Stories (2000): number; S00E03 = S00E01
```

<a id="tmdb-guesses-wrong-ghost-stories"></a>**`tmdb` guesses wrong.** For that same Ghost Stories library, `tmdb`
shifted the regular cards (card 3 → S01E04, card 4 → S01E05, as in the message above): matching by air date and
title went wrong for this library. The titles showed that the episodes are the same in the same order, so `number` plus the one
special is the right line. **Always dry-run a `tmdb` line and check a few titles** before you let it run.

**A special you don't have, matched to one you do.** Dragon Ball Z: the regular seasons match, and four specials are
numbered differently in Plex, so `tmdb` places them. But TMDb's S00E07 (the Year-End Show) isn't in the library,
and `tmdb` matched it to a different special (Gather Together). Skip that one card:
```
Anime/Dragon Ball Z (1989): tmdb; S00E07 = skip
```

**DVD order.** Firefly's "DVD Order" set puts the DVD-order cards on TMDb's slots: its S01E01 is the pilot, and its
three specials are DVD episodes 12–14. Neither `number` nor `tmdb` alone is right:
```
TV Shows/Firefly (2002): number; S00E01-S00E03 = S01E12-S01E14
```

**Long shows: skip the few cards `tmdb` can't tell apart.** One Piece (a TMDb-order set, a TVDB-ordered library):
`tmdb` places the cards correctly by air date and title, except four: two
TMDb specials that share their air date with regular episodes, and two regular episodes that landed on specials.
Those four are skipped, and the line only counts for that set (its ID is in the message):
```
Anime/One Piece (1999) [set 31718]: tmdb; S00E09 = skip; S00E34 = skip; S15E590 = skip; S18E803 = skip
```

**Good to know about `tmdb`:** a card whose TMDb episode it can't find in Plex keeps its own number. If Plex has a
*different* episode under that number, the card lands there, so look for those in the dry run and `skip` them.

**Why it can't simply be automatic:** a set's numbering is whatever its creator chose, and TMDb's air dates and
titles don't always match your files. The examples above needed `number`, `tmdb`, mappings and skips, and only the
episode titles could tell which.

<a id="cards-already-placed"></a>**Cards already placed by an older version:** `--fix-episodes --dry-run` lists every
special case among the shows you saved in AURA and, for shows with a line, the moves it would make; run it without
`--dry-run` to move them. Only images at least as new as AURA's download of that set are moved (older ones are your
own); anything they replace goes to `replaced/`.

## Images AURA skips

AURA saves a title card only when Plex has an episode with exactly that number (season images likewise). When Plex
splits one TMDb season in two (common for anime), the cards of the second part are never saved, and AURA doesn't say
so. With `fetch_skipped = on` (the default) the hand-off reads the saved set from AURA's database and fetches those
images from MediUX's public image host (`img.mediux.io`, the same files AURA downloads, in AURA's Download Quality)
into staging under their TMDb numbers. From there they go the usual way: a special case until `episodes.txt` says
how, then placed. Only images whose episode Plex has under some number are fetched.

A set is checked each time AURA downloads it. When a set with **Auto Download** on in AURA had skipped images, it's
checked again on every run: when Plex gets new episodes, their cards follow (TMDb's episode list is refreshed first).
Each image is fetched once, again only if MediUX updates it.
