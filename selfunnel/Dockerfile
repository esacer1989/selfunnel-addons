ARG BUILD_FROM
FROM $BUILD_FROM
# Единый источник версии frp: манифест /opt/selfunnel/data/frp_manifest.json (scripts/frp_sync.py).
# SHA256 сверены фактическим скачиванием релиза 0.71.0 с github.com/fatedier/frp (2026-12-05).
ARG FRP_VERSION="0.71.0"
ARG FRP_SHA256_AMD64="84f27e39f11169f7adcef8e8b70c9329de17747b1f14dad9fb95eef5682ea716"
ARG FRP_SHA256_AARCH64="f33c293c275d8fc68c654b6fba8f10b2551d6463d09a9fc9cffb7227eae82266"
# TARGETARCH ставится HA addon-builder (buildkit); fallback — uname -m
ARG TARGETARCH

# Определяем архитектуру frp: TARGETARCH -> amd64/arm64, иначе uname -m
RUN ARCH=${TARGETARCH:-$(uname -m)} \
    && case "$ARCH" in amd64|x86_64) FRP_ARCH=amd64; SHA="$FRP_SHA256_AMD64";; \
       arm64|aarch64) FRP_ARCH="arm64"; SHA="$FRP_SHA256_AARCH64";; \
       *) echo "Unsupported architecture: $ARCH"; exit 1;; esac \
    && curl -fsSL -A "selfunnel-addon/1.1.1" "https://github.com/fatedier/frp/releases/download/v${FRP_VERSION}/frp_${FRP_VERSION}_linux_${FRP_ARCH}.tar.gz" \
        -o /tmp/frp.tar.gz \
    && echo "${SHA}  /tmp/frp.tar.gz" | sha256sum -c - \
    && tar -xzf /tmp/frp.tar.gz -C /tmp \
    && cp "/tmp/frp_${FRP_VERSION}_linux_${FRP_ARCH}/frpc" /usr/local/bin/frpc \
    && chmod +x /usr/local/bin/frpc \
    && rm -rf /tmp/frp*

COPY run.sh /
RUN chmod a+x /run.sh

CMD ["/run.sh"]
