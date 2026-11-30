# Pinned to a minor so Postgres only changes through a Dependabot PR. Keep it on the same minor as the Railway
# service (ghcr.io/railwayapp-templates/postgres-ssl:<minor>) so local and CI test what production runs.
FROM postgres:19.0

COPY ./compose/production/postgres/maintenance /usr/local/bin/maintenance
RUN chmod +x /usr/local/bin/maintenance/*
RUN mv /usr/local/bin/maintenance/* /usr/local/bin \
    && rmdir /usr/local/bin/maintenance
