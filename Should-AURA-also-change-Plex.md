AURA applies the images in Plex as soon as you save them, as well as writing them to the staging folder. With this
script that's harmless: Kometa applies the same image from your assets on its next run, so you see the new artwork
straight away and it stays.

If you'd rather have only Kometa change your artwork (for example because Kometa adds overlays), give AURA a Plex
token that can read your libraries but not change them: a separate Plex account that your libraries are shared with.
AURA then saves the images but its changes in Plex fail (it reports them as failed and retries them), and Kometa
applies them at its next run.

**AURA 1.1.0 and later** can save images without applying them in Plex (an "apply images" preference, stored as `ApplyImages`): turn applying off and AURA only saves, so you no longer need the separate account. Its log then says "images saved only".
