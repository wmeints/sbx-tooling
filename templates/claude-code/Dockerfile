FROM  docker/sandbox-templates:claude-code-docker

# Switch to root so we can install node 24 properly.
USER root

RUN curl -fsSL https://deb.nodesource.com/setup_24.x | bash - \
    && apt-get install -y nodejs

# Make sure to switch back to the original user, otherwise this is going to break.
USER agent