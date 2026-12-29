FROM eclipse-temurin:27-jdk

USER root

ARG HTTP_PROXY=""
ARG HTTPS_PROXY=""
ARG NO_PROXY=""

ENV HTTP_PROXY=${HTTP_PROXY} \
    HTTPS_PROXY=${HTTPS_PROXY} \
    NO_PROXY=${NO_PROXY}

COPY shared/ /usr/local/share/devcontainer/

COPY packages.txt /tmp/packages.txt

RUN apt-get update && \
    grep -vE '^[[:space:]]*(#|$)' /tmp/packages.txt | \
    tr -d '\r' | \
    xargs -r apt-get install -y --no-install-recommends && \
    rm -f /tmp/packages.txt && \
    rm -rf /var/lib/apt/lists/*

COPY certs/ /usr/local/share/ca-certificates/

RUN update-ca-certificates

RUN find /usr/local/share/ca-certificates -type f ! -name .gitkeep -exec sh -c '\
    for cert do \
        name=$(basename "$cert"); \
        alias=$(printf "%s" "$name" | tr "[:upper:]" "[:lower:]" | sed "s/[^a-z0-9_-]/_/g"); \
        path_hash=$(printf "%s" "$cert" | cksum | awk "{print \$1}"); \
        keytool -importcert -noprompt -trustcacerts -cacerts \
            -alias "custom-${alias}-${path_hash}" -file "$cert"; \
    done' sh {} +

RUN useradd -m -s /bin/bash vscode && \
    mkdir -p /workspace && \
    chown -R vscode:vscode /workspace

USER vscode

ENV JAVA_HOME=/opt/java/openjdk
ENV PATH="${JAVA_HOME}/bin:${PATH}"

WORKDIR /workspace