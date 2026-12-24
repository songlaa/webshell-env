# Webshell image based on code-server (https://github.com/coder/code-server)
FROM debian:bookworm-slim

RUN apt-get update && apt-get install -y --no-install-recommends curl ca-certificates gnupg && rm -rf /var/lib/apt/lists/*


# renovate: datasource=github-tags depName=argoproj/argo-cd
ARG ARGOCD_VERSION=v3.1.7
# renovate: datasource=github-tags depName=Azure/azure-cli
ARG AZURECLI_VERSION=2.51.0
# renovate: datasource=github-tags depName=docker/compose
ARG DOCKER_COMPOSE=v5.0.1
# renovate: datasource=github-tags depName=helm/helm
ARG HELM_VERSION=v3.19.0
# renovate: datasource=github-tags depName=kubernetes/kubernetes
ARG KUBECTL_VERSION=v1.34.1
# renovate: datasource=github-tags depName=hashicorp/terraform
ARG TERRAFORM_VERSION=v1.13.3
# renovate: datasource=github-releases depName=terraform-linters/tflint
ARG TFLINT_VERSION=v0.59.1
ARG KUSTOMIZE_VERSION=v5.3.0
# renovate: datasource=github-tags depName=kubernetes/minikube
ARG MINIKUBE_VERSION=v1.37.0
# renovate: datasource=github-tags depName=aquasecurity/trivy
ARG TRIVY_VERSION=v0.77.0
# renovate: datasource=github-tags depName=tektoncd/cli
ARG TEKTON_VERSION=v0.42.0
# renovate: datasource=github-tags depName=kubevirt/kubevirt
ARG VIRTCTL_VERSION=v1.6.1

# renovate: datasource=github-releases depName=coder/code-server
ARG CODE_SERVER_VERSION=v4.151.0

# User and workspace (/home/project is the persistent volume)
RUN adduser --system --group --home /home/songlaa --shell /bin/bash songlaa && \
    chmod g+rw /home && \
    mkdir -p /home/project && \
    chown -R songlaa:songlaa /home/songlaa /home/project

RUN apt-get update && \
    apt-get install -y git openssh-client bash nano dnsutils \
                       grep vim tree p7zip figlet curl bash-completion unzip ca-certificates gnupg jq mariadb-client lsof watch && \
    install -m 0755 -d /etc/apt/keyrings && \
    curl -fsSL https://download.docker.com/linux/debian/gpg | gpg --dearmor -o /etc/apt/keyrings/docker.gpg && \
    chmod a+r /etc/apt/keyrings/docker.gpg && \
    echo \
    "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
    "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
    tee /etc/apt/sources.list.d/docker.list > /dev/null && \
    apt-get update && \
    apt-get install -y docker-ce-cli && \
    DIVE_VERSION=$(curl -sL "https://api.github.com/repos/wagoodman/dive/releases/latest" | grep '"tag_name":' | sed -E 's/.*"v([^"]+)".*/\1/') && \
    curl -fOL "https://github.com/wagoodman/dive/releases/download/v${DIVE_VERSION}/dive_${DIVE_VERSION}_linux_amd64.deb" && \
    apt install ./dive_${DIVE_VERSION}_linux_amd64.deb && \
    rm dive_${DIVE_VERSION}_linux_amd64.deb && \
    apt-get autoremove -y && \
    apt-get autoclean -y && \
    apt-get clean

RUN curl -sL https://aka.ms/InstallAzureCLIDeb | bash && \
    # kubectl
    curl -#L -o kubectl "https://dl.k8s.io/release/${KUBECTL_VERSION}/bin/linux/amd64/kubectl" && \
    install -t /usr/local/bin kubectl && rm kubectl && \
    # helm
    curl -#L "https://get.helm.sh/helm-${HELM_VERSION}-linux-amd64.tar.gz" | tar -xvz --strip-components=1 linux-amd64/helm && \
    install -t /usr/local/bin helm && rm helm && \
    # docker-compose
    curl -L# -o docker-compose "https://github.com/docker/compose/releases/download/${DOCKER_COMPOSE}/docker-compose-Linux-x86_64" && \
    install -t /usr/local/bin docker-compose && rm docker-compose && \
    # Kustomize
    curl -#L "https://github.com/kubernetes-sigs/kustomize/releases/download/kustomize%2F${KUSTOMIZE_VERSION}/kustomize_${KUSTOMIZE_VERSION}_linux_amd64.tar.gz" | tar -xvz && \
    install -t /usr/local/bin kustomize && rm kustomize && \
    # Trivy
    curl -#L "https://github.com/aquasecurity/trivy/releases/download/${TRIVY_VERSION}/trivy_${TRIVY_VERSION#v}_Linux-64bit.tar.gz" | tar -xvz trivy && \
    install -t /usr/local/bin trivy && rm trivy && \
    # TFLint
    curl -#L -o tflint.zip "https://github.com/terraform-linters/tflint/releases/download/${TFLINT_VERSION}/tflint_linux_amd64.zip" && \
    unzip tflint.zip && rm tflint.zip && \
    install -t /usr/local/bin tflint && rm tflint && \
    # terraform
    curl -#L -o terraform.zip "https://releases.hashicorp.com/terraform/${TERRAFORM_VERSION#v}/terraform_${TERRAFORM_VERSION#v}_linux_amd64.zip" && \
    unzip terraform.zip && rm terraform.zip && \
    install -t /usr/local/bin terraform && rm terraform && \
    # cosign
    curl -O -L "https://github.com/sigstore/cosign/releases/latest/download/cosign-linux-amd64" && \
    install -m 755 cosign-linux-amd64 /usr/local/bin/cosign && rm cosign-linux-amd64
# sudo mv cosign-linux-amd64 /usr/local/bin/cosign
# sudo chmod +x /usr/local/bin/cosign
# code-server (VS Code in the browser)
RUN curl -fsSL -o /tmp/code-server.deb "https://github.com/coder/code-server/releases/download/${CODE_SERVER_VERSION}/code-server_${CODE_SERVER_VERSION#v}_amd64.deb" && \
    apt-get install -y /tmp/code-server.deb && rm /tmp/code-server.deb && apt-get clean && rm -rf /var/lib/apt/lists/*

ENV HOME=/home/songlaa
WORKDIR /home/songlaa

RUN for CMD in helm kubectl; do ${CMD} completion bash > /usr/share/bash-completion/completions/$CMD; done && \
    terraform -install-autocomplete

EXPOSE 3000
ENV SHELL=/bin/bash

USER songlaa
COPY --chown=songlaa bashrc /home/songlaa/.bashrc
COPY --chown=songlaa profile /home/songlaa/.profile
COPY --chown=songlaa create_kubeconfig.sh /home/songlaa/create_kubeconfig.sh
COPY --chown=songlaa code-server/settings.json /home/songlaa/.local/share/code-server/User/settings.json

RUN cd /home/songlaa && \
    curl -fsSLO https://github.com/kubernetes-sigs/krew/releases/latest/download/krew-linux_amd64.tar.gz && \
    tar zxvf krew-linux_amd64.tar.gz && \
    ./krew-linux_amd64 install krew && \
    rm -f krew-linux_amd64* && \
    export PATH="${KREW_ROOT:-$HOME/.krew}/bin:$PATH" && \
    for PLUGIN in ctx ns cert-manager cilium get-all modify-secret tree view-secret neat; do kubectl krew install $PLUGIN; done

# Extensions from Open VSX (VS Code already includes JSON, shell, Dockerfile, Markdown, Python syntax)
RUN for EXT in redhat.vscode-yaml hashicorp.terraform ms-azuretools.vscode-docker; do \
      code-server --install-extension "$EXT"; \
    done

WORKDIR /home/project

# Authentication is done by the ingress (basic auth); the port proxy is available at /proxy/<port>/
ENTRYPOINT ["code-server", "--bind-addr=0.0.0.0:3000", "--auth=none", "--disable-telemetry", "--disable-update-check", "--disable-workspace-trust", "--disable-getting-started-override"]
CMD ["/home/project"]
