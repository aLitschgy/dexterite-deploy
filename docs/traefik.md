# Traefik

`compose.traefik.yaml` serves the app through a Traefik that already runs on the host, with
the Docker provider and an HTTPS entry point. It adds the app to Traefik's network, removes the
published port and sets `DEXTERITE_TRUST_PROXY=true`, so that the server sees the real client
address and protocol.

## Settings

In `.env`:

```sh
COMPOSE_FILE=compose.yaml:compose.traefik.yaml
DEXTERITE_DOMAIN=dex.example.org
TRAEFIK_NETWORK=traefik          # the Docker network Traefik watches
TRAEFIK_ENTRYPOINT=websecure     # its HTTPS entry point
TRAEFIK_CERTRESOLVER=letsencrypt # its certificate resolver
```

Then `docker compose up -d`. The names must match your Traefik configuration:

- **Network**: `docker network ls`; it must exist before the app starts (`external: true`).
  To create one: `docker network create traefik`, and attach Traefik to it.
- **Entry point and resolver**: the names given in Traefik's static configuration
  (`entryPoints.websecure`, `certificatesResolvers.letsencrypt`).

Point the domain at the host and open ports 80 and 443 to Traefik. Answers are compressed by
the `dexterite-compress` middleware.

## A minimal Traefik

If no Traefik runs yet, a minimal one, in its own folder (`docker-compose.yml`). Replace the
email:

```yaml
services:
  traefik:
    image: traefik:v3
    restart: unless-stopped
    command:
      - --providers.docker=true
      - --providers.docker.exposedbydefault=false
      - --entrypoints.web.address=:80
      - --entrypoints.web.http.redirections.entrypoint.to=websecure
      - --entrypoints.websecure.address=:443
      - --certificatesresolvers.letsencrypt.acme.email=you@example.org
      - --certificatesresolvers.letsencrypt.acme.storage=/letsencrypt/acme.json
      - --certificatesresolvers.letsencrypt.acme.httpchallenge.entrypoint=web
    ports: ["80:80", "443:443"]
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock:ro
      - letsencrypt:/letsencrypt
    networks: [traefik]

networks:
  traefik:
    name: traefik

volumes:
  letsencrypt:
```

Traefik needs read access to the Docker socket; read [its documentation](https://doc.traefik.io/traefik/providers/docker/)
on the security of that access.

## Without Let's Encrypt

With a certificate Traefik already serves by default (a wildcard, a local certificate
authority), remove the `tls.certresolver` label from `compose.traefik.yaml` in a
`compose.override.yaml`, or set `TRAEFIK_CERTRESOLVER` to the resolver you use.
