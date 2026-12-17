FROM jenkins/jenkins:lts-jdk17

USER root

RUN apt-get update && \
    apt-get install -y docker.io ansible python3-docker curl && \
    apt-get clean && \
    rm -rf /var/lib/apt/lists/*

RUN ansible-galaxy collection install community.docker
