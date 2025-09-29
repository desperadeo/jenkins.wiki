Welcome to the jenkins wiki!

install_docker.sh
```shell
#!/bin/bash

# Docker Installation Script for Rocky Linux 9.6
# Author: TNG
# Version: 1.1

set -e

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

echo "=== Adding the official Docker repository ==="
sudo dnf config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo

echo "=== Installing Docker and additional tools ==="
sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin

echo "=== Enabling and starting Docker service ==="
sudo systemctl enable --now docker

echo "=== Checking Docker service status ==="
sudo systemctl status docker --no-pager

echo "=== Adding current user ($USER) to the docker group ==="
sudo usermod -aG docker "$USER"

echo "=== Testing Docker with hello-world image ==="
sudo docker run --rm hello-world

echo ""
echo "======================================================="
echo "Docker installation completed successfully!"
echo "You must log out and log back in to use Docker"
echo "without sudo privileges."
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