FROM alpine:latest AS clone
ARG VERSION=v1.0.3
RUN apk add --no-cache git

RUN git clone --branch "${VERSION}" https://github.com/philiptn/mkv-auto /mkv-auto/
WORKDIR /mkv-auto
RUN git submodule update --init --recursive

FROM ubuntu:22.04

COPY --from=clone /mkv-auto /mkv-auto/
COPY config.ini /mkv-auto/user.ini
WORKDIR /mkv-auto
RUN ./prerequisites.sh && mkdir -p /mkv-auto/files

ENTRYPOINT ["/mkv-auto/entrypoint.sh"]
