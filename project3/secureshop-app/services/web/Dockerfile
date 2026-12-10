FROM nginx:stable-alpine-slim@sha256:15f5fb02d6a2d69445635ec1c4caeb155bd536375b1fd23e7fd81cb472df081b
# Alpine fixes newer than the base image. Only these packages: a blanket upgrade
# could replace nginx.org's nginx with Alpine's own build.
RUN apk upgrade --no-cache busybox busybox-binsh ssl_client
# Run as non-root: drop the user directive, keep the pid and temp files in /tmp,
# and let uid 101 render the config template at startup.
RUN sed -i \
      -e '/^user /d' \
      -e 's#^pid .*#pid /tmp/nginx.pid;#' \
      -e '/^http {/a \    client_body_temp_path /tmp/client_temp;\n    proxy_temp_path /tmp/proxy_temp;\n    fastcgi_temp_path /tmp/fastcgi_temp;\n    uwsgi_temp_path /tmp/uwsgi_temp;\n    scgi_temp_path /tmp/scgi_temp;' \
      /etc/nginx/nginx.conf \
 && chown -R 101:0 /etc/nginx/conf.d /var/cache/nginx
COPY default.conf.template /etc/nginx/templates/default.conf.template
COPY index.html app.js /usr/share/nginx/html/
ENV API_UPSTREAM=http://api:8080
USER 101
EXPOSE 8080
