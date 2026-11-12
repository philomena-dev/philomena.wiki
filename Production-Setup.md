# Deploying Philomena in Production

Running Philomena in production takes more effort than the development environment, and some of the setup is manual work.

> [!WARNING]
> **Never run the development environment in production.** It is insecure and not designed to run continuously.

## Choosing a deployment method

There are two supported ways to deploy Philomena:

| Method | Best for |
| --- | --- |
| **Docker Compose**, via [philomena-docker](https://github.com/philomena-dev/philomena-docker) | Most instances (**recommended**) |
| **Kubernetes (k8s)**, via [our Helm chart](https://github.com/philomena-dev/helm-charts) | Operators who run Kubernetes and want full control over their infrastructure |

Docker Compose is our all-in-one, "batteries included" experience, and it's the right choice for the vast majority of Philomena instances. A single script, `philomena.sh`, installs the site, keeps it updated, and backs it up. Scheduled jobs and daily database backups run in their own containers, so there's nothing to wire up on the host.

The Helm chart is for operators who want more control and are ready to manage their own infrastructure. It deploys the app, the database, the search engine and the scheduled jobs into a cluster you already have, and leaves everything around the cluster (servers, networking, the proxy in front) to you. In exchange, it offers maximum flexibility and better data redundancy.

### Choose Docker Compose if…

- You want an all-in-one, "batteries included" solution
- You want to run a Philomena instance with the least possible hassle
- You don't know Kubernetes (a perfectly fair and valid reason)
- You want to explore Philomena without much commitment

### Choose the Helm chart if…

- You already run a Kubernetes cluster, or plan to
- You want maximum flexibility
- You're prepared to bring your own infrastructure (we can't provide or plan it for you)
- You're comfortable with minimal hand-holding and few guard rails
- You want better data redundancy: continuous WAL archiving and point-in-time recovery for the database, instead of a nightly dump

## What to expect

Our setup guides assume you know at least the basics of Linux system administration, and the Helm chart's guide assumes you know your way around Kubernetes as well. If you don't know how to operate a Linux server, please find someone who does. The guides are written to be straightforward and beginner-friendly, but there will be rough edges that "copy the command, paste it into the terminal, hit Enter" won't solve.

Each deployment repository lists its exact requirements. The sections below give a general picture of what you'll need either way.

### Servers

For a site that's open to the public, we recommend **two servers**: a main server and a proxy server.

The **proxy server** is the only machine visitors and third parties ever talk to. It terminates TLS, serves and caches the CDN domain, proxies embedded external images, and makes every outgoing request the scraper needs. The **main server** holds the database and the application, and its address never appears anywhere. If the proxy server comes under attack, it can be replaced in minutes without touching any data.

Keep the main server off the public internet entirely. The Docker deployment does this by connecting the two servers over a WireGuard tunnel, so the main server has no open ports at all. With Kubernetes the tunnel is yours to build: the proxy server needs to reach the cluster's ingress controller, and nothing else needs to reach the cluster.

A **single server** works fine for a small, private, or evaluation site. The trade-off is that the address of the machine holding your data is public, and every fetch of a user-submitted URL comes from it. With the Docker deployment, you can add a proxy server later without reinstalling. The Helm chart can serve the site and the CDN domain straight from the cluster's ingress, so a proxy server can be added later there too.

**Main server** (or single server):

- **OS:** Debian 13 (trixie) or similar for Docker Compose, or any Kubernetes distribution for the Helm chart, on x86_64 or arm64
- **CPU:** at least 4 cores
- **RAM:** at least 16 GB
- **Storage:** at least 50 GB of SSD, NVMe recommended
  - If uploaded files are stored on the server rather than in object storage, add roughly 30 GB per 10,000 images
- **Network:** outgoing internet access

**Proxy server:**

- A small VPS: 2 CPU cores, 2 GB RAM, and about 20 GB of storage (most of it for the CDN cache)
- Preferably at a **different hosting provider** than the main server

Some larger deployments split the inbound proxy (the web server) and the outbound proxy (external images and scraper requests) onto separate machines, as Derpibooru and Furbooru do below. That takes a third, even smaller VPS.

### Domains

You'll need three hostnames: one for the site, one for the CDN, and one for proxied external images (e.g. `philomena.example`, `philomena-cdn.example` and `ext.philomena-cdn.example`). All three point at the proxy server, or at the single server.

Keeping the CDN on a domain separate from the site's protects your main site: if someone uploads a malicious file, the domain serving it can end up [globally blocked](https://en.wikipedia.org/wiki/Google_Safe_Browsing), and you'd rather that be the CDN domain than your whole site. If that isn't a concern for you, subdomains of the site's domain work too (e.g. `cdn.philomena.example` and `ext.philomena.example`).

Philomena always uses HTTPS in production, so your TLS certificate needs to cover all three hostnames.

### External services

**Required:**

- **A mail service** for account confirmations and password resets. Anything that accepts mail over SMTP works, whether it's your own mail server or a managed service such as [MXroute](https://mxroute.com). Pick one that doesn't add the sending client's address to outgoing mail, or your main server's address will end up in every message.
- **[hCaptcha](https://www.hcaptcha.com/) keys**
- **A [Tumblr API key](https://www.tumblr.com/docs/en/api/v2)**, used by the scraper
- **With the Helm chart: S3-compatible object storage** for uploaded files, such as Cloudflare R2. On Kubernetes every upload goes to a bucket; nothing is kept on a volume.

**Optional:**

- **With Docker Compose: S3-compatible object storage** for uploaded files. Without it, files are kept on the main server.
- **A second bucket at another provider**, such as Backblaze B2, that every upload is copied to
- **A DDoS protection service** such as Cloudflare in front of your domains

## But how are Derpibooru and Furbooru deployed?

Before this section influences your decisions, a word of caution.

These sites are run by a team that has spent the better part of a decade learning from its mistakes and stubbing its toes on every possible corner. They're a good benchmark to compare against, but because of their unique position they also run a lot of custom code that would be irrelevant to a typical Philomena deployment. **Please don't blindly copy what we do.** We built the Docker Compose deployment precisely so that others could have something with far less hassle than what we went through.

With that out of the way: **both sites run on Kubernetes, deployed with the Helm chart.** Their infrastructure is structured very similarly:

- **Main server:** one dedicated machine running a single-node Kubernetes (k8s) cluster. The Helm chart puts the app with its web sidecar, the background worker, the media processor, the scheduled jobs, PostgreSQL (through the [CloudNativePG](https://cloudnative-pg.io) operator), OpenSearch and Valkey on it. PostgreSQL and OpenSearch each have their own NVMe volume. Traefik is the ingress controller.
- **Proxy server:** a small VPS with Caddy in a simple Docker deployment. It terminates TLS, rate limits, and runs [Anubis](https://anubis.techaro.lol) against scrapers. It serves and caches the CDN domain straight from Cloudflare R2, without involving the app, and forwards everything else to the cluster's ingress controller. It knows nothing about Philomena releases: the site's own assets come from the web sidecar in the cluster.
- **Outbound proxy server:** tinyproxy and go-camo, also in Docker.

A request travels from the visitor to Cloudflare, to Caddy and Anubis on the proxy server, through the tunnel to Traefik, to the web sidecar, and finally to Philomena.

Releases are deployed with [Argo CD](https://argo-cd.readthedocs.io), and never automatically: a deploy is changing one image tag and pressing sync. The chart then checks whether the database can be upgraded, runs the migrations, and only afterwards rolls out the new version.

The servers are connected over [Tailscale](https://tailscale.com); the free plan is all we need. Every server is firewalled from the outside world. The main server accepts the proxy server on the ingress port, over the tunnel, and its operators on the Kubernetes API, and nothing else. The proxy server has exceptions for Cloudflare's IP ranges so that Cloudflare can reach it on port 443. We prefer IPv6 everywhere, but still keep an IPv4 stack because GitHub and ghcr.io don't support IPv6.

For storage and backups:

- Cloudflare R2 is the main image storage.
- Backblaze B2 holds a mirror of the image storage, along with the database backups: the WAL is archived continuously and a base backup is taken every night, which lets us restore the database to any moment of the last 30 days. Before every release that migrates, a named restore point is created, so an upgrade can be undone.
- The anonymized public database dumps are built in the cluster every night, uploaded to B2 and served by the proxy server.
- The search index is not backed up. It is rebuilt from the database.
- Backups and images are also regularly copied to the home servers of at least two site operators, so the site's data always lives on at least two physical drives.

## So how do I deploy Philomena?

Pick a method and follow its guide. Each one has a far more detailed walkthrough:

- [Docker Compose](https://github.com/philomena-dev/philomena-docker)
- [Kubernetes / Helm chart](https://github.com/philomena-dev/helm-charts)

If you get stuck, feel free to ask in the [philomena-docker discussions](https://github.com/philomena-dev/philomena-docker/discussions).

Good luck, and try to have some fun!
