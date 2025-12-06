# Prometheus & Grafana & Prometheus-node-exporter 

Are installed by installation script and file /etc/prometheus/prometheus.yml is created. Replace ```192.168.178``` with your NW segment in targets list.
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
  - job_name: "cadvisor"
    static_configs:
          - targets:  [ "172.25.1.1:8080", "172.25.1.1:9100" ]

  - job_name: "prometheus"

    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
          - targets: ["localhost:9090", '192.168.178.21:9116', '192.168.178.200:9115' ]
          - targets: [ "192.168.178.1:9100", "192.168.178.2:9100", "192.168.178.3:9100", "192.168.178.4:9100", "192.168.178.5:9100", "192.168.178.6:9100", "192.168.178.7:9100", "192.168.178.8:9100", "192.168.178.9:9100" ]
          - targets: [ "192.168.178.10:9100", "192.168.178.11:9100", "192.168.178.12:9100", "192.168.178.13:9100", "192.168.178.14:9100", "192.168.178.15:9100", "192.168.178.16:9100", "192.168.178.17:9100", "192.168.178.18:9100", "192.168.178.19:9100" ]
          - targets: [ "192.168.178.20:9100", "192.168.178.21:9100", "192.168.178.22:9100", "192.168.178.23:9100", "192.168.178.24:9100", "192.168.178.25:9100", "192.168.178.26:9100", "192.168.178.27:9100", "192.168.178.28:9100", "192.168.178.29:9100" ]
          - targets: [ "192.168.178.30:9100", "192.168.178.31:9100", "192.168.178.32:9100", "192.168.178.33:9100", "192.168.178.34:9100", "192.168.178.35:9100", "192.168.178.36:9100", "192.168.178.37:9100", "192.168.178.38:9100", "192.168.178.39:9100" ]
          - targets: [ "192.168.178.40:9100", "192.168.178.41:9100", "192.168.178.42:9100", "192.168.178.43:9100", "192.168.178.44:9100", "192.168.178.45:9100", "192.168.178.46:9100", "192.168.178.47:9100", "192.168.178.48:9100", "192.168.178.49:9100" ]
          - targets: [ "192.168.178.50:9100", "192.168.178.51:9100", "192.168.178.52:9100", "192.168.178.53:9100", "192.168.178.54:9100", "192.168.178.55:9100", "192.168.178.56:9100", "192.168.178.57:9100", "192.168.178.58:9100", "192.168.178.59:9100" ]
          - targets: [ "192.168.178.60:9100", "192.168.178.61:9100", "192.168.178.62:9100", "192.168.178.63:9100", "192.168.178.64:9100", "192.168.178.65:9100", "192.168.178.66:9100", "192.168.178.67:9100", "192.168.178.68:9100", "192.168.178.69:9100" ]
          - targets: [ "192.168.178.70:9100", "192.168.178.71:9100", "192.168.178.72:9100", "192.168.178.73:9100", "192.168.178.74:9100", "192.168.178.75:9100", "192.168.178.76:9100", "192.168.178.77:9100", "192.168.178.78:9100", "192.168.178.79:9100" ]
          - targets: [ "192.168.178.80:9100", "192.168.178.81:9100", "192.168.178.82:9100", "192.168.178.83:9100", "192.168.178.84:9100", "192.168.178.85:9100", "192.168.178.86:9100", "192.168.178.87:9100", "192.168.178.88:9100", "192.168.178.89:9100" ]
          - targets: [ "192.168.178.90:9100", "192.168.178.91:9100", "192.168.178.92:9100", "192.168.178.93:9100", "192.168.178.94:9100", "192.168.178.95:9100", "192.168.178.96:9100", "192.168.178.97:9100", "192.168.178.98:9100", "192.168.178.99:9100" ]
          - targets: [ "192.168.178.100:9100", "192.168.178.101:9100", "192.168.178.102:9100", "192.168.178.103:9100", "192.168.178.104:9100", "192.168.178.105:9100", "192.168.178.106:9100", "192.168.178.107:9100", "192.168.178.108:9100", "192.168.178.109:9100" ]
          - targets: [ "192.168.178.110:9100", "192.168.178.111:9100", "192.168.178.112:9100", "192.168.178.113:9100", "192.168.178.114:9100", "192.168.178.115:9100", "192.168.178.116:9100", "192.168.178.117:9100", "192.168.178.118:9100", "192.168.178.119:9100" ]
          - targets: [ "192.168.178.120:9100", "192.168.178.121:9100", "192.168.178.122:9100", "192.168.178.123:9100", "192.168.178.124:9100", "192.168.178.125:9100", "192.168.178.126:9100", "192.168.178.127:9100", "192.168.178.128:9100", "192.168.178.129:9100" ]
          - targets: [ "192.168.178.130:9100", "192.168.178.131:9100", "192.168.178.132:9100", "192.168.178.133:9100", "192.168.178.134:9100", "192.168.178.135:9100", "192.168.178.136:9100", "192.168.178.137:9100", "192.168.178.138:9100", "192.168.178.139:9100" ]
          - targets: [ "192.168.178.140:9100", "192.168.178.141:9100", "192.168.178.142:9100", "192.168.178.143:9100", "192.168.178.144:9100", "192.168.178.145:9100", "192.168.178.146:9100", "192.168.178.147:9100", "192.168.178.148:9100", "192.168.178.149:9100" ]
          - targets: [ "192.168.178.150:9100", "192.168.178.151:9100", "192.168.178.152:9100", "192.168.178.153:9100", "192.168.178.154:9100", "192.168.178.155:9100", "192.168.178.156:9100", "192.168.178.157:9100", "192.168.178.158:9100", "192.168.178.159:9100" ]
          - targets: [ "192.168.178.160:9100", "192.168.178.161:9100", "192.168.178.162:9100", "192.168.178.163:9100", "192.168.178.164:9100", "192.168.178.165:9100", "192.168.178.166:9100", "192.168.178.167:9100", "192.168.178.168:9100", "192.168.178.169:9100" ]
          - targets: [ "192.168.178.170:9100", "192.168.178.171:9100", "192.168.178.172:9100", "192.168.178.173:9100", "192.168.178.174:9100", "192.168.178.175:9100", "192.168.178.176:9100", "192.168.178.177:9100", "192.168.178.178:9100", "192.168.178.179:9100" ]
          - targets: [ "192.168.178.180:9100", "192.168.178.181:9100", "192.168.178.182:9100", "192.168.178.183:9100", "192.168.178.184:9100", "192.168.178.185:9100", "192.168.178.186:9100", "192.168.178.187:9100", "192.168.178.188:9100", "192.168.178.189:9100" ]
          - targets: [ "192.168.178.190:9100", "192.168.178.191:9100", "192.168.178.192:9100", "192.168.178.193:9100", "192.168.178.194:9100", "192.168.178.195:9100", "192.168.178.196:9100", "192.168.178.197:9100", "192.168.178.198:9100", "192.168.178.199:9100" ]
          - targets: [ "192.168.178.200:9100", "192.168.178.201:9100", "192.168.178.202:9100", "192.168.178.203:9100", "192.168.178.204:9100", "192.168.178.205:9100", "192.168.178.206:9100", "192.168.178.207:9100", "192.168.178.208:9100", "192.168.178.209:9100" ]
          - targets: [ "192.168.178.210:9100", "192.168.178.211:9100", "192.168.178.212:9100", "192.168.178.213:9100", "192.168.178.214:9100", "192.168.178.215:9100", "192.168.178.216:9100", "192.168.178.217:9100", "192.168.178.218:9100", "192.168.178.219:9100" ]
          - targets: [ "192.168.178.220:9100", "192.168.178.221:9100", "192.168.178.222:9100", "192.168.178.223:9100", "192.168.178.224:9100", "192.168.178.225:9100", "192.168.178.226:9100", "192.168.178.227:9100", "192.168.178.228:9100", "192.168.178.229:9100" ]
          - targets: [ "192.168.178.230:9100", "192.168.178.231:9100", "192.168.178.232:9100", "192.168.178.233:9100", "192.168.178.234:9100", "192.168.178.235:9100", "192.168.178.236:9100", "192.168.178.237:9100", "192.168.178.238:9100", "192.168.178.239:9100" ]
          - targets: [ "192.168.178.240:9100", "192.168.178.241:9100", "192.168.178.242:9100", "192.168.178.243:9100", "192.168.178.244:9100", "192.168.178.245:9100", "192.168.178.246:9100", "192.168.178.247:9100", "192.168.178.248:9100", "192.168.178.249:9100" ]
          - targets: [ "192.168.178.250:9100", "192.168.178.251:9100", "192.168.178.252:9100", "192.168.178.253:9100", "192.168.178.254:9100", "192.168.178.255:9100" ]
```
Grafana is accessible via http://172.25.1.1:3000.

User could login with admin/admin and add the Prometheus as datasource and http://172.25.1.1:9090 as connection.

User should replace ```192.168.178``` with his network segment.

-----------//-------------

## Config files for Grafana Alerts

Uncomment below line in /etc/grafana.ini:
```
ssl_mode = disable
```
Adjust below lines according to your settings (SMTP section):
```
host = smtp.gmail.com:465
user = your_ID@gmail.com
```
-----------//-------------

Enable 2 step verification in your gmail account, then use App Password (Google) to generate a password.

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
Restart Grafana servcice: ```rc-service grafana restart```

The Grafana alerts would be send via your_ID@gmail.com

-----------//-------------

## Install Node Exporter on Linux host
```
apk add prometheus-node-exporter

rc-update add node-exporter 

```
Start it with: 
```
rc-service node-exporter start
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

or add below lines in your ```docker-compose file```:

```
 node-exporter:
    privileged: true
    image: prom/node-exporter
    container_name: node-exporter
    restart: always
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - "--path.procfs=/host/proc"
      - "--path.sysfs=/host/sys"
      - "--collector.filesystem.ignored-mount-points"
      - "^/(rootfs/)?(dev|etc|host|proc|run|sys|volume1)($$|/)"
```
-----------//-------------
## Install Node Exporter on Windows host

Node exporter:
https://github.com/prometheus-community/windows_exporter/releases

https://github.com/prometheus/node_exporter/releases/

- check the port in msiexec command - it is probably 9115, and that should be declared in Grafana Server at targets section from /etc/prometheus/prometheus.yml

```
msiexec /i windows_exporter-0.25.1-amd64.msi  ENABLED_COLLECTORS="ad,adfs,cache,cpu,cpu_info,cs,container,dfsr,dhcp,dns,fsrmquota,iis,logical_disk,logon,memory,msmq,mssql,netframework_clrexceptions,netframework_clrinterop,netframework_clrjit,netframework_clrloading,netframework_clrlocksandthreads,netframework_clrmemory,netframework_clrremoting,netframework_clrsecurity,net,os,process,remote_fx,service,tcp,time,vmware" TEXTFILE_DIR="C:\Users\User\Documents\node_exporter" LISTEN_PORT="9182"
```

- load in Browser http://windpws_IP:9115 and health should be OK, and metrics available

-----------//-------------

## Grafana Alert rule

**CPU ALERT:**

Example of CPU usage alert query: ```((node_memory_MemTotal_bytes{} - node_memory_MemFree_bytes{} - node_memory_Buffers_bytes{} -node_memory_Cached_bytes{}) / node_memory_MemTotal_bytes{}) * 100```

Expression B: Input A, Function Last, Mode Strict.

Expression C: Input B, Is Above 80.

Then an email would be sent when CPU usage is higher than 80 %.


**Memory Alert:**

Example of CPU memory alert query: ```((node_memory_MemTotal_bytes{} - node_memory_MemFree_bytes{} - node_memory_Buffers_bytes{} -node_memory_Cached_bytes{}) / node_memory_MemTotal_bytes{}) * 100```

Expression B: Input A, Function Last, Mode Strict.

Expression C: Input B, Is Above 30.

Then an email would be sent when Memory usage is higher than 30 %.



-----------//-------------
