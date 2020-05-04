# Docker
```bash
docker run --name blocky -v /path/to/config.yml:/app/config.yml -p 4000:4000 -p 55555:55555/udp spx01/blocky
```

# Docker-compose
```yaml
version: "2.1"
services:
  blocky:
    image: spx01/blocky
    container_name: blocky
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "4000:4000/tcp" # Prometheus stats (if enabled).
    environment:
      - TZ=Europe/Berlin
    volumes:
      # config file
      - ./config.yml:/app/config.yml
      # write query logs in this directory. You can also use a volume
      - ./logs:/logs
```

# Advanced setup
## Grafana and Prometheus
To start blocky with Grafana and Prometheus, you can use this `docker-compose.yml`
```yml
version: "2.1"
services:
  blocky:
    image: spx01/blocky
    container_name: blocky
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "4000:4000/tcp" # Prometheus stats (if enabled).
    environment:
      - TZ=Europe/Berlin
    volumes:
      # config file
      - ./config.yml:/app/config.yml
      # write query logs in this directory. You can also use a volume.
      - ./logs:/logs
  # The below prometheus and grafana sections are optional.  It 
  # will setup a local instance of Prometheus and Grafana.  If 
  # the below is enabled, make sure to enable Prometheus stats 
  # in your blocky config.yml file and configure the Prometheus
  # yml file to correctly pull from blocky.
  prometheus:
    image: prom/prometheus
    container_name: prometheus
    restart: unless-stopped
    ports:
      - "9090:9090/tcp"
      - "9090:9090/udp"
    volumes:
      # config file
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
      # Persistent data. You can also use a volume.
      - ./prometheus/data:/prometheus
    depends_on:
      - blocky
  grafana:
    image: grafana/grafana
    container_name: grafana
    restart: unless-stopped
    ports:
      - "3000:3000/tcp"
    volumes:
      # config file
      - ./grafana/grafana.ini:/etc/grafana/grafana.ini
      # Persistent data. You can also use a volume.
      - ./grafana/data:/var/lib/grafana
    depends_on:
      - prometheus
    environment:
      - GF_INSTALL_PLUGINS=grafana-piechart-panel # Auto-install required piechart plugin.
```

## Write query logs to external storage
On Raspbery PI: It is recommended to write query logs to the external storage (HDD, NAS). Example `docker-compose.yml` to mount SAMBA share for query logs

```yaml
version: "2.1"
services:
  blocky:
    image: spx01/blocky
    container_name: blocky
    restart: unless-stopped
    ports:
      - "53:53/tcp"
      - "53:53/udp"
      - "4000:4000/tcp" # Prometheus stats (if enabled).
    environment:
      - TZ=Europe/Berlin
    volumes:
      # config file
      - ./config.yml:/app/config.yml
      # write query logs in this volume
      - queryLogs:/logs

volumes:
  queryLogs:
    driver: local
    driver_opts:
      type: cifs
      o: username=USER,password=PASSWORD,rw
      device: //NAS_HOSTNAME/blocky  
```