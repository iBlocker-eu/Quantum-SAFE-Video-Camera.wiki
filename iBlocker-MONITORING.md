# Prometheus & Grafana & Prometheus-node-exporter & Blackbox Exporter

User can install the Docker image iblocker/monitor:v2.0.4 via below docker-compose.yml:

```
services:
  monitor:
    image: iblocker/monitor:v2.0.4
    container_name: monitor
    privileged: true
    ports:
      - "9090:9090"
      - "3000:3000"
      - "9090:9090"
      - "9100:9100"
      - "9115:9115"
    volumes:
      - /opt/IB/grafana.ini:/etc/grafana.ini
      - /opt/IB/prometheus.yml:/etc/prometheus/prometheus.yml
      - /opt/IB/blackbox.yml:/etc/prometheus/blackbox.yml
      - /sys/fs/cgroup:/rootfs/sys/fs/cgroup
      - /etc/localtime:/etc/localtime:ro
      - /etc/timezone:/etc/timezone:ro
    restart: unless-stopped
    uts: host    
    logging:
      options: 
        max-size: "100m"
    command:
    - "--config.file=/config/prometheus.yml"
    - "--enable-feature=remote-write-receiver"
    - "hostname"
    entrypoint: "./docker-entrypoint.sh
```



Then he has to configure the below files (which should be copied in /opt/IB):

- prometheus.yml (replace 172.25.1.1 with your IP address, and 192.168.178 with your range. The same for the second IP range 172.25.1).
User needs also to replace yoursite.eu, your_siteX.com:port with his endpoints (without http or https).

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
          - targets: ["localhost:9090", "172.25.1.1:9100", "localhost:9100"]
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
          - targets: [ "172.25.1.1:9100", "172.25.1.2:9100", "172.25.1.3:9100", "172.25.1.4:9100", "172.25.1.5:9100", "172.25.1.6:9100", "172.25.1.7:9100", "172.25.1.8:9100", "172.25.1.9:9100" ]
          - targets: [ "172.25.1.10:9100", "172.25.1.11:9100", "172.25.1.12:9100", "172.25.1.13:9100", "172.25.1.14:9100", "172.25.1.15:9100", "172.25.1.16:9100", "172.25.1.17:9100", "172.25.1.18:9100", "172.25.1.19:9100" ]
          - targets: [ "172.25.1.20:9100", "172.25.1.21:9100", "172.25.1.22:9100", "172.25.1.23:9100", "172.25.1.24:9100", "172.25.1.25:9100", "172.25.1.26:9100", "172.25.1.27:9100", "172.25.1.28:9100", "172.25.1.29:9100" ]
          - targets: [ "172.25.1.30:9100", "172.25.1.31:9100", "172.25.1.32:9100", "172.25.1.33:9100", "172.25.1.34:9100", "172.25.1.35:9100", "172.25.1.36:9100", "172.25.1.37:9100", "172.25.1.38:9100", "172.25.1.39:9100" ]
          - targets: [ "172.25.1.40:9100", "172.25.1.41:9100", "172.25.1.42:9100", "172.25.1.43:9100", "172.25.1.44:9100", "172.25.1.45:9100", "172.25.1.46:9100", "172.25.1.47:9100", "172.25.1.48:9100", "172.25.1.49:9100" ]
          - targets: [ "172.25.1.50:9100", "172.25.1.51:9100", "172.25.1.52:9100", "172.25.1.53:9100", "172.25.1.54:9100", "172.25.1.55:9100", "172.25.1.56:9100", "172.25.1.57:9100", "172.25.1.58:9100", "172.25.1.59:9100" ]
          - targets: [ "172.25.1.60:9100", "172.25.1.61:9100", "172.25.1.62:9100", "172.25.1.63:9100", "172.25.1.64:9100", "172.25.1.65:9100", "172.25.1.66:9100", "172.25.1.67:9100", "172.25.1.68:9100", "172.25.1.69:9100" ]
          - targets: [ "172.25.1.70:9100", "172.25.1.71:9100", "172.25.1.72:9100", "172.25.1.73:9100", "172.25.1.74:9100", "172.25.1.75:9100", "172.25.1.76:9100", "172.25.1.77:9100", "172.25.1.78:9100", "172.25.1.79:9100" ]
          - targets: [ "172.25.1.80:9100", "172.25.1.81:9100", "172.25.1.82:9100", "172.25.1.83:9100", "172.25.1.84:9100", "172.25.1.85:9100", "172.25.1.86:9100", "172.25.1.87:9100", "172.25.1.88:9100", "172.25.1.89:9100" ]
          - targets: [ "172.25.1.90:9100", "172.25.1.91:9100", "172.25.1.92:9100", "172.25.1.93:9100", "172.25.1.94:9100", "172.25.1.95:9100", "172.25.1.96:9100", "172.25.1.97:9100", "172.25.1.98:9100", "172.25.1.99:9100" ]
          - targets: [ "172.25.1.100:9100", "172.25.1.101:9100", "172.25.1.102:9100", "172.25.1.103:9100", "172.25.1.104:9100", "172.25.1.105:9100", "172.25.1.106:9100", "172.25.1.107:9100", "172.25.1.108:9100", "172.25.1.109:9100" ]
          - targets: [ "172.25.1.110:9100", "172.25.1.111:9100", "172.25.1.112:9100", "172.25.1.113:9100", "172.25.1.114:9100", "172.25.1.115:9100", "172.25.1.116:9100", "172.25.1.117:9100", "172.25.1.118:9100", "172.25.1.119:9100" ]
          - targets: [ "172.25.1.120:9100", "172.25.1.121:9100", "172.25.1.122:9100", "172.25.1.123:9100", "172.25.1.124:9100", "172.25.1.125:9100", "172.25.1.126:9100", "172.25.1.127:9100", "172.25.1.128:9100", "172.25.1.129:9100" ]
          - targets: [ "172.25.1.130:9100", "172.25.1.131:9100", "172.25.1.132:9100", "172.25.1.133:9100", "172.25.1.134:9100", "172.25.1.135:9100", "172.25.1.136:9100", "172.25.1.137:9100", "172.25.1.138:9100", "172.25.1.139:9100" ]
          - targets: [ "172.25.1.140:9100", "172.25.1.141:9100", "172.25.1.142:9100", "172.25.1.143:9100", "172.25.1.144:9100", "172.25.1.145:9100", "172.25.1.146:9100", "172.25.1.147:9100", "172.25.1.148:9100", "172.25.1.149:9100" ]
          - targets: [ "172.25.1.150:9100", "172.25.1.151:9100", "172.25.1.152:9100", "172.25.1.153:9100", "172.25.1.154:9100", "172.25.1.155:9100", "172.25.1.156:9100", "172.25.1.157:9100", "172.25.1.158:9100", "172.25.1.159:9100" ]
          - targets: [ "172.25.1.160:9100", "172.25.1.161:9100", "172.25.1.162:9100", "172.25.1.163:9100", "172.25.1.164:9100", "172.25.1.165:9100", "172.25.1.166:9100", "172.25.1.167:9100", "172.25.1.168:9100", "172.25.1.169:9100" ]
          - targets: [ "172.25.1.170:9100", "172.25.1.171:9100", "172.25.1.172:9100", "172.25.1.173:9100", "172.25.1.174:9100", "172.25.1.175:9100", "172.25.1.176:9100", "172.25.1.177:9100", "172.25.1.178:9100", "172.25.1.179:9100" ]
          - targets: [ "172.25.1.180:9100", "172.25.1.181:9100", "172.25.1.182:9100", "172.25.1.183:9100", "172.25.1.184:9100", "172.25.1.185:9100", "172.25.1.186:9100", "172.25.1.187:9100", "172.25.1.188:9100", "172.25.1.189:9100" ]
          - targets: [ "172.25.1.190:9100", "172.25.1.191:9100", "172.25.1.192:9100", "172.25.1.193:9100", "172.25.1.194:9100", "172.25.1.195:9100", "172.25.1.196:9100", "172.25.1.197:9100", "172.25.1.198:9100", "172.25.1.199:9100" ]
          - targets: [ "172.25.1.200:9100", "172.25.1.201:9100", "172.25.1.202:9100", "172.25.1.203:9100", "172.25.1.204:9100", "172.25.1.205:9100", "172.25.1.206:9100", "172.25.1.207:9100", "172.25.1.208:9100", "172.25.1.209:9100" ]
          - targets: [ "172.25.1.210:9100", "172.25.1.211:9100", "172.25.1.212:9100", "172.25.1.213:9100", "172.25.1.214:9100", "172.25.1.215:9100", "172.25.1.216:9100", "172.25.1.217:9100", "172.25.1.218:9100", "172.25.1.219:9100" ]
          - targets: [ "172.25.1.220:9100", "172.25.1.221:9100", "172.25.1.222:9100", "172.25.1.223:9100", "172.25.1.224:9100", "172.25.1.225:9100", "172.25.1.226:9100", "172.25.1.227:9100", "172.25.1.228:9100", "172.25.1.229:9100" ]
          - targets: [ "172.25.1.230:9100", "172.25.1.231:9100", "172.25.1.232:9100", "172.25.1.233:9100", "172.25.1.234:9100", "172.25.1.235:9100", "172.25.1.236:9100", "172.25.1.237:9100", "172.25.1.238:9100", "172.25.1.239:9100" ]
          - targets: [ "172.25.1.240:9100", "172.25.1.241:9100", "172.25.1.242:9100", "172.25.1.243:9100", "172.25.1.244:9100", "172.25.1.245:9100", "172.25.1.246:9100", "172.25.1.247:9100", "172.25.1.248:9100", "172.25.1.249:9100" ]
          - targets: [ "172.25.1.250:9100", "172.25.1.251:9100", "172.25.1.252:9100", "172.25.1.253:9100", "172.25.1.254:9100", "172.25.1.255:9100" ]

  - job_name: "blackbox" # To get metrics about the exporter itself
    metrics_path: /metrics
    static_configs:
         - targets:
            - "localhost:9115"   # For Windows and macOS replace with - host.docker.internal:9115

  - job_name: "tcp" # To get metrics about the exporter’s targets
    scrape_timeout: 15s
    scrape_interval: 15s
    metrics_path: /probe
    params:
         module: [tcp_connect]
    static_configs:
        - targets:
           - yoursite.eu   # Target to probe with http
           - your_site1.com:port   # Target to probe with https
           - your_site2.com:port # Target to probe with http on port port
    relabel_configs:
        - source_labels: [__address__]
          target_label: __param_target
        - source_labels: [__param_target]
          target_label: instance
        - target_label: __address__
          replacement: localhost:9115  # The blackbox exporter’s real hostname:port. For Windows and macOS replace with - host.docker.internal:9115

  - job_name: 'selfsigned'
    metrics_path: /probe
    params:
      module: [tcp_connect]  
    static_configs:
      - targets:
        - your_site4.com:port
    relabel_configs:
      - source_labels: [__param_target]
        target_label: target
      - target_label: __param_module
      - target_label: job
        replacement: localhost:9115

```
-----------//-------------

- blackbox.yml
 
```
modules:
  http_2xx:
    prober: http
    http:
      preferred_ip_protocol: "ip4"
  http_post_2xx:
    prober: http
    http:
      method: POST
  tcp_connect:
    prober: tcp
  pop3s_banner:
    prober: tcp
    tcp:
      query_response:
      - expect: "^+OK"
      tls: true
      tls_config:
        insecure_skip_verify: false
  grpc:
    prober: grpc
    grpc:
      tls: true
      preferred_ip_protocol: "ip4"
  grpc_plain:
    prober: grpc
    grpc:
      tls: false
      service: "service1"
  ssh_banner:
    prober: tcp
    tcp:
      query_response:
      - expect: "^SSH-2.0-"
      - send: "SSH-2.0-blackbox-ssh-check"
  ssh_banner_extract:
    prober: tcp
    timeout: 5s
    tcp:
      query_response:
      - expect: "^SSH-2.0-([^ -]+)(?: (.*))?$"
        labels:
        - name: ssh_version
          value: "${1}"
        - name: ssh_comments
          value: "${2}"
  irc_banner:
    prober: tcp
    tcp:
      query_response:
      - send: "NICK prober"
      - send: "USER prober prober prober :prober"
      - expect: "PING :([^ ]+)"
        send: "PONG ${1}"
      - expect: "^:[^ ]+ 001"
  icmp:
    prober: icmp
  icmp_ttl5:
    prober: icmp
    timeout: 5s
    icmp:
      ttl: 5
```


## Config file for Grafana Alerts

Uncomment below line in /opt/IB/grafana.ini:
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
;;; If the password contains # or ; you have to wrap it with triple quotes. Ex """#password;*##"""
password = """your password"""
from_address = admin@grafana.localhost
from_name = Grafana
;;; EHLO identity in SMTP dialog (defaults to instance_name)
ehlo_identity = dashboard.example.com
```
Restart container ```docker-compose restart monitor```

The Grafana alerts would be send via your_ID@gmail.com

-----------//-------------

After ```docker-compose monitor restart``` load in browser http://your_IP:3000 and login with admnin/admin, go to Connections->Data Sources and add Prometheus as data source (http://localhost:9090), then press ```Save & Test``` button:

![](https://www.2transfer.eu/iblocker/camera/datasource.PNG)


Then go to Contact Points and add the email address which would receive the alerts.

Grafana useful Dashboards: ```1860_rev42.json``` for Linux hosts, ```7587_rev3.json``` for Endpoints monitored by Blackbox exporter.


## Install Node Exporter on Linux host
```
apk add prometheus-node-exporter

rc-update add node-exporter 

```
Start it with: 
```
rc-service node-exporter start
```
and check the metrics - htpp://localhost:9100/metrics. In case of nftables, add the rule ```tcp dport 9100 accept;``` and reload: ```nft -f /etc/nftables.nft``` 

Declare the new target on your monitoring server in /opt/IB/prometheus.yml (if not already there).

Then start node-exporter after reboot:
```
rc-update add node-exporter
```

The Linux host would be visible in Grafana:

![](https://www.2transfer.eu/iblocker/camera/grafana.png)

![](https://www.2transfer.eu/iblocker/camera/hw.png)

![](https://www.2transfer.eu/iblocker/camera/cpu.png)

or add below lines in your ```docker-compose``` file:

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

For websites could be used metric named ```probe_success``` below 1.

-----------//-------------

## Reset Grafana Admin Password

Login to monitor container and launch below command:

```grafana-cli --homepath "/usr/share/grafana" admin reset-admin-password <new password>```

Answer below:

```
...
O [07-13|10:38:55] migrations completed                     logger=migrator performed=674 skipped=0 duration=27.220664461s
INFO [07-13|10:38:55] Unlocking database                       logger=migrator
INFO [07-13|10:38:55] Created default admin                    logger=sqlstore user=admin
INFO [07-13|10:38:55] Created default organization             logger=sqlstore
INFO [07-13|10:38:55] Envelope encryption state                logger=secrets enabled=true current provider=secretKey.v1

Admin password changed successfully ✔
```
-----------//-------------

## Add Dashboard Variable

After Dashboad import, in case of ```Error: Datasource $DS_Prometheus not found```, add a variable as below:

Data source (Settings → Variables → New → Type: Data source → Type: Prometheus) named exactly ```DS_PROMETHEUS```

-----------//-------------
