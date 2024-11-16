# Prometheus & Grafana & Prometheus-node-exporter 

Are installed by installation script and file /etc/prometheus/prometheus.yml is created:
```
# my global config
global:
  scrape_interval: 15s # Set the scrape interval to every 15 seconds. Default is every 1 minute.
  evaluation_interval: 15s # Evaluate rules every 15 seconds. The default is every 1 minute.
  # scrape_timeout is set to the global default (10s).

# Alertmanager configuration
alerting:
  alertmanagers:
    - static_configs:
        - targets: ["172.25.1.1:9090"]
          # - alertmanager:9093

# Load rules once and periodically evaluate them according to the global 'evaluation_interval'.
rule_files:
  # - "first_rules.yml"
  # - "second_rules.yml"

# A scrape configuration containing exactly one endpoint to scrape:
# Here it's Prometheus itself.
scrape_configs:
  # The job name is added as a label job=<job_name> to any timeseries scraped from this config.
  - job_name: "prometheus"

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ["localhost:9090", "172.25.1.1:9100"]

```
Grafana is accessible via http://172.25.1.1:3000.

User could login with admin/admin and add the Prometheus as datasource and http://172.25.1.1:9090 as connection.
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

## Install Node Exporter on Linux host
```
apk add prometheus-node-exporter
```
Start it with: 
```
/usr/bin/node_exporter &
```
and check the metrics - htpp://localhost:9100/metrics

Declare the new target on your monitoring server in /etc/ürometheus/prometheus.yml.

Then add the start command to Linux host crontab:
```
@reboot /usr/bin/node_exporter &
```
Add the iblocker_IP:9100 in /etc/prometheus/prometheus.yml at target section:
```
- targets: ['192.168.178.ab:9100', '192.168.178.cd:9100', 'iblocker_IP:9100']
```
The Linux host would be visible in Grafana:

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

