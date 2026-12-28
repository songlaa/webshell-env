# Webshell image based on code-server (https://github.com/coder/code-server)
FROM debian:bookworm-slim

# renovate: datasource=github-releases depName=coder/code-server
ARG CODE_SERVER_VERSION=v4.151.0
# renovate: datasource=github-releases depName=kubernetes/kubernetes
ARG KUBECTL_VERSION=v1.37.4
# renovate: datasource=github-releases depName=helm/helm
ARG HELM_VERSION=v4.3.3
# renovate: datasource=github-releases depName=kubernetes-sigs/kustomize extractVersion=^kustomize/(?<version>.*)$
ARG KUSTOMIZE_VERSION=v5.8.3
# renovate: datasource=github-releases depName=aquasecurity/trivy
ARG TRIVY_VERSION=v0.77.0
# renovate: datasource=github-releases depName=sigstore/cosign
ARG COSIGN_VERSION=v3.1.7
# renovate: datasource=github-releases depName=wagoodman/dive
ARG DIVE_VERSION=v0.13.1
# renovate: datasource=github-releases depName=hashicorp/terraform
ARG TERRAFORM_VERSION=v1.17.3
# renovate: datasource=github-releases depName=terraform-linters/tflint
ARG TFLINT_VERSION=v0.66.0
# renovate: datasource=github-releases depName=kubernetes-sigs/krew
ARG KREW_VERSION=v0.5.0
# renovate: datasource=github-releases depName=k8sgpt-ai/k8sgpt
ARG K8SGPT_VERSION=v0.4.41
# renovate: datasource=github-releases depName=gke-labs/kubectl-ai
ARG KUBECTL_AI_VERSION=v0.0.31

SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# OS packages, Docker CLI with buildx/compose plugins, code-server
RUN apt-get update && \
    apt-get install -y --no-install-recommends \
      bash bash-completion ca-certificates curl dnsutils figlet git gnupg grep jq less lsof \
      mariadb-client nano openssh-client p7zip procps tree unzip vim && \
    install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg && \
    echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
      > /etc/apt/sources.list.d/docker.list && \
    curl -fsSL -o /tmp/code-server.deb "https://github.com/coder/code-server/releases/download/${CODE_SERVER_VERSION}/code-server_${CODE_SERVER_VERSION#v}_amd64.deb" && \
    curl -fsSL -o /tmp/dive.deb "https://github.com/wagoodman/dive/releases/download/${DIVE_VERSION}/dive_${DIVE_VERSION#v}_linux_amd64.deb" && \
    apt-get update && \
    apt-get install -y --no-install-recommends docker-ce-cli docker-buildx-plugin docker-compose-plugin /tmp/code-server.deb /tmp/dive.deb && \
    ln -s /usr/libexec/docker/cli-plugins/docker-compose /usr/local/bin/docker-compose && \
    rm -rf /tmp/*.deb /var/lib/apt/lists/* /var/cache/apt/*

# CLI tools
RUN curl -fsSL -o /usr/local/bin/kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" && \
    curl -fsSL "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz" | tar -xz -C /usr/local/bin --strip-components=1 linux-amd64/helm && \
    curl -fsSL "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2F${KUSTOMIZE_VERSION}/kustomize_${KUSTOMIZE_VERSION}_linux_amd64.tar.gz" | tar -xz -C /usr/local/bin kustomize && \
    curl -fsSL "https://github.com/aquasecurity/trivy/releases/download/${TRIVY_VERSION}/trivy_${TRIVY_VERSION#v}_Linux-64bit.tar.gz" | tar -xz -C /usr/local/bin trivy && \
    curl -fsSL -o /usr/local/bin/cosign "https://github.com/sigstore/cosign/releases/download/${COSIGN_VERSION}/cosign-linux-amd64" && \
    curl -fsSL -o /tmp/terraform.zip "https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION#v}/terraform_${TERRAFORM_VERSION#v}_linux_amd64.zip" && \
    curl -fsSL -o /tmp/tflint.zip "https://github.com/terraform-linters/tflint/releases/download/${TFLINT_VERSION}/tflint_linux_amd64.zip" && \
    unzip -q -o /tmp/terraform.zip terraform -d /usr/local/bin && \
    unzip -q -o /tmp/tflint.zip tflint -d /usr/local/bin && \
    rm /tmp/*.zip && \
    curl -fsSL "https://github.com/k8sgpt-ai/k8sgpt/releases/download/${K8SGPT_VERSION}/k8sgpt_Linux_x86_64.tar.gz" | tar -xz -C /usr/local/bin k8sgpt && \
    curl -fsSL "https://github.com/gke-labs/kubectl-ai/releases/download/${KUBECTL_AI_VERSION}/kubectl-ai_Linux_x86_64.tar.gz" | tar -xz -C /usr/local/bin kubectl-ai && \
    chmod 755 /usr/local/bin/* && \
    kubectl completion bash > /usr/share/bash-completion/completions/kubectl && \
    helm completion bash > /usr/share/bash-completion/completions/helm

# User and workspace (/home/project is the persistent volume)
RUN adduser --system --group --home /home/songlaa --shell /bin/bash songlaa && \
    mkdir -p /home/project && \
    chown -R songlaa:songlaa /home/songlaa /home/project

ENV HOME=/home/songlaa \
    SHELL=/bin/bash
USER songlaa
WORKDIR /home/songlaa

COPY --chown=songlaa bashrc /home/songlaa/.bashrc
COPY --chown=songlaa profile /home/songlaa/.profile
COPY --chown=songlaa create_kubeconfig.sh /home/songlaa/create_kubeconfig.sh
COPY --chown=songlaa code-server/settings.json /home/songlaa/.local/share/code-server/User/settings.json

# kubectl plugins (krew) and code-server extensions from Open VSX
# (VS Code already includes JSON, shell, Dockerfile, Markdown and Python syntax support)
RUN curl -fsSL "https://github.com/kubernetes-sigs/krew/releases/download/${KREW_VERSION}/krew-linux_amd64.tar.gz" | tar -xz -C /tmp ./krew-linux_amd64 && \
    /tmp/krew-linux_amd64 install krew && rm /tmp/krew-linux_amd64 && \
    export PATH="${HOME}/.krew/bin:$PATH" && \
    kubectl krew install ctx ns cert-manager cilium get-all modify-secret tree view-secret neat && \
    for EXT in redhat.vscode-yaml hashicorp.terraform ms-azuretools.vscode-docker; do code-server --install-extension "$EXT"; done && \
    rm -rf "${HOME}/.cache"

EXPOSE 3000
WORKDIR /home/project

# Authentication is done by the ingress (basic auth); the port proxy is available at /proxy/<port>/
ENTRYPOINT ["code-server", "--bind-addr=0.0.0.0:3000", "--auth=none", "--disable-telemetry", "--disable-update-check", "--disable-workspace-trust", "--disable-getting-started-override"]
CMD ["/home/project"]
