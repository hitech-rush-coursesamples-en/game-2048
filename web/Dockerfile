# 2048 game page (image jrgames/2048-web): nginx serves the game — HTML, styles, and script
ARG NGINX_IMAGE=nginx:1.29-alpine
FROM ${NGINX_IMAGE}

LABEL org.opencontainers.image.title="2048 web" \
      org.opencontainers.image.description="2048 game page with a high-score table (nginx, port 80); high scores are kept by the high-score server on port 3000 of the same computer" \
      org.opencontainers.image.licenses="MIT"

COPY nginx.conf /etc/nginx/nginx.conf
COPY default.conf /etc/nginx/conf.d/default.conf
COPY html/ /usr/share/nginx/html/

# port 80, command, and docker-entrypoint.sh come from nginx:alpine
