Welcome to the jenkins wiki!

install_docker.sh
```shell
#!/bin/bash

# Docker Installation Script for Rocky Linux 9.6 (Air-Gapped)
# Author: TNG
# Version: 1.6

set -e

NEXUS_URL="http://10.128.14.114:8081"
DOCKER_CERT_DIR="/etc/docker/certs.d/10.128.14.114"
DOCKERFILE_PATH="$HOME/Dockerfile"

echo "=== Backing up and removing existing yum repo files ==="
sudo mkdir -p /etc/yum.repos.d/backup
sudo mv /etc/yum.repos.d/*.repo /etc/yum.repos.d/backup/ || true

echo "=== Creating local Rocky Linux repos pointing to Nexus ==="
sudo tee /etc/yum.repos.d/rocky-local.repo > /dev/null <<EOL
[baseos]
name=Rocky Linux 9.6 BaseOS (via Nexus)
baseurl=${NEXUS_URL}/repository/rocky-baseos-proxy/
enabled=1
gpgcheck=0

[appstream]
name=Rocky Linux 9.6 AppStream (via Nexus)
baseurl=${NEXUS_URL}/repository/rocky-appstream-proxy/
enabled=1
gpgcheck=0

[extras]
name=Rocky Linux 9.6 Extras (via Nexus)
baseurl=${NEXUS_URL}/repository/rocky-extras-proxy/
enabled=1
gpgcheck=0
EOL

echo "=== Creating local Docker CE repo pointing to Nexus ==="
sudo tee /etc/yum.repos.d/docker-ce-local.repo > /dev/null <<EOL
[docker-ce-stable]
name=Docker CE Stable (via Nexus)
baseurl=${NEXUS_URL}/repository/docker-ce-proxy/
enabled=1
gpgcheck=0
EOL

echo "=== Cleaning YUM cache ==="
sudo dnf clean all

echo "=== Updating system ==="
sudo dnf update -y
sudo dnf upgrade -y

echo "=== Removing old Docker versions ==="
sudo dnf remove -y docker \
                  docker-client \
                  docker-client-latest \
                  docker-common \
                  docker-latest \
                  docker-latest-logrotate \
                  docker-logrotate \
                  docker-engine \
                  podman-docker || true

echo "=== Installing required dependencies ==="
sudo dnf install -y dnf-plugins-core curl

echo "=== Installing Docker and additional tools from local Nexus repos ==="
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

echo "=== Enabling and starting Docker service ==="
sudo systemctl enable --now docker

echo "=== Checking Docker service status ==="
sudo systemctl status docker --no-pager

echo "=== Adding current user ($USER) to the docker group ==="
sudo usermod -aG docker "$USER"
echo "Note: Log out and back in for Docker group changes to take effect."

echo "=== Creating Docker certificate directory and adding CA certificate ==="
sudo mkdir -p "$DOCKER_CERT_DIR"
sudo tee "$DOCKER_CERT_DIR/ca.crt" > /dev/null <<EOL
-----BEGIN CERTIFICATE-----
MIIDIjCCAgqgAwIBAgIUPZ7m6YkkyaxbTsV08bW0VOf5YfowDQYJKoZIhvcNAQEL
BQAwGDEWMBQGA1UEAwwNMTAuMTI4LjE0LjExNDAeFw0yNTA5MDUyMjA3NDdaFw0y
NjA5MDUyMjA3NDdaMBgxFjAUBgNVBAMMDTEwLjEyOC4xNC4xMTQwggEiMA0GCSqG
SIb3DQEBAQUAA4IBDwAwggEKAoIBAQD6T/v3PNlo8Zfw8DoMFCvJ/8/6j8pcq+hY
PlbYxh7ZTdRYDxhyohg+sLvQkrXALwaZ2sbvy7HDli+9mBpW9OIah12sa6EpcK/5
1x4YQlE82fQIcSe78LprKU0HDYz343+VWiQm1WMsJZfM+Mp52AjbJ+hPDz32eX7x
hDRKzh0g1bIE7fzS5OKXXddHAbHXNYm4zZl06UvQX/5bLF6VSOUwlZUhMu4rCYMo
rRhZd9fs84o71jiEg3GSH3C5zf0byRW8tEvDRSY1OuOLBSpTq5PZIrlwJtNynptN
3Qzgph/WF9IxynMddrPxwqrJZMkB8t8ErP6PA2OEKsDAw0c5wme1AgMBAAGjZDBi
MB0GA1UdDgQWBBQOfhK4i1X0b68azvyggCyjRwoKKTAfBgNVHSMEGDAWgBQOfhK4
i1X0b68azvyggCyjRwoKKTAPBgNVHRMBAf8EBTADAQH/MA8GA1UdEQQIMAaHBAqA
DnIwDQYJKoZIhvcNAQELBQADggEBAOAilTw4Ql3kpuKp9+jK4kyrluADlxEZAuNZ
VOzkN0eRAMJKc0vw/XgE2QcXNbmVoayrmulyDxUhJLQJqvhfxhJjY8lhwuVmkS1I
SBrQ/S5ZxmtAQYOe+ckj0roE5en+dha1UTPURgs6+AQ5BrPwwclIzT22CmgOYKXZ
3gKaKxmWJkxJlVH/XhNau0Nhj5M/OohDFCrJLObrMlaUcnzVhtZKi2a/0ejR/GSG
qRzKPpFTyymPB6VBLaOdWHynm1t0GbGDtkuq27Ku096tUgLipwtJu2qv5VYoAwPX
OI32dbpTgOWmj3/okjJnv7i9rpqL7jBZn3FeYVfOhp1cyriGESw=
-----END CERTIFICATE-----
EOL

echo "=== Restarting Docker service ==="
sudo systemctl restart docker

echo "=== Creating Dockerfile for Jenkins offline build ==="
tee "$DOCKERFILE_PATH" > /dev/null <<'EOL'
FROM 10.128.14.114/jenkins/jenkins:lts-jdk17

USER root

# ==============================
# 1. Remove default APT sources
# ==============================
RUN rm -f /etc/apt/sources.list.d/github_git-lfs.list && \
    rm -f /etc/apt/sources.list.d/debian.sources && \
    rm -f /etc/apt/sources.list

# ==============================
# 2. Configure APT to use Nexus as a proxy
# ==============================
RUN echo 'Acquire::http::Proxy "http://10.128.14.114:8081/repository/debian-proxy/";' > /etc/apt/apt.conf.d/01nexus-proxy && \
    echo 'Acquire::https::Proxy "false";' >> /etc/apt/apt.conf.d/01nexus-proxy

# ==============================
# 3. Define repositories via Nexus
#    (main + security updates)
# ==============================
RUN echo "deb http://10.128.14.114:8081/repository/debian-proxy bookworm main" > /etc/apt/sources.list && \
    echo "deb http://10.128.14.114:8081/repository/debian-security-proxy bookworm-security main" >> /etc/apt/sources.list

# ==============================
# 4. Install required dependencies
# ==============================
RUN apt-get update && apt-get install -y \
    lsb-release \
    unzip \
    wget \
    curl \
    gnupg \
    ca-certificates \
    software-properties-common \
    genisoimage \
    nano \
    jq && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# ==============================
# 5. Define versions for offline tools
# ==============================
ENV PACKER_VERSION=1.14.1
ENV TERRAFORM_VERSION=1.13.1
ENV TF_PLUGIN_CACHE_DIR=/usr/local/share/terraform-providers

# ==============================
# 6. Copy offline Packer and Terraform archives
# ==============================
COPY offline_files/packer_${PACKER_VERSION}_linux_amd64.zip /tmp/
COPY offline_files/terraform_${TERRAFORM_VERSION}_linux_amd64.zip /tmp/
COPY offline_files/terraform_providers /usr/local/share/terraform-providers
RUN chown -R jenkins:jenkins /usr/local/share/terraform-providers

# ==============================
# 7. Install Packer and Terraform
# ==============================
RUN unzip -o /tmp/packer_${PACKER_VERSION}_linux_amd64.zip -d /usr/local/bin && \
    unzip -o /tmp/terraform_${TERRAFORM_VERSION}_linux_amd64.zip -d /usr/local/bin && \
    rm /tmp/*.zip

# ==============================
# 8. Copy Jenkins plugins in offline mode
# ==============================
COPY offline_files/jenkins_plugins /usr/share/jenkins/ref/plugins
RUN chown -R jenkins:jenkins /usr/share/jenkins/ref/plugins && \
    chmod -R 755 /usr/share/jenkins/ref/plugins

# ==============================
# 9. Add Groovy init script for admin user
# ==============================
RUN mkdir -p /usr/share/jenkins/ref/init.groovy.d
COPY offline_files/init.groovy.d/01-admin-user.groovy /usr/share/jenkins/ref/init.groovy.d/

# ==============================
# 10. Clean temporary files
# ==============================
RUN rm -rf /tmp/* /var/tmp/*

# ==============================
# 11. Disable Git SSL verification (optional)
# ==============================
RUN git config --global http.sslVerify false

# ==============================
# 12. Créer répertoire JCasC et copier le fichier YAML
# ==============================
#COPY offline_files/jcasc/jenkins.yaml /var/jenkins_home/casc_configs/jenkins.yaml

# ==============================
# 13. Configurer Jenkins pour utiliser JCasC au démarrage
# ==============================
#ENV CASC_JENKINS_CONFIG=/var/jenkins_home/casc_configs/jenkins.yaml

# ==============================
# 12. Switch back to Jenkins user
# ==============================
USER jenkins
EOL

echo "=== Dockerfile created at $DOCKERFILE_PATH ==="

# ==============================
# 1. Create Docker network for Jenkins
# ==============================
echo "=== Creating Docker network 'jenkins' ==="
sudo docker network inspect jenkins >/dev/null 2>&1 || sudo docker network create jenkins

# ==============================
# 2. Build Jenkins Docker image
# ==============================
echo "=== Building Docker image 'toan-jenkins:latest' ==="
sudo docker build -t toan-jenkins:latest "$HOME"

# ==============================
# 3. Run Jenkins container
# ==============================
echo "=== Launching Jenkins container ==="
sudo docker run --name jenkins \
  --restart=on-failure \
  --detach \
  --network jenkins \
  --env DOCKER_HOST=tcp://docker:2376 \
  --env DOCKER_CERT_PATH=/certs/client \
  --env DOCKER_TLS_VERIFY=1 \
  --publish 8080:8080 \
  --publish 50000:50000 \
  --volume jenkins-data:/var/jenkins_home \
  --volume jenkins-docker-certs:/certs/client:ro \
  --volume /srv/terraform-tfvars:/terraform-tfvars \
  toan-jenkins

# ==============================
# 4. Display initial Jenkins admin password
# ==============================
echo "=== Retrieving initial Jenkins admin password ==="
#sudo docker exec -ti jenkins cat /var/jenkins_home/secrets/initialAdminPassword

# ==============================
# 5. Temp configuration
# ==============================
#docker exec -ti jenkins git config --global http.sslVerify false
sudo mkdir /srv/terraform-tfvars/tfvars
sudo chown -R 777 /srv/terraform-tfvars/

echo ""
echo "======================================================="
echo "=== Docker installation and Jenkins setup completed successfully! ==="
echo "Access Jenkins at http://<VM_IP>:8080 with the above password."
echo "Note: Log out and log back in to use Docker without sudo privileges."
echo "======================================================="
```

### Dockerfile

```
FROM 10.128.14.114/jenkins/jenkins:lts-jdk17

USER root

# ==============================
# 1. Remove default APT sources
# ==============================
RUN rm -f /etc/apt/sources.list.d/github_git-lfs.list && \
    rm -f /etc/apt/sources.list.d/debian.sources && \
    rm -f /etc/apt/sources.list

# ==============================
# 2. Configure APT to use Nexus as a proxy
# ==============================
RUN echo 'Acquire::http::Proxy "http://10.128.14.114:8081/repository/debian-proxy/";' > /etc/apt/apt.conf.d/01nexus-proxy && \
    echo 'Acquire::https::Proxy "false";' >> /etc/apt/apt.conf.d/01nexus-proxy

# ==============================
# 3. Define repositories via Nexus
#    (main + security updates)
# ==============================
RUN echo "deb http://10.128.14.114:8081/repository/debian-proxy bookworm main" > /etc/apt/sources.list && \
    echo "deb http://10.128.14.114:8081/repository/debian-security-proxy bookworm-security main" >> /etc/apt/sources.list

# ==============================
# 4. Install required dependencies
# ==============================
RUN apt-get update && apt-get install -y \
    lsb-release \
    unzip \
    wget \
    curl \
    gnupg \
    ca-certificates \
    software-properties-common \
    genisoimage \
    nano \
    jq && \
    apt-get clean && rm -rf /var/lib/apt/lists/*

# ==============================
# 5. Define versions for offline tools
# ==============================
ENV PACKER_VERSION=1.14.1
ENV TERRAFORM_VERSION=1.13.1
ENV TF_PLUGIN_CACHE_DIR=/usr/local/share/terraform-providers

# ==============================
# 6. Copy offline Packer and Terraform archives
# ==============================
COPY offline_files/packer_${PACKER_VERSION}_linux_amd64.zip /tmp/
COPY offline_files/terraform_${TERRAFORM_VERSION}_linux_amd64.zip /tmp/
COPY offline_files/terraform_providers /usr/local/share/terraform-providers
RUN chown -R jenkins:jenkins /usr/local/share/terraform-providers

# ==============================
# 7. Install Packer and Terraform
# ==============================
RUN unzip -o /tmp/packer_${PACKER_VERSION}_linux_amd64.zip -d /usr/local/bin && \
    unzip -o /tmp/terraform_${TERRAFORM_VERSION}_linux_amd64.zip -d /usr/local/bin && \
    rm /tmp/*.zip

# ==============================
# 8. Copy Jenkins plugins in offline mode
# ==============================
COPY offline_files/jenkins_plugins /usr/share/jenkins/ref/plugins
RUN chown -R jenkins:jenkins /usr/share/jenkins/ref/plugins && \
    chmod -R 755 /usr/share/jenkins/ref/plugins

# ==============================
# 9. Add Groovy init script for admin user
# ==============================
RUN mkdir -p /usr/share/jenkins/ref/init.groovy.d
COPY offline_files/init.groovy.d/01-admin-user.groovy /usr/share/jenkins/ref/init.groovy.d/

# ==============================
# 10. Clean temporary files
# ==============================
RUN rm -rf /tmp/* /var/tmp/*

# ==============================
# 11. Disable Git SSL verification (optional)
# ==============================
RUN git config --global http.sslVerify false

# ==============================
# 12. Créer répertoire JCasC et copier le fichier YAML
# ==============================
#COPY offline_files/jcasc/jenkins.yaml /var/jenkins_home/casc_configs/jenkins.yaml

# ==============================
# 13. Configurer Jenkins pour utiliser JCasC au démarrage
# ==============================
#ENV CASC_JENKINS_CONFIG=/var/jenkins_home/casc_configs/jenkins.yaml

# ==============================
# 12. Switch back to Jenkins user
# ==============================
USER jenkins
```