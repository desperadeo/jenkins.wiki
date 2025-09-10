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