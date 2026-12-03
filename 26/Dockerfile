FROM cimg/node:26.14.0@sha256:6d029ba350c8d1d7087c341406f42c1955db9858d582c2c080e5fc1fa5fa68e4

RUN sudo apt-get update && \
    sudo apt-get -y install gettext-base && \
    sudo rm -rf /var/lib/apt/lists/*

# Install kiota (default version; consumers can override by installing a different version in their CI step)
# renovate: datasource=github-releases depName=microsoft/kiota
ENV KIOTA_VERSION=v1.34.1
# --retry-all-errors: GitHub can answer a release download with a non-standard 618 (jwt:expired),
# which plain --retry does not retry. Each retry starts again from github.com and gets a fresh link.
RUN curl -fsSL --retry 5 --retry-all-errors --retry-delay 2 https://github.com/microsoft/kiota/releases/download/${KIOTA_VERSION}/linux-x64.zip -o kiota.zip && \
    sudo unzip -o kiota.zip -d /usr/local/bin && \
    sudo chmod +x /usr/local/bin/kiota && \
    rm -f kiota.zip

# pnpm ships preinstalled on this base image — Node.js 26 dropped Corepack, so it can no longer be enabled here
RUN pnpm config set store-dir .pnpm-store

# Bun — run TypeScript in CI without a separate compile step (optional for consumers).
# renovate: datasource=github-releases depName=oven-sh/bun
ENV BUN_VERSION=1.4.4
ENV BUN_INSTALL=/usr/local/bun
ENV PATH="${BUN_INSTALL}/bin:${PATH}"
RUN sudo mkdir -p "${BUN_INSTALL}" && sudo chown circleci:circleci "${BUN_INSTALL}" && \
    curl -fsSL https://bun.sh/install | bash -s "bun-v${BUN_VERSION}" && \
    bun --version
