# Installation

[Docker](#docker) is the recommended way to run ARI. This currently only works for systems with NVIDIA GPUs.

> Other GPU support for the Docker container is planned, but you can track the feature requests here: [AMD GPUs](https://github.com/ari-labz/A.R.I/issues/236), [Intel GPUs](https://github.com/ari-labz/A.R.I/issues/237).

If you are running ARI on a Mac, you will need to run the [native app](#native-app) instead. This is because Apple does not allow the Metal GPU to be accessed through Docker.

> **Note:** the native app works on all systems, but Docker is recommended for headless machines.

---

## Docker

Everything is in one container: the web interface, the model software, and the rest of what ARI needs. Everything ARI keeps lives in one folder (`/data`), so updating or replacing the container loses nothing.

You need Docker with the [NVIDIA Container Toolkit](https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/latest/install-guide.html) installed.

> The NVIDIA DGX Spark comes with this pre-installed, and the compose file below runs first time without issue.

### Compose

Save this as `docker-compose.yml`:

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
    volumes:
      - /ARI/Data:/data
      - /ARI/Projects:/projects
    deploy:
      resources:
        reservations:
          devices:
            - driver: nvidia
              count: all
              capabilities: [gpu]
    ulimits:
      memlock: -1
    stop_grace_period: 45s
    healthcheck:
      test: ["CMD-SHELL", "curl -fsS http://127.0.0.1:5074/api/theme >/dev/null || exit 1"]
      interval: 30s
      timeout: 5s
      start_period: 90s
      retries: 3
```

- `/ARI/Data` is where ARI keeps everything: settings, memory, models and logs.
- `/ARI/Projects` is where projects on the server live. ARI can work on files in there.
- Create both folders on your machine first, or change the paths to wherever you want them.
- Set `TZ` to your time zone if you like, for example `Europe/London`.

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

To update ARI, run `docker compose pull && docker compose up -d`.

---

## Native app

The ARI **Installer** is a small app that installs and updates ARI for you.

1. Download the Installer for your system from the [releases page](https://github.com/ari-labz/Installer/releases).
2. Open it, choose **Server**, and start it.
3. A window called the Console opens and shows what ARI is doing. Closing it stops ARI.

On a Mac, models run on your GPU through Metal. On Windows and Linux, models run through Vulkan, which works with both NVIDIA and AMD GPUs. This also makes the native app the route for AMD GPUs until Docker supports them.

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
