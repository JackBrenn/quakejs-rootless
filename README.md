# QuakeJS Rootless

Multiplayer Quake III Arena in the browser, served from one rootless container.
A fork of [treyyoder/quakejs-docker](https://github.com/treyyoder/quakejs-docker).

- [ioquake3](https://ioquake3.org) built from source: the browser client as
  WebAssembly, the game server as a native Linux program
- Debian 13 Docker Hardened Image, Node.js 24 LTS and nginx-light
- Runs as a non-root user
- One port (8080) serves the web client, the game data and the WebSocket game traffic

## Run

Images are published to GHCR and can be pulled anonymously:

```bash
podman run -d --name quakejs -p 8080:8080 ghcr.io/jackbrenn/quakejs-rootless:latest
```

Then open <http://localhost:8080>. `docker run` takes the same arguments, and
`docker compose up -d` uses this repository's [`docker-compose.yml`](docker-compose.yml).

Players need a browser with WebGL 2; it is tested in Firefox and in
Chromium-based browsers. The first visit downloads about 95 MB of game data,
which the browser keeps for later visits, along with the player's settings.

## Kubernetes (Helm)

Each release publishes the chart in `.helm/` as an OCI artifact, with the image
pinned by digest:

```bash
helm install quake oci://ghcr.io/jackbrenn/quakejs-rootless/helm/quake \
  --namespace quakejs --create-namespace
```

The main values (see [`.helm/values.yaml`](.helm/values.yaml) for the rest):

```yaml
ingress:
  enabled: true
  className: ""
  hosts:
    - host: quake.example.com
  tls: []            # e.g. [{secretName: quake-tls, hosts: [quake.example.com]}]

quake:
  serverConfig: ""   # set to replace the image's server.cfg
```

The pod runs with a read-only root filesystem; the game server unpacks its
game data into an `emptyDir` when it starts.

## Configuration

- **`server.cfg`**: the server settings. Edit it and rebuild, or mount your own
  over `/etc/quakejs/server.cfg`.
- **Port 8080** is the only port, so it is all a TLS reverse proxy needs. The
  game's WebSocket connections use the path `/ws`. The game server sees every
  connection at a loopback address of its own, so its bans by address do
  nothing, and a single client can take all 256 connections: ban and limit
  connections per client at the proxy.
- **Maps**: a `.pk3` in `include/assets/baseq3/` named after the map it
  holds, such as `q3wctf1.pk3`, is fetched by players only when the server
  plays that map. A change to such a map sends it from the game server, which
  needs `sv_allowDownload 1` as in the image's `server.cfg`.

## Upgrading from v2

v3 replaces the QuakeJS engine with ioquake3 built from source. For an
existing deployment:

- **CPMA mode is gone.** Remove `FS_GAME` (the container stops if it is set to
  anything but `baseq3`) and the Helm value `quake.fsGame`.
- **The WebSocket path is `/ws`**, not `/`. A reverse proxy that upgrades
  connections only on `/` needs adjusting.
- **`server.cfg` belongs at `/etc/quakejs/server.cfg`.** One mounted at
  `/quakejs/base/baseq3/server.cfg` now stops the container.
- **Game data file names** in `include/assets/` lost their checksum prefixes,
  and `manifest.json` is gone.
- **Console commands in the page's address** (`?name%20Player`) are no longer
  run.

## Build

Pulling the hardened base images needs a dhi.io login (free with a Docker Hub
account). The commands are the same with `docker`. The build compiles ioquake3
from the commit pinned at the top of the [`Dockerfile`](Dockerfile); to move to
a newer one, change that commit and its checksum.

```bash
podman login dhi.io
podman build -t quakejs-rootless .
```

The page that asks players to accept the licence shows the image's version:
the release number in a published image, and `dev` in your own build unless
you pass one with `--build-arg VERSION=…`.

`test/smoke.sh` builds the image, runs it and checks that it serves the game.

## Licensing

The project as distributed, images included, is a combined work under the GNU
GPL, version 2 or later ([`COPYING`](COPYING)). The packaging in this
repository is also available under MIT; [`LICENSE.MIT`](LICENSE.MIT) lists the
files it covers. The engine in the image is ioquake3, compiled from the commit
pinned in the [`Dockerfile`](Dockerfile) with the four small changes made
there: that commit of [ioquake/ioq3](https://github.com/ioquake/ioq3), with
those changes, is its corresponding source. Every image carries that source
archive and the `Dockerfile`, and serves them under `/source/`.

The game data in `include/assets/` is not free software and not under the GPL:
the Quake III Arena demo, under id Software's demo licence (non-commercial
redistribution only, and running this container means accepting it); the 1.32b
point release; and third-party maps under their authors' terms. Do not
add retail `.pk3` files to an image you publish.

## Credits

- The [ioquake3](https://github.com/ioquake/ioq3) project: the engine, including its web port
- [@treyyoder](https://github.com/treyyoder): [quakejs-docker](https://github.com/treyyoder/quakejs-docker), which this project started from
- [@jonasbg](https://github.com/jonasbg): Helm chart and OCI publishing

Versions before v3 were built on [QuakeJS](https://github.com/inolen/quakejs)
by [@inolen](https://github.com/inolen), its
[fork](https://github.com/nerosketch/quakejs) by
[@nerosketch](https://github.com/nerosketch) with local server support, and
single-port nginx WebSocket routing by [@mescanne](https://github.com/mescanne).
