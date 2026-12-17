# Self-Hosted Homelab Infrastructure

Produkční domácí server postavený na **Ubuntu Server 24.04 LTS** a **Docker Compose**. Slouží k self-hostingu klíčových osobních služeb – od síťového DNS filtrování a správy hesel přes synchronizaci poznámek až po zálohování fotografií, time-tracking a automatizaci chytré domácnosti.

## Architektura a síťový tok

Veškerý vzdálený přístup probíhá výhradně přes šifrovaný **Cloudflare Tunnel**. Na domácím routeru nejsou otevřené žádné příchozí porty (žádný port forwarding).

* **Ingress vrstva (`proxy-sit`):** sdílená externí Docker síť, která propojuje daemon `cloudflared` pouze se vstupními body jednotlivých aplikací
* **Backend vrstva (`internal` / `immich-internal`):** izolované bridge sítě pro databáze (PostgreSQL, Valkey/Redis), ML inference a interní API (Gotenberg), ke kterým nemá reverzní proxy přímý přístup
* **Host vrstva (`network_mode: host`):** AdGuard Home (přímá vazba na port 53 a zachování reálných IP adres klientů v lokální síti) a Home Assistant (mDNS a D-Bus pro objevování IoT zařízení)

```mermaid
graph TD
    User((Uživatel / Internet)) -->|HTTPS| CF[Cloudflare Edge & Zero Trust]
    CF -->|Šifrovaný tunel| CFD[cloudflared]

    subgraph Host [Ubuntu Server 24.04 LTS]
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
            AGH[AdGuard Home / DNS] <-->|Port 53 / LAN| LAN[Lokální síť]
            HA[Home Assistant] <-->|D-Bus / LAN| IOT[Lokální IoT zařízení]
        end
    end

```

## Provozované služby

| Služba | Popis | Síťová zóna | Klíčové komponenty |
| --- | --- | --- | --- |
| **AdGuard Home** | Lokální DNS server a blokování reklam/trackerů | `host` | Port 53 (DNS), perzistentní konfigurace a query logy |
| **Home Assistant** | Automatizace chytré domácnosti | `host` | Core kontejner, D-Bus integrace |
| **Vaultwarden** | Self-hosted správce hesel (Bitwarden API) | `proxy-sit` | Rust server, WebSockets, vypnutá veřejná registrace |
| **Immich** | Zálohování a správa fotografií s AI vyhledáváním | `proxy-sit` + `immich-internal` | PostgreSQL (`pgvectors`), Valkey, ML kontejner |
| **Obsidian LiveSync** | Real-time synchronizace znalostní báze | `proxy-sit` | Apache CouchDB |
| **Solidtime** | Time-tracking a fakturace projektů | `proxy-sit` + `internal` | Laravel (HTTP, worker, scheduler), PostgreSQL 15, Gotenberg |
| **Cloudflared** | Bezpečné tunelování bez otevřených portů | `proxy-sit` | Cloudflare Zero Trust daemon |

## Struktura repozitáře

Každý stack má vlastní izolovanou složku se svým `docker-compose.yml` a šablonou proměnných (`.env.example`). Kořenový `docker-compose.yml` je všechny propojuje přes direktivu `include:` pro snadnou hromadnou správu a aktualizace.

```text
homelab/
├── adguardhome/           # docker-compose.yml
├── cloudflared/           # docker-compose.yml + .env.example
├── homeassistant/         # docker-compose.yml
├── immich/                # docker-compose.yml + .env.example
├── obsidian-livesync/     # docker-compose.yml + .env.example
├── solidtime/             # docker-compose.yml + .env.example + laravel.env.example
├── vaultwarden/           # docker-compose.yml
├── docker-compose.yml     # Globální compose s include:
├── .gitignore
└── README.md

```

## Hardware a prostředí

* **zařízení:** Lenovo ThinkPad T520 (`4243G62`)
* **CPU:** Intel Core i5-2430M @ 2.40 GHz
* **RAM:** 4 GB DDR3
* **úložiště:** 500 GB HDD (Seagate Momentus `ST9500420AS`)
* **OS:** Ubuntu 24.04.5 LTS (`x86_64`)

## Bezpečnost a správa

* **Zero Open Ports:** žádná veřejná IPv4 adresa ani port forwarding na routeru; veškerý provoz prochází přes Cloudflare Zero Trust
* **Princip nejmenších oprávnění:** kontejnery běžící pod non-root UID/GID (např. `1000:1000` u Solidtime, `5984:5984` u CouchDB), vypnuté registrace nových uživatelů ve Vaultwardenu (`SIGNUPS_ALLOWED=false`)
* **Oddělení konfigurace:** citlivé údaje jsou uložené mimo Git v lokálních souborech `.env` a `laravel.env`; repozitář obsahuje pouze šablony `.env.example`

## Nasazení a aktualizace

1. Naklonuj repozitář a vytvoř sdílenou proxy síť:

```bash
git clone [https://github.com/ondrejdudacek/homelab.git](https://github.com/ondrejdudacek/homelab.git)
cd homelab
docker network create proxy-sit

```


2. V adresářích služeb, které vyžadují proměnné prostředí, zkopíruj šablony a doplň vlastní hodnoty:

```bash
cp cloudflared/.env.example cloudflared/.env
cp immich/.env.example immich/.env
cp obsidian-livesync/.env.example obsidian-livesync/.env
cp solidtime/.env.example solidtime/.env
cp solidtime/laravel.env.example solidtime/laravel.env
```


3. Spusť nebo aktualizuj celý homelab jedním příkazem z kořenové složky:

```bash
docker compose pull && docker compose up -d
```
