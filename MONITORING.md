# Prometheus & Grafana

Install Docker on your server (192.168.178.78 in this example)
```
apk add docker
addgroup ${USER} docker
rc-update add docker default
service docker start
apk add docker-cli-compose
```

On your monitoring server, as root create below /etc/prometheus/docker-compose.yml file.

```
version: "3.4"

volumes:
  prometheus-data:
    driver: local
  grafana-data:
    driver: local

services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    environment:
     - TZ=Europe/Berlin
    ports:
      - "9090:9090"
    volumes:
      - /etc/prometheus:/config
      - prometheus-data:/prometheus
    restart: unless-stopped
    command:
         - "--config.file=/config/prometheus.yml"
         - "--log.level=debug"
         - "--web.enable-remote-write-receiver"

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    restart: unless-stopped
    environment:
     - TZ=Europe/Berlin

  node_exporter:
    image: quay.io/prometheus/node-exporter:latest
    container_name: node_exporter
    command:
      - "--path.rootfs=/"
    network_mode: host
    pid: host
    restart: unless-stopped
    volumes:
      - /:/rootfs:ro
    environment:
     - TZ=Europe/Berlin

  cadvisor:
     image: gcr.io/cadvisor/cadvisor:latest
     container_name: cadvisor
     ports:
        - 8080:8080
     volumes:
       - /:/rootfs:ro
       - /var/run:/var/run:rw
       - /sys:/sys:ro
       - /var/lib/docker/:/var/lib/docker:ro
       - /dev/disk/:/dev/disk:ro
     devices:
       - /dev/kmsg
     privileged: true
     restart: unless-stopped
     environment:
     - TZ=Europe/Berlin

```

Then create /etc/prometheus/prometheus.yml
```
global:
  scrape_interval:     15s # By default, scrape targets every 15 seconds.

  # Attach these labels to any time series or alerts when communicating with
  # external systems (federation, remote storage, Alertmanager).
  # external_labels:
  #  monitor: 'codelab-monitor'

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
   - job_name: 'prometheus'
    # Override the global default and scrape targets from this job every 5 seconds.
     scrape_interval: 5s
     static_configs:
      - targets: ['192.168.178.36:9090']

  # Example job for node_exporter
   - job_name: 'node_exporter'
     static_configs:
       - targets: ['192.168.178.36:9100', '192.168.178.33:9100', '192.168.178.32:9100', '192.168.178.27:9100', '192.168.178.161:9100', '192.168.178.141:9100', '192.168.178.21:9116', '192.168.178.200:9115', '192.168.178.30:9100', '192.168.178.28:9100', '192.168.178.32:9100', '192.168.178.61:9100']

  # Example job for cadvisor
   - job_name: 'cadvisor'
     static_configs:
       - targets: ['192.168.178.36:8080', '192.168.178.36:9100']

```
Replace 192.168.178.36 with your server IP and adjust accordingly the other IPs.

Start it via:  docker-compose up

-----------//-------------

## Config files for Grafana Alerts

Launch  **docker exec -it grafana bash**

and uncomment below line in /etc/grafana/grafana.ini:
```
ssl_mode = disable
```
Adjust below lines according to your settings:
```
host = smtp.gmail.com:465
user = your_ID@gmail.com
```
-----------//-------------

Enable 2 step verification in your gmail account, SMTP Section

Adjust smtp section as below:

```
[smtp]

enabled = true
host = smtp.gmail.com:465
user = your_ID@gmail.com
;;; If the password contains # or ; you have to wrap it with triple quotes. Ex """#password;"""
password = your_passw
from_address = admin@grafana.localhost
from_name = Grafana
;;; EHLO identity in SMTP dialog (defaults to instance_name)
ehlo_identity = dashboard.example.com
```

The Grafana alerts would be received by your_ID@gmail.com

-----------//-------------

## Install Node Exporter on iBlocker
```
apk add prometheus-node-exporter
```
Start it with: 
```
/usr/bin/node_exporter &
```
and check the metrics - htpp://localhost:9100/metrics

Declare the new target on your monitoring server in /etc/prometheus.yml.

Then add the start command to iBlocker crontab:
```
@reboot /usr/bin/node_exporter &
```
Add the iblocker_IP:9100 in /etc/prometheus/prometheus.yml at target section:
```
- targets: ['192.168.178.ab:9100', '192.168.178.cd:9100', 'iblocker_IP:9100']
```
Restart Grafana/Prometheus server:
```
docker-compose restart
```
The iBlocker would be visible in Grafana:

![](https://www.2transfer.eu/iblocker/camera/grafana.png)

![](https://www.2transfer.eu/iblocker/camera/hw.png)

![](https://www.2transfer.eu/iblocker/camera/cpu.png)

-----------//-------------

In case of "Error response from daemon: linux mounts: path / is mounted on / but it is not a shared or slave mount" use below command:
```
mount --make-rshared /
```
and relaunch 
```
docker-compose up -d
```

In case Prometheus "out of bounds error" and metrics in Grafana are not displayed:

```
docker exec -it prometheus sh
cd  data
rm -rf 0* wal/0* wal/checkpoint.0*
```

