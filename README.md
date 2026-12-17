# Self-Hosted Homelab Infrastructure

Production home server running on **Ubuntu Server 24.04 LTS** and **Docker Compose**, hosted on a repurposed Lenovo ThinkPad T520. It provides self-hosted alternatives for essential personal services—including network-wide DNS ad-blocking, password management, note synchronization, photo backups, time tracking, and home automation.

## Architecture & Network Flow

All remote access is routed exclusively through an encrypted **Cloudflare Tunnel**. No inbound ports are open on the home router (zero port forwarding), eliminating direct exposure of the public IP address.

* **Ingress layer (`proxy-sit`):** shared external Docker network connecting the `cloudflared` daemon only to application entry points
* **Backend layer (`internal` / `immich-internal`):** isolated bridge networks for databases (PostgreSQL, Valkey/Redis), ML inference, and internal APIs (Gotenberg), preventing direct access from the reverse proxy
* **Host layer (`network_mode: host`):** AdGuard Home (direct port 53 binding and preservation of real LAN client IP addresses) and Home Assistant (mDNS and D-Bus integration for local IoT discovery)

```mermaid
graph TD
    User((User / Internet)) -->|HTTPS| CF[Cloudflare Edge & Zero Trust]
    CF -->|Encrypted Tunnel| CFD[cloudflared]

    subgraph Host [Ubuntu Server 24.04 LTS - ThinkPad T520]
        subgraph ProxyNet [Docker Network: proxy-sit]
            CFD --> IM[Immich Server]
            CFD --> ST[Solidtime App]
            CFD --> VW[Vaultwarden]
            CFD --> OLS[Obsidian LiveSync / CouchDB]
        end

        subgraph ImmichNet [Docker Network: immich-internal]
            IM --- IM_ML[Immich Machine Learning]
            IM --- IM_PG[(PostgreSQL + pgvectors)]
            IM --- IM_RD[(Valkey / Redis)]
        end

        subgraph SolidtimeNet [Docker Network: internal]
            ST --- ST_WK[Queue Worker & Scheduler]
            ST --- ST_PG[(PostgreSQL 15)]
            ST --- ST_GB[Gotenberg PDF Engine]
        end

        subgraph HostNet [Host Network Mode]
            AGH[AdGuard Home / DNS] <-->|Port 53 / LAN| LAN[Local Network]
            HA[Home Assistant] <-->|D-Bus / LAN| IOT[Local IoT Devices]
        end
    end

```

## Services

| Service | Purpose | Network Zone | Key Components |
| --- | --- | --- | --- |
| **AdGuard Home** | Network-wide DNS server and ad/tracker blocker | `host` | Port 53 (DNS), persistent config and query logs |
| **Home Assistant** | Smart home automation hub | `host` | Core container, D-Bus integration |
| **Vaultwarden** | Self-hosted password manager (Bitwarden API) | `proxy-sit` | Rust server, WebSockets, signups disabled |
| **Immich** | Photo and video backup with AI search | `proxy-sit` + `immich-internal` | PostgreSQL (`pgvectors`), Valkey, ML container |
| **Obsidian LiveSync** | Real-time knowledge base synchronization | `proxy-sit` | Apache CouchDB |
| **Solidtime** | Time tracking and project billing | `proxy-sit` + `internal` | Laravel (HTTP, worker, scheduler), PostgreSQL 15, Gotenberg |
| **Cloudflared** | Secure tunneling without open ports | `proxy-sit` | Cloudflare Zero Trust daemon |

## Repository Structure

Each stack lives in its own isolated directory with a dedicated `docker-compose.yml` and `.env.example` template. The root `docker-compose.yml` ties all stacks together using the `include:` directive for centralized management and updates.

```text
homelab/
├── adguardhome/           # docker-compose.yml
├── cloudflared/           # docker-compose.yml + .env.example
├── homeassistant/         # docker-compose.yml
├── immich/                # docker-compose.yml + .env.example
├── obsidian-livesync/     # docker-compose.yml + .env.example
├── solidtime/             # docker-compose.yml + .env.example + laravel.env.example
├── vaultwarden/           # docker-compose.yml
├── docker-compose.yml     # Root compose file using include:
├── .gitignore
└── README.md

```

## Hardware & Environment

* **Device:** Lenovo ThinkPad T520 (`4243G62`)
* **CPU:** Intel Core i5-2430M @ 2.40 GHz
* **RAM:** 4 GB DDR3
* **Storage:** 500 GB HDD (Seagate Momentus `ST9500420AS`)
* **OS:** Ubuntu 24.04.5 LTS (`x86_64`)

## Security & Management

* **Zero Open Ports:** no public IPv4 exposure or port forwarding on the router; all external traffic passes through Cloudflare Zero Trust
* **Least Privilege:** containers run under non-root UID/GID where applicable (e.g. `1000:1000` for Solidtime, `5984:5984` for CouchDB), with public signups disabled in Vaultwarden (`SIGNUPS_ALLOWED=false`)
* **Configuration Separation:** sensitive credentials remain outside Git in local `.env` and `laravel.env` files; the repository tracks only `.env.example` templates

## Deployment & Updates

1. Clone the repository and create the shared proxy network:

```bash
git clone [https://github.com/ondrejdudacek/homelab.git](https://github.com/ondrejdudacek/homelab.git)
cd homelab
docker network create proxy-sit

```


2. Copy the environment templates and fill in your own secrets:

```bash
cp cloudflared/.env.example cloudflared/.env
cp immich/.env.example immich/.env
cp obsidian-livesync/.env.example obsidian-livesync/.env
cp solidtime/.env.example solidtime/.env
cp solidtime/laravel.env.example solidtime/laravel.env

```


3. Start or update the entire homelab stack from the root directory:

```bash
docker compose pull && docker compose up -d

```
