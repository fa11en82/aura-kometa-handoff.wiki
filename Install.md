## Docker (recommended)

Stable releases come from the [MediUX team's repository](https://github.com/mediux-team/aura-kometa-handoff).
New versions are built and tested in the [development repository](https://github.com/fa11en82/aura-kometa-handoff)
first and move to MediUX's once they're known good, with the same version number and code.

| | Image |
|---|---|
| **Stable** (recommended) | `ghcr.io/mediux-team/aura-kometa-handoff`, or on Docker Hub `fa11en82/aura-kometa-handoff` (same as `docker.io/fa11en82/aura-kometa-handoff`) |
| Development | `ghcr.io/fa11en82/aura-kometa-handoff` |

The two stable images are the same image, with the same tags and digest. Every stable version was a development
version first, so the development image also carries each stable version's tag, plus newer ones still being tested;
`latest` there is the newest development build.

Docker Hub is the one NAS apps such as Synology Container Manager, Unraid's Apps tab or Portainer search. It limits
anonymous pulls per IP address, which a container that updates daily won't reach. GHCR has no such limit for public
images.

```yaml
services:
  aura-kometa-handoff:
    image: ghcr.io/mediux-team/aura-kometa-handoff:latest   # or Docker Hub: fa11en82/aura-kometa-handoff:latest
    container_name: aura-kometa-handoff
    restart: unless-stopped
    user: "1000:1000"                         # the owner of your Kometa asset folder (ls -ln)
    environment:
      - TZ=Etc/UTC                            # your time zone, for the log
      - INTERVAL=15m                          # how often it runs
    volumes:
      - /srv/aura/staging:/aura-staging         # AURA's "Save images locally" folder
      - /srv/kometa/config:/kometa              # Kometa's config folder: config.yml and assets/
      - /srv/aura-kometa-handoff:/data          # its own files (state, protected.txt, replaced/, settings)
```
Use your own folders on the left. With Kometa's usual layout (`config.yml` and `assets/` in its config folder) that's
all the setup it needs; [step 1](Setup#1-set-up-aura-to-save-images) sets up AURA. A fuller example with the optional
settings is in [docker-compose.example.yml](https://github.com/fa11en82/aura-kometa-handoff/blob/main/docker-compose.example.yml). Logs: `docker logs aura-kometa-handoff`.
The container is marked unhealthy if no run has finished for two intervals. Images: `linux/amd64` and `linux/arm64`;
tags `latest`, `1.8`, `1.8.0` on both registries.

## Without Docker

| What | Link |
|---|---|
| **Everything in one ZIP** (script, settings example, Windows launcher, this README) | [aura-kometa-handoff.zip](https://github.com/mediux-team/aura-kometa-handoff/releases/latest/download/aura-kometa-handoff.zip) |
| **Just the script** | [aura-kometa-handoff.py](https://github.com/mediux-team/aura-kometa-handoff/raw/main/aura-kometa-handoff.py), right-click → *Save link as* |

Python 3.8 or newer, nothing else to install. For example into Kometa's config folder, to run it inside Kometa's
container (which already has Python):
```
cd /path/to/kometa/config
curl -fsSL -o aura-kometa-handoff.zip https://github.com/mediux-team/aura-kometa-handoff/releases/latest/download/aura-kometa-handoff.zip
unzip aura-kometa-handoff.zip                 # makes an aura-handoff/ folder
cp aura-handoff/aura-handoff.ini.example aura-handoff/aura-handoff.ini
```
To update, download it again: your `aura-handoff.ini`, `protected.txt` and state aren't in the ZIP, so they're kept.
Each [release](https://github.com/mediux-team/aura-kometa-handoff/releases) has the ZIP and its changes.

## Windows

The script runs on Windows too (Plex, AURA and Kometa can be anywhere it can reach).
- **Docker Desktop:** use the [Docker setup](#docker-recommended) with Windows folders on the left, e.g.
  `C:/AURA/staging:/aura-staging` and `C:/Kometa/config:/kometa`. Leave out the `user:` line.
- **Without Docker:**
  1. Install Python 3 from [python.org](https://www.python.org/downloads/windows/) (it installs the `py` launcher).
  2. Unzip [aura-kometa-handoff.zip](https://github.com/mediux-team/aura-kometa-handoff/releases/latest/download/aura-kometa-handoff.zip),
     for example to `C:\AURA\aura-handoff`.
  3. Copy `aura-handoff.ini.example` to `aura-handoff.ini` and set your folders, for example:
     ```ini
     [paths]
     staging = C:\AURA\staging
     assets = C:\Kometa\config\assets
     kometa_config = C:\Kometa\config\config.yml
     ```
     If AURA runs in Docker Desktop, `staging` is the Windows folder you mapped to AURA's save path.
  4. Test it in a Command Prompt in that folder: `aura-handoff.bat --check`, then `aura-handoff.bat --dry-run`.
  5. Run it every 15 minutes with Task Scheduler. In a Command Prompt:
     ```
     schtasks /Create /TN "AURA hand-off" /SC MINUTE /MO 15 /TR "\"C:\AURA\aura-handoff\aura-handoff.bat\""
     ```
     `aura-handoff.bat` without arguments runs it once and adds the output to `aura-handoff.log` next to it. To stop
     the window flashing up, open the task in Task Scheduler and choose *Run whether user is logged on or not*.
     Or leave a window open with `py -3 aura-kometa-handoff.py --loop`.
