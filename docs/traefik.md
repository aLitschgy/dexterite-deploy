# Traefik

`compose.traefik.yaml` serves the app through a Traefik that already runs on the host, with
the Docker provider and an HTTPS entry point. It puts the app on a network shared with
Traefik, removes the published port and sets `DEXTERITE_TRUST_PROXY=true`, so that the server
sees the real client address and protocol. Only the app is on that network: the database stays
on the stack's own network.

## Settings

In `.env`:

```sh
COMPOSE_FILE=compose.yaml:compose.traefik.yaml
DEXTERITE_DOMAIN=dex.example.org
TRAEFIK_ENTRYPOINT=websecure     # its HTTPS entry point
TRAEFIK_CERTRESOLVER=letsencrypt # its certificate resolver
```

The entry point and the resolver are the names given in Traefik's static configuration
(`entryPoints.websecure`, `certificatesResolvers.letsencrypt`). Then choose how Traefik and the
app share a network.

## Sharing a network with Traefik

| | 1. Traefik joins the app's network (default) | 2. The app joins Traefik's network |
| --- | --- | --- |
| `.env` | nothing to set (`TRAEFIK_NETWORK=dexterite-web`, `TRAEFIK_NETWORK_EXTERNAL=false`) | `TRAEFIK_NETWORK=<Traefik's network>`, `TRAEFIK_NETWORK_EXTERNAL=true` |
| Created by | this stack | Traefik's side, beforehand |
| Traefik side | add the network to Traefik, once | nothing |
| Who sees whom | Traefik reaches each stack it joins; stacks don't see each other | every app on Traefik's network can reach the others |

### 1. Traefik joins the app's network (default)

This stack creates the `dexterite-web` network, with the app alone on it. Attach Traefik to it
in Traefik's own compose file:

```yaml
services:
  traefik:
    # …
    networks: [dexterite-web]   # plus the networks it already has

networks:
  dexterite-web:
    external: true
```

Order on the first install: `docker compose up -d` here first (it creates the network), then
`docker compose up -d` in Traefik's folder. Afterwards, `docker compose down` here keeps the
network while Traefik is attached to it ("Resource is still in use"), and the next
`docker compose up -d` reconnects the app. If the network has been removed (`docker network rm`,
`docker compose down` after Traefik was detached), Traefik will not start until it exists
again: `docker network create dexterite-web` or `docker compose up -d` here.

To try it without editing Traefik's compose file: `docker network connect dexterite-web <traefik
container>`. That connection is lost when Traefik's container is recreated.

To use another name, set `TRAEFIK_NETWORK` and use the same name on the Traefik side.

### 2. The app joins Traefik's network

In `.env`, the network Traefik already watches (`docker network ls`):

```sh
TRAEFIK_NETWORK=traefik
TRAEFIK_NETWORK_EXTERNAL=true
```

The network must exist before the app starts (`docker network create traefik`, with Traefik
attached to it). Nothing changes on the Traefik side.

Point the domain at the host and open ports 80 and 443 to Traefik. Answers are compressed by
the `dexterite-compress` middleware.

## A minimal Traefik

If no Traefik runs yet, a minimal one, in its own folder (`docker-compose.yml`), joining the
app's network (way 1). Start Dextérité first, then this. Replace the email:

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
    networks: [dexterite-web]

networks:
  dexterite-web:
    external: true

volumes:
  letsencrypt:
```

Traefik needs read access to the Docker socket; read [its documentation](https://doc.traefik.io/traefik/providers/docker/)
on the security of that access.

## Without Let's Encrypt

With a certificate Traefik already serves by default (a wildcard, a local certificate
authority), remove the `tls.certresolver` label from `compose.traefik.yaml` in a
`compose.override.yaml`, or set `TRAEFIK_CERTRESOLVER` to the resolver you use.
