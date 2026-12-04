# High-score server of the 2048 game (image jrgames/2048-scores)
ARG NODE_IMAGE=node:26-alpine
FROM ${NODE_IMAGE}

LABEL org.opencontainers.image.title="2048 scores" \
      org.opencontainers.image.description="High-score server of the 2048 game: HTTP on port 3000, high scores are kept in Redis (redis:6379)" \
      org.opencontainers.image.licenses="MIT"

WORKDIR /app
# no dependencies — npm install isn't needed
COPY package.json server.js ./

# the Redis address is set in the image: in the project's compose.yaml, the Redis part is called redis
ENV PORT=3000 \
    REDIS_HOST=redis \
    REDIS_PORT=6379

EXPOSE 3000
USER node

# without the base image's docker-entrypoint.sh: the container's program is node itself,
# in docker ps the COMMAND column is "node server.js"
ENTRYPOINT []
CMD ["node", "server.js"]
