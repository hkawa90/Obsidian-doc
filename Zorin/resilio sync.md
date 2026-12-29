```yaml
services:
  resilio-sync:
    image: lscr.io/linuxserver/resilio-sync:latest
    container_name: resilio-sync
    environment:
      - PUID=1000
      - PGID=1000
      - TZ=Asia/Tokyo
    volumes:
      - ./config:/config
      - ./downloads:/downloads
      - ./sync:/sync
    ports:
      - 8888:8888
      - 55555:55555
    restart: unless-stopped
```

```bash
docker compose up -d
```