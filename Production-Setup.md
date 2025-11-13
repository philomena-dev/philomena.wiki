# Deploying Production

Setting Philomena up for production deployment is a bit more involved and will require some amount of manual work to do. **Do not run the development environment in production. It's insecure and not designed to be operated continuously.**

In production, Philomena runs in Kubernetes (also known as k8s). We are well aware of the sentiment of "Kubernetes is difficult/bad/overkill," but bear with us. Based on our experience from Philomena instances in production (such as [Derpibooru](https://derpibooru.org), [Furbooru](https://furbooru.org), and [Tantabus](https://tantabus.ai)), and the challenges faced deploying and updating these sites, we determined a more standardized, declarative, and "off the shelf" solution would be the best way to deploy Philomena.

We provide a [Helm chart repository](https://github.com/philomena-dev/charts) with everything you need to deploy Philomena to your Kubernetes cluster. This means everything you have to do in order to get Philomena up and running is to fill out some YAML files, and then run a couple of commands.

Before deploying, consider the following:

- What is your budget?
- What volume of posts and visits are you expecting?
- Do you intend to run Philomena long-term (for longer than 1 year)?
- Do you intend to modify Philomena and operate a fork of the software?

The answers to these questions will help inform your choice of deployment below.

## Minimal Deployment

**Prerequisites:**
- One server
   - At least 4 CPU cores
   - At least 8 GB RAM
     - 16 GB recommended for OpenSearch to function properly
   - At least 40 GB storage
     - Adjust this number based on the amount of content you wish to host
     - SSD is preferable to HDD, HDD is preferable to remote block storage
     - If you receive a high level of image traffic, HDD/block storage might become oversubscribed with requests

Notes:
- In general, a "bigger" server is better
- For minimal deployment, RAM is more important than CPU cores

Perfect for very small instances, such as those which do not intend to host more than a few thousand images for a small group of users. Also good for instances which run without a domain name, accessible by IP. 

> [!WARNING]
> This option leaves **no room for growth.** A substantial increase in the volume of posts or visitors may require a redeployment.

TODO: write the actual guide

## Recommended Deployment

**Overview**

In this configuration, three servers are used:
- App server (runs Philomena, OpenSearch, PostgreSQL, Valkey)
- Web server (runs Caddy, Nginx, and serves as web ingress)
- Proxy server (runs Go-Camo, Tinyproxy, and serves as web egress)

Instead of three distinct servers, you may opt to use one "big server" and use virtualization (such as via [qemu](https://www.qemu.org/) or by using a virtualization-focused operating system, such as [Proxmox](https://proxmox.com/en/)) to split it into 3 VMs. The "recommended setup" tutorial applies to both of these cases.

**Prerequisites:**
- The app server
   - At least 4 CPU cores
   - At least 8 GB RAM
     - 16 GB recommended for OpenSearch to function properly
   - At least 40 GB SSD
     - A cloud object storage provider is used to host image data in this deployment strategy (see below)
     - This is sized to hold database and search engine contents
- The web server
  - At least 2 CPU cores
  - At least 2 GB of RAM
    * 4 GB or more recommended for improving cache hit rates
  - At least 20 GB SSD 
    * Can be sized down, but cache hit rates may decrease
- The proxy server
  - At least 2 CPU cores
  - At least 2 GB of RAM   
- A website domain and separate image CDN domain
- An object storage bucket for images (we recommend [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/))
- (optional) Cloudflare or similar service, with the website domain proxied
   - DDoS protection will help keep your site operational against common denial-of-service vectors
   - Anti-bot features provide some protection against abusive crawlers
- (optional) An object storage bucket for redundant image storage (we recommend [Backblaze B2](https://www.backblaze.com/cloud-storage)]
- (optional) An object storage bucket for database backups (Backblaze B2 recommended)

Availability considerations:
- A separate image CDN domain is used to protect the website domain from being globally blocked if malicious files are uploaded or proxied through Go-Camo (this is a hazard inherent to the widely-used [Google Safe Browsing](https://en.wikipedia.org/wiki/Google_Safe_Browsing) list)
  - If this is not important to your threat model, the CDN domain could instead be organized as a subdomain of the website domain to save cost
- Each server should ideally live on a distinct ISP, to minimize fate-sharing in the event the servers are targeted by network-level attacks

TODO: write the actual guide