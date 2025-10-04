FROM debian:latest
WORKDIR /nginx_fastcgi_server
RUN apt update  \
    && apt install -y nginx  \
    && apt install -y gcc  \
    && apt install -y libfcgi-dev  \
    && apt install -y spawn-fcgi  \
    && rm -rf /var/lib/apt/lists
COPY server/miniserver.c .
COPY nginx/nginx.conf ../etc/nginx/nginx.conf
RUN adduser --disabled-password base_user  \
    && chown -R base_user:base_user /etc/nginx/  \
    && chown -R base_user:base_user /nginx_fastcgi_server \
    && chown -R base_user:base_user /var/log/nginx/ \
    && chown -R base_user:base_user /var/lib/nginx/ \
    && chown -R base_user:base_user /run/
USER base_user
CMD gcc -o fcgi miniserver.c -lfcgi && spawn-fcgi -p 8080 fcgi && nginx -g 'daemon off;'