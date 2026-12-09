FROM debian:trixie-slim

LABEL org.opencontainers.image.authors="j@srv.im"

ENV PG_VERSION="18"
ENV PGDATA="/var/lib/postgresql/${PG_VERSION}/main"

EXPOSE 5432/tcp

RUN apt-get update && \
  DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends ca-certificates lsb-release curl gnupg && \
  install -d /usr/share/keyrings && \
  curl -fsSL https://www.postgresql.org/media/keys/ACCC4CF8.asc | gpg --dearmor -o /usr/share/keyrings/pgdg.gpg && \
  echo "deb [signed-by=/usr/share/keyrings/pgdg.gpg] https://apt.postgresql.org/pub/repos/apt $(lsb_release -cs)-pgdg main" > /etc/apt/sources.list.d/pgdg.list && \
  apt-get update && \
  DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends postgresql-${PG_VERSION} postgresql-client-${PG_VERSION} pwgen && \
  apt-get clean && \
  apt-get autoremove -y && \
  rm -rf /var/lib/apt/lists/* /tmp/* /var/tmp/* /var/lib/postgresql/*

VOLUME ["/var/lib/postgresql"]

COPY start /start

CMD ["/start"]
