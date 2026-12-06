# Node + Redis Visit Counter (Docker)

A minimal two-container setup: an Express server that counts page visits and stores the counter in Redis. Both services are started with Docker Compose. It is a hands-on example of multi-container networking (the Node app reaches Redis by its service name, `redis-server`).

## Features

- Express server on port `8081` with a single `/` route.
- Each request reads the `visits` key from Redis, returns `Number of visits is N` and increments the counter.
- The counter is reset to `0` when the Node app starts.
- Docker Compose starts the official `redis` image and the Node app, and maps host port `4001` to the app.

## Tech stack

- Node.js, Express
- Redis (`redis` npm client v2)
- Docker, Docker Compose

## Getting started

```bash
docker compose up --build
# or, with the older standalone binary:
sudo docker-compose up
```

Open <http://localhost:4001> and refresh the page to see the counter go up.

## Project structure

```
.
├── index.js             # Express app and Redis client
├── package.json
├── Dockerfile           # node:alpine image for the app
└── docker-compose.yml   # redis-server + node-app services
```

## License

See [LICENSE](LICENSE).
