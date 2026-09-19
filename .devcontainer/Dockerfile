FROM mcr.microsoft.com/devcontainers/ruby:3.2

RUN apt-get update \
    && apt-get install -y --no-install-recommends sqlite3 libsqlite3-dev \
    && rm -rf /var/lib/apt/lists/*

RUN gem install rails -v 8.0.2.1 \
    && chown -R vscode:rvm /usr/local/rvm/gems/default
