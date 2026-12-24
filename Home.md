`aura-kometa-handoff.py` lets you pick artwork in [AURA](https://github.com/mediux-team/aura) (MediUX posters,
backgrounds, season posters and title cards) and keep it in **Kometa's asset folders**, so Kometa applies it and
keeps applying it. It works with any Kometa setup that uses assets. It runs as its own small Docker container
(`ghcr.io/mediux-team/aura-kometa-handoff`), or as a plain Python script.

- [Install](Install#install): [Docker](Install#docker-recommended), [without Docker](Install#without-docker), [Windows](Install#windows)
- [Quick start](Quick-start#quick-start)
- [How and why it was developed](How-and-why-it-was-developed#how-and-why-it-was-developed)
- [How it works](How-it-works#how-it-works)
- [What you need](What-you-need#what-you-need)
- [Setup](Setup#setup): [1. AURA](Setup#1-set-up-aura-to-save-images), [2. the folders](Setup#2-the-folders),
  [3. settings](Setup#3-settings), [4. test](Setup#4-test-it), [5. schedule](Setup#5-how-often-it-runs)
- [Commands](Commands#commands): [options](Commands#options), [one-off use](Commands#one-off-use), [scheduled use](Commands#scheduled-use),
  [environment variables](Commands#environment-variables), [everyday tasks](Commands#everyday-tasks)
- [Special cases: episodes.txt](Special-cases-episodestxt#special-cases-episodestxt): [the message](Special-cases-episodestxt#what-the-message-looks-like),
  [step by step](Special-cases-episodestxt#deciding-what-to-write-step-by-step), [the line](Special-cases-episodestxt#the-line-part-by-part),
  [worked examples](Special-cases-episodestxt#worked-examples), [images AURA skips](Special-cases-episodestxt#images-aura-skips)
- [Collections (new in AURA 1.1.0)](Collections-new-in-AURA-110#collections-new-in-aura-110): [waiting for a collection](Collections-new-in-AURA-110#waiting-for-a-collection),
  [collections AURA creates](Collections-new-in-AURA-110#collections-aura-creates)
- [Leftovers from an older set](Leftovers-from-an-older-set#leftovers-from-an-older-set): [leftovers in Plex](Leftovers-from-an-older-set#leftovers-in-plex)
- [Protecting your own artwork](Protecting-your-own-artwork#protecting-your-own-artwork)
- [Should AURA also change Plex?](Should-AURA-also-change-Plex#should-aura-also-change-plex)
- [Files it keeps](Files-it-keeps#files-it-keeps)
- [Troubleshooting](Troubleshooting#troubleshooting)
- [Questions and feedback](Questions-and-feedback#questions-and-feedback)
