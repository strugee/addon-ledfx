ARG BUILD_FROM=ghcr.io/hassio-addons/base:21.1.1
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# Copy Python requirements file
COPY requirements.txt /tmp/

# Setup base
# hadolint ignore=DL3042
RUN \
    apk add --no-cache --virtual .build-dependencies \
        build-base=0.5-r4 \
        cython=3.2.4-r2 \
        git=2.54.1-r0 \
        python3-dev=3.14.11-r0 \
        zlib-dev=1.4-r0 \
        linux-headers=7.0.0-r1 \
    && apk add --no-cache \
        alsa-plugins-pulse=1.2.12-r2 \
        ffmpeg-libs=8.1.4-r0 \
        nginx=1.30.9-r0 \
        portaudio-dev=19.7.0-r3 \
        pulseaudio-alsa=17.0-r7 \
        pulseaudio=17.0-r7 \
        py3-packaging=26.2-r0 \
        py3-pip=26.1.2-r1 \
        python3=3.14.11-r0 \
    \
    && pip3 install --break-system-packages -r /tmp/requirements.txt \
    \
    && apk del --no-cache --purge .build-dependencies \
    && rm -fr \
        /etc/nginx \
        /root/.cache \
        /tmp/*

# Copy root filesystem
COPY rootfs /

# Build arguments
ARG BUILD_ARCH
ARG BUILD_DATE
ARG BUILD_DESCRIPTION
ARG BUILD_NAME
ARG BUILD_REF
ARG BUILD_REPOSITORY
ARG BUILD_VERSION

# Labels
LABEL \
    io.hass.name="${BUILD_NAME}" \
    io.hass.description="${BUILD_DESCRIPTION}" \
    io.hass.arch="${BUILD_ARCH}" \
    io.hass.type="addon" \
    io.hass.version=${BUILD_VERSION} \
    maintainer="Paul Sinclair <hello@addons.community>" \
    org.opencontainers.image.title="${BUILD_NAME}" \
    org.opencontainers.image.description="${BUILD_DESCRIPTION}" \
    org.opencontainers.image.vendor="Home Assistant Community Add-ons" \
    org.opencontainers.image.authors="Paul Sinclair <hello@addons.community>" \
    org.opencontainers.image.licenses="MIT" \
    org.opencontainers.image.url="https://addons.community" \
    org.opencontainers.image.source="https://github.com/${BUILD_REPOSITORY}" \
    org.opencontainers.image.documentation="https://github.com/${BUILD_REPOSITORY}/blob/main/README.md" \
    org.opencontainers.image.created=${BUILD_DATE} \
    org.opencontainers.image.revision=${BUILD_REF} \
    org.opencontainers.image.version=${BUILD_VERSION}
