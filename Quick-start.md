New to this? These steps take about 15 minutes. Each one says what you should see before going on.

1. **Tell AURA to save the images it applies.** In AURA's settings, turn on *Save images locally*. Path: a
   folder AURA can write to (for example `/aura-staging` inside AURA's container). Name templates: copy them from the
   [table in step 1](Setup#1-set-up-aura-to-save-images) (the left column, `{{FolderName}}`).
   *You should see:* after you save any poster in AURA, a file such as `Movies/Alien (1979)/poster.jpg` in that folder.
2. **Add the container.** Copy the [compose example](Install#docker-recommended) and change the three folders on the left:
   AURA's save folder → `/aura-staging`, Kometa's config folder (the one with `config.yml`) → `/kometa`, and an empty
   folder of its own → `/data`. Set `user:` to the owner of your Kometa assets (`ls -ln` shows the numbers).
3. **Start it and check it:**
   ```
   docker compose up -d aura-kometa-handoff
   docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --check
   ```
   *You should see:* every line `ok` (or `..` for information). A line marked `FIX` says what to change; change it and
   run `--check` again.
4. **Watch a dry run:** `docker exec aura-kometa-handoff python3 /app/aura-kometa-handoff.py --dry-run`.
   *You should see:* `would copy Movies/Alien (1979)/poster.jpg -> Movies/Alien (1979).jpg` for each image in staging.
   Nothing is changed yet.
5. **Let it run.** It runs by itself every 15 minutes (`docker logs aura-kometa-handoff` shows `copied …`). Kometa
   applies the new assets on its next run.

That's all most people need. Two things can come up later:
- **A show waits with "special case, waiting for episodes.txt".** Its title cards are numbered differently from your
  Plex library; one line in `episodes.txt` fixes it. See [Special cases](Special-cases-episodestxt#special-cases-episodestxt), which has
  [worked examples](Special-cases-episodestxt#worked-examples) for the usual situations.
- **Your own artwork must never be replaced:** add it to [`protected.txt`](Protecting-your-own-artwork#protecting-your-own-artwork).

No Docker? The same script runs with plain Python on Linux, macOS and [Windows](Install#windows).
