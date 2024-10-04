# Prometheus & Grafana

Create below docker-compose.yml file on your server, and start it with docker-compose up.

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
    ports:
      - "9090:9090"
    volumes:
      - /etc/prometheus:/config
      - prometheus-data:/prometheus
    restart: unless-stopped
    command:
         - "--config.file=/config/prometheus.yml"
         - "--enable-feature=remote-write-receiver"

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    restart: unless-stopped

  node_exporter:
    image: quay.io/prometheus/node-exporter:latest
    container_name: node_exporter
    command:
      - "--path.rootfs=/host"
    network_mode: host
    pid: host
    restart: unless-stopped
    volumes:
      - /:/host:ro,rslave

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


```


-----------//-------------

## Config files for Grafana Alerts

Uncomment below line:

ssl_mode = disable

-----------//-------------

Enable 2 step verification in your gmail account

-----------//-------------

SMTP Section

Adjust smtp section as below:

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

-----------//-------------

Install Node Exporter on iBlocker

apk add prometheus-node-exporter

Start it with: /usr/bin/node_exporter &

and check the metrics - htpp://localhost:9100/metrics

Declare the new target on your monitoring server in /etc/prometheus.yml.

Then add the start command to iBlocker crontab:

@reboot /usr/bin/node_exporter &

-----------//-------------


