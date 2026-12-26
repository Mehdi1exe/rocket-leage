# TURBO ARENA

Rocket-League-inspired browser car soccer game. The homepage assembles the compressed standalone game package from `.deploy/part*.txt`, then starts its embedded WebGL engine.

## Features
- Six selectable cars, 2-vs-2 bot matches, and free training.
- Live room browser backed by Supabase Realtime Presence.
- Quick Match, create-room, filter, and join-by-code flows.
- Supabase Broadcast for realtime driving inputs and match snapshots.
- Desktop and touch controls.

## Run locally
Use a local web server (do not double-click the ES-module source):
- Windows: double-click `Start_Game.bat` in the downloadable source archive.
- Or run `python -m http.server 8000` in the project directory and open `http://localhost:8000`.

## Online
The client uses a public Supabase publishable key only. It never uses a service-role key. Public Realtime channels must be available on the Supabase project. Lobby Presence advertises open rooms; Broadcast is used for match traffic. The current prototype uses host-simulated game state and is not an authoritative anti-cheat server.

## GitHub Pages
The workflow in `.github/workflows/pages.yml` deploys the root loader to Pages after pushes to `main`. In the repository's Settings → Pages, select **GitHub Actions** as the build and deployment source if Pages has not been enabled yet.

## Tests
Run `npm test` in the source project. Tests cover engine helpers and open-room filtering/deduplication.


## Arena update v1.2

The expanded 59 × 108 pitch (+26% width, +32% length), matching stadium layout, gameplay bounds, bot navigation, goal detection and camera framing are documented in [ARENA_V1.2.md](./ARENA_V1.2.md). The source patch is stored in this repository as `ARENA_V1.2.patch.gz.b64`; decode it with the commands in that file.


To decode and apply the compressed patch from the repository root:

```sh
base64 -d ARENA_V1.2.patch.gz.b64 | gunzip > ARENA_V1.2.patch
git apply ARENA_V1.2.patch
```
