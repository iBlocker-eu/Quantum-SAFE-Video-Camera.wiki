# Prometheus & Grafana

TO BE ADDED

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


