## General
- Use [no-ip for the hostaname instead of an IP](https://www.noip.com/).
- Use [this](https://docs.kanboard.org/v1/admin/installation/) for server kanban stuff.
- [Awesome page](https://github.com/awesome-selfhosted/awesome-selfhosted)
- [r/selfhosted](https://www.reddit.com/r/selfhosted/)
- [r/HomeServer](https://www.reddit.com/r/HomeServer/)
    - [Ideas](https://www.reddit.com/r/HomeServer/comments/95bd8m/what_do_you_use_home_servers_for/)
- [r/homelab](https://www.reddit.com/r/homelab/)
- [Introduction to a Self Managed Life](https://wiki.futo.org/index.php/Introduction_to_a_Self_Managed_Life:_a_13_hour_%26_28_minute_presentation_by_FUTO_software)

## Uses
- FTP Server
- Streaming
- Local git server
    - Gitea
- OpenVPN
- Bookstack?
- Minecraft server
- Docker containers
    - [LocalAI](https://hub.docker.com/r/localai/localai)

## Software
- Use [Proxmox](https://www.proxmox.com/en/products/proxmox-virtual-environment/get-started) for the OS.
- Use Open Media Vault in one VM
- Another VM for Docker.
    - In this Docker VM it can have multiple media apps like,

| Category            | App                                  | Purpose                                          |
| ------------------- | ------------------------------------ | ------------------------------------------------ |
| **Media Server**    | **Jellyfin**                         | Your core media server                           |
| **Indexers**        | Sonarr / Radarr / Lidarr             | Auto-download TV/movies/music                    |
| **Downloaders**     | qBittorrent / Transmission / SABnzbd | Actually downloads the files                     |
| **Subtitles**       | Bazarr                               | Auto-download subtitles                          |
| **Metadata**        | Tautulli                             | Track usage / stats of Jellyfin                  |
| **Reverse Proxy**   | Nginx Proxy Manager / Traefik        | Easily manage access + HTTPS                     |
| **Monitoring**      | Glances / Netdata                    | System monitoring inside the VM                  |
| **File Management** | File Browser / Midnight Commander    | Web UI to browse files in the container or mount |
| **UI Tools**        | Portainer                            | Visual Docker container manager                  |

## Hardware
- [Beelink](https://www.amazon.com/gp/product/B0CKR4V8PJ?ie=UTF8&linkCode=sl1&tag=dreamsof02-20&linkId=1cb8ede6e90946adcf4e677d09bf65e5&language=en_US&ref_=as_li_ss_tl&th=1)
- Lenovo Thinkpad?
- Office PC?