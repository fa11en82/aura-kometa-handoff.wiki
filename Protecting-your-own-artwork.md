If you made a poster yourself and don't want AURA's to replace it, add a line to `protected.txt` (in the `data`
folder, next to the script by default):
```
# the whole item: poster, background, seasons, title cards
Movies/Alien (1979)
# one image only
TV Shows/Severance (2022)_Season01
```
Use the Plex library name and the media folder name, plus `_background`, `_Season01` or `_S01E02` for one image. A
protected image that already exists is left as it is and posted to Discord once; missing images of a protected item
are still added. Remove the line and AURA's image is used on the next run, if it's still in staging.

**Title cards that print the wrong number:** MediUX title card sets are numbered like TMDb, and many cards print
"Season x | Episode y" on the image. When your library numbers the show differently (a special that TMDb counts as a
regular episode, a pilot split in two, DVD order), [episode matching](Special-cases-episodestxt#special-cases-episodestxt) puts each card on the right
episode, but the number printed on the card is still TMDb's. The script can't change what an image shows. If you fix
those cards yourself (edit the number, or make a card for an episode the set doesn't have), protect each one with a
`_S01E02` line so a new download of the set doesn't put the originals back. `--fix-episodes` leaves protected cards
where they are too.
