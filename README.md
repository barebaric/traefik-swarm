# Setting up a Swarm/Traefik server on Ubuntu 20.04 LTS

I worked on optimizing these setup instructions for a long time.
I believe this is now a quick and simple set of instructions to get your swarm up and running, including management tools.

## Prerequisites

- A VM or server running **Ubuntu 20.04 LTS** that is reachable using SSH.
- At least ~30G worth of storage, though that won't get you far, i.e. you will have to prune your containers very frequently. I recommend at minimum 40G, and personally would go with at least 100G.

## What's in the box?

What you'll have when you are done:

| Default Endpoint | Product | Description
|----------|---------|-------------
| - | [Docker Swarm](https://docs.docker.com/engine/swarm/) | The core swarm
| - | [Docker GC](https://hub.docker.com/r/clockworksoul/docker-gc-cron) | Automatic container garbage collection (runs at midnight by default)
| https://&#8203;registry.yourdomain.com | [Docker Registry UI](https://github.com/Joxit/docker-registry-ui) | UI for your private docker registry.
| https://&#8203;registry.yourdomain.com:5000 | [Docker Registry](https://docs.docker.com/registry/) | Your own private docker registry. Needed to deploy your own containers to your swarm
| https://&#8203;traefik.yourdomain.com | [Traefik](https://github.com/containous/traefik/) | The automatic reverse proxy, including its admin UI. [Lets Encrypt](https://letsencrypt.org/) will automatically create SSL certificates for you
| https://&#8203;swarmpit.yourdomain.com | [Swarmpit](https://github.com/swarmpit/swarmpit) | Manage your swarm and monitor resources (using influxdb)
| https://&#8203;keycloak.yourdomain.com | [Keycloak](https://github.com/keycloak/keycloak) | SSO server
| https://&#8203;analytics.yourdomain.com | [Umami](https://umami.is/) | Privacy-friendly web analytics, backed by its own PostgreSQL
| https://&#8203;gateone.yourdomain.com | [GateOne](https://github.com/liftoff/GateOne) | An HTTPS based SSH client
| - | [frp server](https://github.com/fatedier/frp) | Reverse tunnel endpoint for exposing the maintainer's local LLM endpoint to the swarm |

If you don't want or need any of these services, just remove them from docker-compose.yml.
With all these services combined, I believe you are well set-up for deploying your app stack.

## Protected-host Basic auth at the edge

The optional `myswarm-edge-auth` forwarder lets the edge terminate TLS and
enforce HTTP Basic authentication for hostnames whose destinations should not
be exposed directly. It is separate from the `myswarm-edge` TCP passthrough
forwarder so changing protected-host rules or credentials only recreates the
auth forwarder.

Configuration comes from two required GitHub Actions repository secrets, mapped
into the stack by `.github/workflows/deploy.yml`:

- `EDGE_PROTECTED_RULE` — a complete Traefik HTTP router rule expression (for
  example built from `Host` and `Path` matchers). Requests matching it are
  served by the `myswarm-edge-auth` router, which terminates TLS with the `le`
  certificate resolver, applies the `edge-basic-auth` middleware, and forwards
  HTTPS to `EDGE_BACKEND_HOST:443` preserving the original Host header.
- `EDGE_BASIC_AUTH_USERS` — a one-way Basic-auth user/hash list (crypt-style
  hashes, never plaintext). Compose and the deploy workflow fail closed when
  either secret is missing or empty.

A protected hostname must be removed from the `EDGE_TLS_RULE` passthrough list
at the same time it is added to `EDGE_PROTECTED_RULE`, so the TCP router does
not claim its SNI; keep it in `EDGE_HTTP_HOST` so port 80 still redirects to
HTTPS. Changing `EDGE_TLS_RULE` briefly recreates the shared `myswarm-edge`
forwarder; changes to `EDGE_PROTECTED_RULE` or `EDGE_BASIC_AUTH_USERS` recreate
only `myswarm-edge-auth`. Never commit secret values or host-specific rule
values to this repository.

### Rollback

Restore the previous `EDGE_PROTECTED_RULE`, `EDGE_BASIC_AUTH_USERS` and
`EDGE_TLS_RULE` repository secrets (and the previous `docker-compose.yml`
commit if needed), then redeploy `.github/workflows/deploy.yml`. Restoring the
hostname to `EDGE_TLS_RULE` and removing it from `EDGE_PROTECTED_RULE` returns
it to the passthrough path.

# Getting started

I actually recommend that you fork this repository, as it allows you to

- Manage all input parameters (environment variables mentioned below) in Github Secrets
- Use Github's Actions to deploy whenever you make any change. This repository includes an auto-deployment workflow, see [deploy.yml](.github/workflows/deploy.yml).

If you don't want to do that, you can also just download the docker-compose.yml file and deal with setting variables yourself.

## Partition your storage as follows

Partitions:

- At least 15G root partition
- At least 5G /var/log
- Rest /var/lib

## Install Docker

```bash
sudo -s
apt update
apt-get upgrade -y
apt install mailutils apt-transport-https ca-certificates curl software-properties-common apache2-utils

curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"
apt update
apt install docker-ce -y

# Optionally limit log size
journalctl --vacuum-size=100M    

systemctl start docker
```

And on the master node:

```bash
docker swarm init
```

## Join worker nodes (optional)

On the worker nodes, install Docker as above, but then execute the following commands once per worker.

On master:

```bash
docker swarm join-token worker
```

Copy the result to the worker node, for example:

```bash
docker swarm join --token SWMTKN-1-sdrgddrg0988sr9sdgrddafvsefsgsg098drgrag-wfdr098drgrd8g 172.173.174.175:2377
```


## (Optional, not needed if you have a good SSH connection): Make browser-based SSH client work temporarily, without SSL

```bash
docker run -t --name=gateone -p 8000:8000 dezota/gateone
```

## Install docker-compose

```bash
sudo -s
curl -L https://github.com/docker/compose/releases/download/1.26.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
chmod +x /usr/local/bin/docker-compose
```

## Create a deployment user (only needed if you deploy from Github, not if you do it locally)

```bash
adduser -g docker github
su - github
ssh-keygen

mv .ssh/id_rsa.pub .ssh/authorized_keys
cat .ssh/id_rsa
rm .ssh/id_rsa
cat .ssh/authorized_keys

exit
```

Store the hostname, private key (id_rsa) and public key (id_rsa.pub) in Github secrets (or set through environment variables in docker-compose file).
Example:

```bash
DOCKER_SSH_HOST=mydomain.com
DOCKER_SSH_PRIVATE_KEY=`cat id_rsa`
DOCKER_SSH_PUBLIC_KEY=`cat id_rsa.pub`
```


## Install local-persist volume driver, and create some volumes

```bash
curl -fsSL https://raw.githubusercontent.com/MatchbookLab/local-persist/master/scripts/install.sh | sudo bash
docker volume create -d local-persist -o mountpoint=/var/lib/docker-registry --name=docker-local-persist
docker volume create -d local-persist -o mountpoint=/var/lib/droppy --name=droppy
docker volume create -d local-persist -o mountpoint=/var/lib/droppy/public/ --name=droppy-public
```

(see https://github.com/MatchbookLab/local-persist)


## Prepare to install Traefik

Install domain, username, hashed password, and email in Github Secrets (or set through environment variables in docker-compose file).
For example:

```bash
TRAEFIK_DASHBOARD_DOMAIN=mydomain.com
TRAEFIK_DASHBOARD_USERNAME=admin
TRAEFIK_DASHBOARD_HASHED_PASSWORD=`openssl passwd -apr1 "$PASSWORD"`
LETSENCRYPT_EMAIL=me@example.com
```


## Notes regarding Docker registry

Basic authentication is handled by Traefic, not by the registry, so there is not need to configure anything here.
Just store the hostname, username and hashed password in Github secrets (or set through environment variables in docker-compose file).

**WARNING**: Hostname has to include port number!

Example:

```bash
REGISTRY_DOMAIN=mydomain.com:5000
REGISTRY_USERNAME=myuser
REGISTRY_HASHED_PASSWORD=`htpasswd -Bbn myuser mypassword`
```

## Set Keycloak admin user and password

Just put in Github secrets (or set through environment variables in docker-compose file). Example:

```bash
KEYCLOAK_ADMIN_USERNAME=user
KEYCLOAK_ADMIN_PASSWORD=password
```

## Configure simple-mail-forwarder

To enable a mail forwarder, define the following variable in Github Secrets (or set through environment variables in docker-compose file):

```bash
SMF_CONFIG=user@mydomain.com:test@gmail.com;user@mydomain2.com:test@gmail.com:mypassword
```

> **Warning**
> Make sure to include a password after the last `:` in the SMF_CONFIG variable. Otherwise spammers will find and use your mail relay.
> This password will be used for authentication on your mail server before it relays anything to anyone.
> The way SMF works is that the local email addresses double as user names for authentication, and the password is shared between all
> these users.

Example to test:

```
$ telnet mail.example.com 25
EHLO mail.example.com
AUTH LOGIN
334 VXNlcm5hbWU6          # This is the server requesting the username
dXNlckBteWRvbWFpbi5jb20=  # This is the base64 encoded username, e.g. `echo -n 'user@mydomain.com' | base64`
334 UGFzc3dvcmQ6          # This is the server requesting the password
bXlwYXNzd29yZA==          # This is the base64 encoded password, e.g. `echo -n 'mypassword' | base64`
```

> **Note**
> If you want to use your mail server not just to forward mails to yourself, but as a general mail relay, you will have to **configure
> DKIM** (including setting the appropriate DNS records), and you will need a **dedicated IP address with a PTR record**. You cannot
> set this PTR record in your own DNS records and will need to ask your IP address provider to do that for you.
> It is almost always easier and safer to ask your hosting provider if they already provide an SMTP service for their customers.

## Expose a local LLM endpoint to the swarm (frp tunnel)

Services can use OpenAI-compatible LLM endpoints (and other local endpoints) that run on a local PC with
no open ports towards the internet. The connection is made with an frp reverse tunnel:

- The swarm runs `frps` (server), attached to the `traefik-public` overlay network. It publishes only the
  authenticated frp port **7000** (TLS is enforced).
- The PC runs `frpc` (client) as an outbound docker container. It dials port 7000 and exposes local endpoints
  (loopback only) on the `traefik-public` overlay network — a single `frpc` container can carry any number of
  endpoints via multiple `[[proxies]]` blocks. Currently: FreeToken as **http://frps:1919**, LM Studio as
  **http://frps:1234**, and [chrome-relay](https://github.com/kiluazen/chrome-relay) as **http://frps:12122**.
- The proxied ports are never published to the host: only containers on the overlay network can reach them.

### Configuration

Store a shared secret in Github Secrets (or set it through an environment variable in the docker-compose file):

```bash
FRPS_TOKEN=<random string, e.g. from `openssl rand -hex 24`>
```

The same token goes into the PC's `~/.config/frpc/frpc.toml`:

```toml
serverAddr = "mydomain.com"
serverPort = 7000
auth.token = "<FRPS_TOKEN>"
transport.tls.enable = true
# Without this, one transient DNS failure at startup (e.g. systemd-resolved not
# ready yet) makes frpc exit for good — the container then looks "Up" (the image's
# keepalive wrapper) but no proxy is registered on frps.
loginFailExit = false

[[proxies]]
name = "freetoken"
type = "tcp"
localIP = "127.0.0.1"
localPort = 1919
remotePort = 1919

[[proxies]]
name = "lmstudio"
type = "tcp"
localIP = "127.0.0.1"
localPort = 1234
remotePort = 1234

[[proxies]]
name = "chrome-relay"
type = "tcp"
localIP = "127.0.0.1"
localPort = 12122
remotePort = 12122
```

### chrome-relay

[chrome-relay](https://github.com/kiluazen/chrome-relay) lets an agent control the PC's real, logged-in Chrome
(read pages, click, fill forms). Install it on the PC with `npm add -g chrome-relay && chrome-relay install`,
then load its extension from the Chrome Web Store. Its local HTTP bridge listens on `127.0.0.1:12122` with two
routes: `GET /ping` and `POST /call` with `{"name": "<tool>", "args": {...}}` (e.g. `get_windows_and_tabs`,
`chrome_navigate`, `chrome_read_page`, `chrome_click_element`).

> **Warning**
> The chrome-relay API has no authentication, and through the tunnel it is reachable by every container on the
> `traefik-public` network. Anything that can reach `frps:12122` can drive the logged-in
> browser session on the PC.

Run the client on the PC as a docker container (restarts and reconnects automatically):

```bash
docker run -d --name frpc --restart unless-stopped --network host \
  -v ~/.config/frpc/frpc.toml:/etc/frp/frpc.toml:ro \
  snowdreamtech/frpc:0.71.0-alpine
```

> **Note**
> When the PC is offline or asleep, the tunneled endpoints are unavailable.
>
> The `frps` image (`snowdreamtech/frps`) sets `KEEPALIVE=1`, so its default entrypoint ignores the container
> command — that is why the stack overrides the entrypoint to write the config from `$FRPS_TOKEN` itself.

## Bring the whole stack online

Start deploy on Github.
Or, copy the docker-compose.yml from this repository root, and install using "docker deploy" (after setting all the variables mentioned above).
Done.

## Test the registry user

```bash
curl https://myuser:mypassword@$REGISTRY_DOMAIN:5000/v2/_catalog
```
