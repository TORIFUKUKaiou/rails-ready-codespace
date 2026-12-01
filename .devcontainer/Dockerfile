FROM rubylang/ruby:3.4.13-dev-noble

RUN apt-get update \
    && apt-get install -y --no-install-recommends libsqlite3-dev libyaml-dev sqlite3 \
    && rm -rf /var/lib/apt/lists/* \
    && groupmod --new-name vscode ubuntu \
    && usermod --login vscode --home /home/vscode --move-home --shell /bin/bash ubuntu

ENV GEM_HOME=/home/vscode/.gem
ENV PATH="${GEM_HOME}/bin:${PATH}"

USER vscode
WORKDIR /home/vscode

RUN gem install rails -v 8.1.4.1 --no-document
