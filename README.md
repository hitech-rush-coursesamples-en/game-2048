# 2048 with a high-score table

The 2048 puzzle in the browser with a shared high-score table: play with your colleagues during the lunch break and find out who scores the most. Arrow keys or a swipe move the tiles, and equal numbers add up. After a game, enter your name, and your result goes into the table.

The project has three parts:

- `web` — the game page, served by the nginx web server;
- `scores` — the high-score server on Node.js: it accepts the score after a game and returns the best ones;
- `redis` — the Redis high-score storage; only `scores` talks to it.

## Running with Docker

### Requirements

- Docker Desktop (on Linux, Docker Engine with Docker Compose);
- 1 GB of free memory.

### Running

Run `docker compose up` in the project folder and open http://localhost:8080 in your browser

To keep the terminal free, run the project in the background: `docker compose up -d`.

### Stopping

To stop the project and remove its containers, run `docker compose down` in the project folder.

High scores are stored inside the `redis` container. After you stop the project with the Stop button in Docker Desktop or with `docker compose stop`, the table stays until the next run; after `docker compose down`, it starts over.

## Running without Docker

1. Install Node.js 24 or newer.
2. Install Redis 8 and run it on port 6379.
3. Create the high-score server settings file: copy `scores/.env.example` to `scores/.env` and change the Redis address in it if Redis isn't on this computer.
4. Start the high-score server: in the `scores` folder, run `node --env-file=.env server.js`. It replies with the line `Scores server listening on port 3000`.
5. Serve the `web/html` folder with any web server on port 8080, for example nginx with the settings from `web/default.conf`.
6. Open http://localhost:8080 in your browser

## How it works

The game page talks to the high-score server on the same computer, on port 3000, so `scores` has its port open to the outside and `redis` doesn't. The high-score server finds the storage by the name `redis`: that's what the part is called in `compose.yaml`.

High-score server endpoints:

- `GET /scores` — the ten best results, for example `[{"name":"Anna","score":2048}]`;
- `POST /scores` with the body `{"name":"Anna","score":2048}` — save a result; each player keeps only their best one in the table.

The `jrgames/2048-web` and `jrgames/2048-scores` images are built from the `web` and `scores` folders.

## License

MIT, see the `LICENSE` file.
