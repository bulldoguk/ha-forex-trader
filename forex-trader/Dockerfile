# Built by HA's BuildKit actions (.github/workflows/build-app.yaml), which pass
# BUILD_ARCH (amd64 or aarch64) and BUILD_VERSION. The per-arch base is the same
# one the retired build.yaml named; there is no multi-arch tag for 3.11-alpine3.17.
ARG BUILD_ARCH=amd64
ARG BUILD_FROM=ghcr.io/home-assistant/${BUILD_ARCH}-base-python:3.11-alpine3.17
FROM ${BUILD_FROM}

WORKDIR /app

# Install dependencies
COPY requirements.txt .
RUN pip3 install --no-cache-dir -r requirements.txt

# Copy source code — ARG forces cache invalidation on version bump
ARG BUILD_VERSION=unknown
COPY backtester/ ./backtester/
COPY trader/     ./trader/
COPY webapp.py   entrypoint.py ./

# Copy run script
COPY run.sh /run.sh
RUN chmod +x /run.sh

CMD ["/run.sh"]
