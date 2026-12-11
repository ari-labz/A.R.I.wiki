# Installation

[Docker](#docker) is the recommended way to run ARI. It works with NVIDIA, AMD and Intel GPUs, or with no GPU at all.

If you are running ARI on a Mac, you will need to run the [native app](#native-app) instead. This is because Apple does not allow the Metal GPU to be accessed through Docker.

> **Note:** the native app works on all systems, but Docker is recommended for headless machines.

---

## Docker

Everything is in one container: the web interface, the model software, and the rest of what ARI needs. Everything ARI keeps lives in one folder (`/data`), so updating or replacing the container loses nothing.

There is one image for every machine. You only tell it which GPU to use, with one setting: `ARI_GPU`.

| Your GPU | `ARI_GPU` | What you need on the host |
|---|---|---|
| NVIDIA | `nvidia` (the default) | Docker with the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html). The NVIDIA DGX Spark comes with it. |
| AMD or Intel | `vulkan` | Docker and the GPU's normal Linux driver (built into most distributions). |
| None | `cpu` | Docker. Models run on the processor, which is much slower. |

> AMD and Intel support is new. If you run it, please tell us which card you used on [AMD GPUs](https://github.com/ari-labz/A.R.I/issues/236) or [Intel GPUs](https://github.com/ari-labz/A.R.I/issues/237).

### Compose

Save this as `docker-compose.yml`. Everything is the same on every machine except the **GPU** lines: keep the block for your GPU and delete the others.

```yaml
name: ari

services:
  ari:
    image: ghcr.io/ari-labz/ari:${ARI_TAG:-latest}
    container_name: ari
    restart: unless-stopped
    pull_policy: always
    ports:
      - "${ARI_PORT:-5074}:5074"
    environment:
      TZ: ${TZ:-UTC}
      PUID: ${PUID:-10001}
      PGID: ${PGID:-10001}
      ARI_GPU: nvidia          # nvidia, vulkan (AMD or Intel) or cpu
    volumes:
      - /ARI/Data:/data
      - /ARI/Projects:/projects

    # ── GPU: keep the block for your GPU, delete the others ──

    # NVIDIA
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]

    # AMD or Intel
    # devices:
    #   - /dev/dri:/dev/dri

    # No GPU: delete both blocks above and set ARI_GPU: cpu

    ulimits:
      memlock: -1
    stop_grace_period: 45s
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:5074/api/v1/health >/dev/null || exit 1"]
      interval: 30s
      timeout: 5s
      start_period: 90s
      retries: 3
```

- `/ARI/Data` is where ARI keeps everything: settings, memory, models and logs.
- `/ARI/Projects` is where projects on the server live. ARI can work on files in there.
- Create both folders on your machine first, or change the paths to wherever you want them.
- For an AMD or Intel GPU: set `ARI_GPU: vulkan`, delete the NVIDIA block and uncomment the two `devices` lines.
- Set `TZ` to your time zone if you like, for example `Europe/London`.

#### Or deploy straight from the repository

The repository has the same stack split in two: [`docker-compose.yml`](https://github.com/ari-labz/A.R.I/blob/main/docker-compose.yml) and [`hwaccel.yml`](https://github.com/ari-labz/A.R.I/blob/main/hwaccel.yml), which holds the GPU lines. With these you never edit the compose file: set `ARI_GPU` and it picks the right GPU lines itself.

- **Portainer:** Stacks → Add stack → **Repository**, enter `https://github.com/ari-labz/A.R.I`, compose path `docker-compose.yml`, and add `ARI_GPU` (for example `vulkan`) under Environment variables.
- **Command line:** download both files into one folder, put `ARI_GPU=vulkan` in a `.env` file next to them, and start it as below.

Portainer's web editor can't see `hwaccel.yml`, so if you paste instead, use the single file above.

Then start it and watch the log:

```bash
docker compose up -d
docker compose logs -f ari
```

On first run, a setup token will be printed to the log. Open the log and look for something like this:

```
═══════════════════════════════════════════════════════
  A·R·I first-time setup
  Open the web page and enter this Setup Token:

      XXXX-XXXX-XXXX

═══════════════════════════════════════════════════════
```

Then navigate to `http://<your-ip>:5074` to continue setup.

The first lines of the log say which GPU it is using, for example `GPU: vulkan`.

To update ARI, run `docker compose pull && docker compose up -d`.

---

## Native app

The ARI **Installer** is a small app that installs and updates ARI for you.

1. Download the Installer for your system from the [releases page](https://github.com/ari-labz/Installer/releases).
2. Open it, choose **Server**, and start it.
3. A window called the Console opens and shows what ARI is doing. Closing it stops ARI.

On a Mac, models run on your GPU through Metal. On Windows and Linux, models run through Vulkan, which works with NVIDIA, AMD and Intel GPUs.

The Installer isn't signed with a paid Apple or Windows certificate, so your system will warn you the first time you open it. This is expected.

- **macOS:** right-click the app, choose **Open**, then **Open** again.
- **Windows:** click **More info**, then **Run anyway**.
- **Linux:** the Installer is an AppImage. Mark it executable and run it.

---

## ARI Desktop

ARI Desktop gives a remote ARI access to the files on your own computer.

The machine ARI runs on is called the **remote**. Normally it can only see its own disk, which is a problem when your project lives somewhere else. If you've used Claude Code, you'll know the appeal of pointing an assistant at a folder and letting it work there. Desktop brings that to a remote setup.

For example, say your project is on a laptop and ARI runs on a server in another room. Install Desktop on the laptop and connect it to the remote. Create a project, give it the folder path on the laptop, and ARI can read and edit those files as though it were running locally.

Desktop runs on Windows, macOS and Linux. You only need it when ARI and your files are on different machines. Install it with the same Installer as the native app, and choose **Desktop** instead of **Server**. The first time you open it, add your remote by name and address (for example `http://my-server:5074`). It remembers the last server you used.
