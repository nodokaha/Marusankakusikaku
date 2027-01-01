# Deploy BasisMultiWorld with Coolify

This preset runs the complete multi-world stack as one Coolify Docker Compose resource. One Basis
container supervises the configured worlds; an optional Caddy service routes HTTP/WebSocket traffic behind the Coolify proxy. The
existing configure.sh + generated Compose workflow remains available for conventional Docker Compose
deployments.

## 1. Create the Coolify resource

1. In Coolify, create a Docker Compose resource from https://github.com/nodokaha/Marusankakusikaku.
2. Set the Compose file path to coolify/compose.yaml.
3. Configure the environment variables below in the resource's Environment Variables panel.
4. Add COMPOSE_PROFILES=web and WEB_PLAYERS=yes if you want browser clients / WSS. Leave the
   profile unset for native UDP-only operation.
5. When the web profile is enabled, configure the Coolify proxy domain(s) on the caddy service,
   targeting internal port 80. Add the hub domain (DNS_ZONE), the hub slug domain, DNS_HOST.DNS_ZONE,
   and one domain for every other world slug. Coolify's proxy provides HTTPS; Caddy routes the
   resulting HTTP/WebSocket traffic to the correct Basis listener.
6. Deploy. Images are built by GitHub Actions and published to GHCR
   (`ghcr.io/nodokaha/marusankakusikaku-basis` and
   `ghcr.io/nodokaha/marusankakusikaku-dashboard`); Coolify only pulls them. The packages must
   be public, or Coolify needs GHCR credentials to pull them.

Do not add a separate Coolify resource for each world. Do not expose health ports or dashboard ports.

## 2. Required environment variables

Use .env.example as the starting point. At minimum:

| Variable | Example | Purpose |
| --- | --- | --- |
| CDN_BASE | https://cdn.example.com/basis | Base URL for relative .BEE bundle paths |
| UNLOCK_PASSWORD | secret | Bundle build password; per-world UNLOCK_PASSWORD_SLUG overrides it |
| BASIS_FIRST_ADMIN | did:key:... | Comma-separated admin DID(s), seeded on first boot |
| WORLD_PORT_START | 4296 | First published UDP port |
| WORLD_PORT_END | 4298 | Last published UDP port |

Set HUB_PASSWORD, FOREST_PASSWORD, etc. for join passwords; optional per-world variables are
<SLUG>_MOTD, <SLUG>_PEER_LIMIT, and <SLUG>_API_KEY. Slugs are upper-cased and dashes become
underscores. Every port in worlds.conf must fall inside the published range.

For web clients, additionally set:

- WEB_PLAYERS=yes
- DNS_ZONE=worlds.example.com (must be a real domain pointing to this host)
- DNS_HOST=vm1 (single DNS label; defaults to vm1)
- optionally WEB_CLIENT_URL=https://play.worlds.example.com

Coolify's proxy obtains and renews HTTPS certificates for the configured domains. Do not publish
host ports 80 or 443 from this Compose stack: Coolify already owns them. WSS uses the normal HTTPS
port 443 through the proxy; UDP game traffic goes directly to Basis. Set PROXY_NET to a subnet that
does not overlap another Docker network if the default 172.30.42.0/24 is already in use. The Coolify
proxy joins the resource network, so the same PROXY_NET subnet is trusted by Caddy and Basis.

## 3. Configure the worlds

Edit worlds.conf in the repository before deployment. The first row is the hub and should use
UDP port 4296. For example:

```text
hub      4296   Hub.BEE       My Hub
forest   4297   Forest.BEE    Forest Walk
city     4298   City.BEE      City at Night
```

Each bundle may be an absolute HTTPS URL or a path relative to CDN_BASE. World data, configuration,
saved props, storage and default-library files are stored in the named basis-data volume under
/data/worlds/<slug>.

The Basis service publishes UDP over the configured port range. Keep the range as small as
practical and ensure the firewall allows the UDP ports used by your worlds.
DNS SRV records are still required for native clients to discover each world's UDP port; use
dns-records.sh for the BIND records.

## 4. Persistence and updates

Each world runs in its own container (`maru`, `sankaku`, `sikaku`, `cyberia`), and each
dashboard runs in its own container. AccountServ runs inside the `sankaku` world process, so
updating AccountServ restarts only `sankaku`; updating a dashboard restarts no world.

Coolify's named volumes persist across redeployments:

- basis-data: world configuration, player storage, saved props and default library, under
  `/data/worlds/<slug>` for each world
- caddy-data and caddy-state: Caddy state (TLS certificates are managed by the Coolify proxy)

All world containers mount the same `basis-data` volume, and each world keeps its existing
`/data/worlds/<slug>` directory. Moving from the single-container layout needs no data copy:
the volume name and the paths inside it do not change. Do not delete the volume during the
move. The first deployment of the split layout restarts every world once; after that, worlds
update one at a time.

To update one world without stopping the others:

1. Check the dashboard for the world and pick a time when nobody is in it. Update empty
   worlds first.
2. To announce the update in advance, set `<SLUG>_MAINTENANCE_NOTICE` (for example
   `SANKAKU_MAINTENANCE_NOTICE`) in Coolify and restart only that world service. The notice
   is appended to the world MOTD. Clear it after the update.
3. Restart or redeploy only that world service in Coolify. The other worlds and dashboards
   keep running. Players in the updated world are disconnected and can rejoin after it is
   healthy.
4. Confirm the service is healthy and the dashboard answers before updating the next world.

Source pins live in `coolify/pins.env` (`BASIS_REF`, `SANKAKU_BASIS_REF`, `WEBSOCKET_REF`,
`ACCOUNTSERV_REF`, `DASHBOARD_REF`). To update them, merge a pull request that edits
`coolify/pins.env`. On `main`, the "Docker images" workflow builds and pushes both images
(`latest`, plus a `sha-<commit>` tag kept for rollback), then calls the Coolify manual
webhook with a signed GitHub push event. Compose always pulls `latest` with
`pull_policy: always`, so the server only pulls images CI has finished building. Changing
worlds.conf or runtime variables requires redeploying the affected services.

CI deploy setup, once:

1. In Coolify, set this application's auto-deploy to "Deploy on push (webhooks)",
   with branch `main`. The workflow signs a GitHub push event and posts it to the
   manual webhook after both images are pushed.
2. In GitHub, remove this repository's webhook to Coolify (Settings > Webhooks), if
   one exists. Otherwise a push would also trigger a deployment before the images
   are built, and the deployment would run twice.
3. In GitHub, add these repository secrets (Settings > Secrets and variables > Actions):
   `COOLIFY_WEBHOOK_URL` (the manual webhook URL shown in Coolify under Webhooks,
   ending in `/webhooks/source/github/events/manual`) and
   `COOLIFY_MANUAL_WEBHOOK_SECRET` (the GitHub webhook secret shown on the same
   Coolify page). No Coolify API token is needed. Never commit these values.
4. Make both GHCR packages public, or register GHCR credentials in Coolify.
5. If the deploy job gets a 403 from Cloudflare, allow the manual webhook path
   (`/webhooks/source/github/events/manual`) for GitHub Actions in the Cloudflare
   WAF rules for the Coolify domain. A 403 can also mean the secret does not match
   the one in Coolify, or the branch or repository does not match the application.

To roll back, temporarily change both image tags in `coolify/compose.yaml` from `latest`
to the previous `sha-<commit>`, redeploy, and revert that change once the rollback is no
longer needed (or revert the merge commit and wait for its build). The `basis-data` volume
is not touched by a rollback, so world data stays as it is.

Back up these volumes and keep a copy of .env and worlds.conf.

## Notes and current limits

- A world update still disconnects the players in that world. UDP sessions do not move to the
  new container; players rejoin after the restart.
- The WebSocket package is included in the image; set WEB_PLAYERS=yes and enable the web Compose
  profile. Configure all world domains on the caddy service at internal port 80 in Coolify. The
  Coolify proxy terminates TLS on 443; Caddy itself is not published on host ports 80/443.
