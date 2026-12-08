# dart-master

![CI](https://github.com/AimrayX/dart-master/actions/workflows/ci.yml/badge.svg)

Automatic dart scoring for a home board. Cameras detect each dart, the game is scored and stored per player, and a tablet next to the board shows live scores, stats and rankings. Everything runs on a Raspberry Pi with Docker Compose.

> **Status:** early development. Expect breaking changes.

## How it works

```mermaid
flowchart LR
    A["Autodarts (detection)"] --> B["bridge"]
    F["Fake board (SVG)"] --> D
    B -->|"POST /api/throws"| D["backend<br/>Django + django-ninja"]
    D <--> C[("dartcore<br/>C++")]
    D -->|WebSocket| P["proxy<br/>Caddy + Vue app"]
    P --> T["Tablet"]
```

- **bridge** reads detected throws from the local Autodarts Board Manager and converts them into one internal `Throw` format.
- **backend** runs the game rules (501, …), stores players, games and every throw (including coordinates), and pushes live updates over WebSockets.
- **dartcore** is a standalone C++ library, exposed to Python with nanobind. It handles board geometry, checkout suggestions, and later per-player skill estimation and optimal aiming.
- **frontend** is a Vue 3 app for the scoreboard, players and rankings. It also has a clickable dartboard for playing without cameras.

## Repository layout

```
backend/    Django project (players, games, API, realtime)
dartcore/   C++ core + Python bindings + tests
bridge/     Vision adapters (autodarts, fake, replay)
frontend/   Vue 3 + Vite + Pinia
proxy/      Caddy config
```

## Getting started

Requirements: Docker with Compose v2.

```bash
git clone https://github.com/AimrayX/dart-master.git
cd dart-master
cp .env.example .env
docker compose -f compose.yaml -f compose.dev.yaml up --build
```

Then open http://localhost. No cameras are needed: use the clickable board to throw darts.

## Deploying on a Raspberry Pi

Images for `linux/arm64` are built by GitHub Actions on every `v*` tag and published to GHCR. On the Pi (64-bit OS, Pi 5 recommended):

```bash
cp .env.example .env              # set DARTS_VERSION, secrets, Board Manager address
docker compose pull
docker compose up -d
```

## Tech stack

C++20 · CMake · Catch2 · nanobind · Python · Django · django-ninja · Pydantic · Django Channels · Redis · SQLite · Vue 3 · Vite · Pinia · Caddy · Docker Compose · GitHub Actions

## Roadmap

- [ ] 501 rules engine + REST API
- [ ] dartcore: board geometry + checkouts
- [ ] Live scoreboard over WebSockets
- [ ] Deployment on the Pi
- [ ] Autodarts integration
- [ ] Player stats and ratings
- [ ] Per-player skill model and optimal aiming

## Disclaimer

This project is not affiliated with Autodarts. It reads from the local Board Manager API, which is unofficial and may change between versions.

## License

MIT, see [LICENSE](LICENSE).
