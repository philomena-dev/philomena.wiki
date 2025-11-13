# Deploying Production

Setting Philomena up for production deployment is a bit more involved and will require some amount of manual work to do. **Do not run the development `docker compose` environment in production, it's not designed to be operated continuously.**

In production, Philomena runs in Kubernetes (also known as k8s). We are well aware that some of you might be screaming "but Kubernetes is so difficult/bad/overkill" at this point, but bear with us. Based on the experience Philomena developers gained from running their own Philomena instances in production environment (such as [Furbooru](https://furbooru.org), [Derpibooru](https://derpibooru.org), and [Tantabus](https://tantabus.ai)), and the challenges faced deploying and updating these sites, a more standardized, declarative, and "off the shelf" solution was determined to be the best way to deploy Philomena.

We provide a [Helm chart repository](https://github.com/philomena-dev/charts) with everything you need to deploy Philomena to your Kubernetes cluster. This means everything you have to do in order to get Philomena up and running is to fill out some YAML files, and then run a couple of commands. You will be walked through the process in great detail in each individual deployment guide.

Before deploying Philomena, please consider the following:

- What is your budget?
- What volume of posts and visits are you expecting?
- Do you intend to run Philomena long-term (for longer than 1 year)?
- Do you intend to modify Philomena and run custom images?

Depending on your answers, you may pick one of the following options for Philomena deployment:

## Minimal Deployment (not recommended)

**Prerequisites:**
- A server
   - At least 4 CPU cores
   - At least 8 GB RAM (16 GB recommended)
   - At least 40GB SSD (not HDD, adjust this number based on the amount of content you wish to host, reserve at least 40GB for system files)
- *Note: A "bigger" server is better, RAM is more important than CPU cores, the above values are the bare minimums required for the deployment to function at all.*

Perfect for very small instances, such as those which do not intend to host more than a few thousand posts for a small group of users. Also perfect for instances which run without a domain name, accessible by IP (we suggest using Tailscale in order to not expose your IP to the internet). For practical reasons, we advice against going with this option, as it leaves no room for growth, and any increase in the volume of posts or visitors will require

TODO: link

## Recommended Deployment

We recommend deploying using at least 3 servers:

- The app server (for running Philomena, OpenSearch, PostgreSQL, and so on)
- The web server (for running Caddy + Nginx & to serve as ingress)
- The proxy server (for running Go-Camo and Tinyproxy, to mask the real server's IP)

You may also opt to get one "big server" and use virtualization (such as via [qemu](https://www.qemu.org/) or by using a virtualization-centered OS, such as [Proxmox](https://proxmox.com/en/)) to split it into 3 VMs. Either way, the "recommended setup" tutorial applies to both of these cases.

**Prerequisites:**
- The app server
   - At least 4 CPU cores
   - At least 8 GB RAM (16 GB recommended)
   - At least 40 GB SSD
- The web server
  - At least 2 CPU cores
  - At least 2 GB of RAM (4 GB or more recommended)
  - At least 20 GB SSD
- The proxy server
  - At least 2 CPU cores
  - At least 2 GB of RAM (RAM matters less for this server)
  - At least 20 GB SSD
- A website domain
- An object storage bucket for images (we recommend [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/))
- (optional) Cloudflare or similar service, with the website domain added to it
   - The caching will help you save a ton of money on egress / operations in your object storage bucket
   - The Anti-DDoS will help keep your site operational, even if you ban that one guy
   - The Anti-Bot features will help against the relentless onslaught of AI scrapers
- (optional) An object storage bucket for image backups (we recommend [Backblaze B2](https://www.backblaze.com/cloud-storage)]
- (optional) An object storage bucket for database backups (Backblaze B2 recommended)

TODO: write the actual guide