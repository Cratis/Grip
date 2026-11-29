# The Cratis builder: the Cratis CLI with the tools its levels need, so the builder Studio runs in the cloud runs anywhere
# Docker does. Start it with `cratis build run --docker`, which mounts the project at /workspace and hands the builder's
# token to the CLI in the container over standard input. Published to Docker Hub as cratis/builder with every Grip release. Build it from the
# repository root; without CLI_VERSION it installs the latest released Cratis CLI:
#
#   docker build -f Docker/cratis/Dockerfile -t cratis/builder:latest .
ARG DOTNET_IMAGE=mcr.microsoft.com/dotnet/sdk:11.0
FROM ${DOTNET_IMAGE}

ARG CLI_VERSION=

# Git for the commits the builder makes; Node.js for the React frontend the Cratis target renders and for agents that run on it;
# a JDK and Maven for the Axon target. Docker is not needed inside the image.
RUN apt-get update \
    && apt-get install -y --no-install-recommends git ca-certificates curl openjdk-21-jdk-headless maven nodejs npm \
    && rm -rf /var/lib/apt/lists/*

ENV DOTNET_NOLOGO=1 \
    DOTNET_CLI_TELEMETRY_OPTOUT=1 \
    DOTNET_CLI_HOME=/tmp/dotnet \
    NUGET_PACKAGES=/tmp/nuget \
    PATH="${PATH}:/opt/cratis"

RUN dotnet tool install Cratis.Cli ${CLI_VERSION:+--version "${CLI_VERSION}"} --tool-path /opt/cratis

# The label tells `cratis build run --docker` that the CLI in this image reads the builder token from standard input
# (CRATIS_BUILDER_HANDOFF=stdin-v1), so the token does not have to be in the container's environment. Cratis CLI
# 3.155.2 is the first release with the handoff, so the build fails on an older one rather than label an image that
# cannot receive the token. Images built FROM this one inherit the label.
RUN version="$(cratis --version | grep -oE '^[0-9]+\.[0-9]+\.[0-9]+')" \
    && if ! dpkg --compare-versions "${version:-0}" ge 3.155.2; then \
        echo "Cratis CLI '${version}' cannot receive the builder token over standard input; 3.155.2 or later is required." >&2; \
        exit 1; \
    fi
LABEL io.cratis.builder.handoff="stdin-v1"

WORKDIR /workspace
ENTRYPOINT ["cratis"]
CMD ["build", "run", "--project", "/workspace"]
