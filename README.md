# Hiya, Mika here 👋

ICT student from the Netherlands who commits bad code to main (and occasionally good code, by accident).

Most of my time goes to backend work, game dev, self-hosting way too many things, and Minecraft servers.

### Homelab

| Category        | Running                                                    |
| --------------- | ---------------------------------------------------------- |
| Storage & files | TrueNAS, Nextcloud                                         |
| Media           | Jellyfin                                                   |
| Network         | Nginx Proxy Manager, Caddy, Pi-hole, WireGuard (wg-easy)   |
| Dev             | Gitea, MkDocs wiki                                         |
| Monitoring      | Uptime Kuma, Plausible Analytics, Homepage dashboard       |
| Games           | A pile of modded Minecraft servers in Docker               |

### Stuff I use

**Languages**

![Rust](https://img.shields.io/badge/Rust-000000?style=flat&logo=rust&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?style=flat&logo=dotnet&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat&logo=typescript&logoColor=white)
![Go](https://img.shields.io/badge/Go-00ADD8?style=flat&logo=go&logoColor=white)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=flat&logo=latex&logoColor=white)

**Frameworks & engines**

![Unity](https://img.shields.io/badge/Unity-000000?style=flat&logo=unity&logoColor=white)
![.NET](https://img.shields.io/badge/.NET-512BD4?style=flat&logo=dotnet&logoColor=white)
![Astro](https://img.shields.io/badge/Astro-BC52EE?style=flat&logo=astro&logoColor=white)
![Discord.js](https://img.shields.io/badge/Discord.js-5865F2?style=flat&logo=discord&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat&logo=postgresql&logoColor=white)

**DevOps & infra**

![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=flat&logo=githubactions&logoColor=white)
![Proxmox](https://img.shields.io/badge/Proxmox-E57000?style=flat&logo=proxmox&logoColor=white)
![TrueNAS](https://img.shields.io/badge/TrueNAS-0095D5?style=flat&logo=truenas&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat&logo=nginx&logoColor=white)
![Caddy](https://img.shields.io/badge/Caddy-1F88C0?style=flat&logo=caddy&logoColor=white)
![WireGuard](https://img.shields.io/badge/WireGuard-88171A?style=flat&logo=wireguard&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)

In practice that means Dockerfiles and compose stacks for everything, GitHub Actions pipelines that lint, test and build, images published to GHCR, and deploys with separate edge and production environments. A small example:
```mermaid
flowchart TB
    user([Internet / me])

    subgraph edge [Edge]
        direction LR
        proxy[Reverse proxy<br/>Nginx PM / Caddy]
        vpn[WireGuard]
        dns[Pi-hole DNS]
    end

    subgraph dev [Dev & CI/CD]
        direction LR
        gitea[Gitea] -- push triggers job --> runner[Self-hosted<br/>Gitea Actions runners]
    end

    subgraph external [External services]
        direction LR
        nextcloud[Nextcloud]
        jellyfin[Jellyfin]
        mc[Minecraft servers]
    end

    subgraph internal [Internal services]
        direction LR
        bots[Bots & websites]
        wiki[MkDocs wiki]
        homepage[Homepage]
        kuma[Uptime Kuma<br/>health checks on everything]
    end

    subgraph storage [Storage]
        truenas[(TrueNAS)]
    end

    user --> proxy
    user -. private access .-> vpn
    dns -.-> vpn
    proxy --> gitea
    proxy --> external
    vpn --> internal

    runner -- build & deploy --> internal
    runner -- build & deploy --> mc

    nextcloud -- file share --> truenas
    jellyfin -- media library --> truenas
    gitea -- repos & LFS --> truenas
```

### Also contributed to

- [MControlCenter](https://github.com/zardzul/MControlCenter): change MSI laptop settings on Linux
- [ictresearchmethods.nl](https://github.com/zardzul/ictresearchmethods.nl): research methods for design-oriented ICT research

---

<sub>To be continued...</sub>
