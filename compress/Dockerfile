FROM alpine:3.25.1@sha256:deacde40308b959536d03736c06b3d40e090189155a25fe244ec5c606cf9dc2e

HEALTHCHECK NONE

ENTRYPOINT []

ARG USER_NAME=default
ARG USER_HOME=/home/default
ARG USER_ID=1000
ARG USER_GECOS=Default

SHELL ["/bin/ash", "-euo", "pipefail", "-c"]

RUN apk upgrade --no-cache \
    && apk add --no-cache \
    7zip=26.06-r0 \
    bzip2=1.0.8-r6 \
    coreutils=9.11-r3 \
    curl=8.24.0-r0 \
    git=2.56.1-r0 \
    gzip=1.15-r0 \
    liblzf=3.6-r1 \
    lrzip=0.660-r0 \
    lz4=1.10.0-r1 \
    py3-pip=26.2.1-r1 \
    python3=3.14.11-r0 \
    tar=1.35-r5 \
    xz=5.8.5-r0 \
    zip=3.0-r13 \
    zstd=1.6.0-r1 \
    zutils=1.16-r0 \
    && apk cache --no-cache clean \
    && rm -rf /var/cache/apk/*

RUN adduser \
  --home "${USER_HOME}" \
  --uid "${USER_ID}" \
  --gecos "${USER_GECOS}" \
  --disabled-password \
  "${USER_NAME}"

USER "${USER_NAME}"

ENV HOME="${USER_HOME}"

WORKDIR "${HOME}"
