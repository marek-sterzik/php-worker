FROM debian:trixie

ARG PHP_VERSION=8.6
ENV PHPVER="$PHP_VERSION"
ARG ADDITIONAL_PACKAGES=""
ENV ADDPKGS="$ADDITIONAL_PACKAGES"
ARG ADDITIONAL_PHP_PACKAGES=""
ENV ADDPHPPKGS="$ADDITIONAL_PHP_PACKAGES"

COPY mikenopa-docker-utils /tmp/mikenopa-docker-utils
COPY installer /tmp/installer
RUN /tmp/installer

COPY bin/ /usr/bin/
COPY php/ /etc/php/$PHPVER/
COPY nginx-config/ /etc/nginx/

EXPOSE 80
WORKDIR /app
CMD ["entrypoint.sh"]
