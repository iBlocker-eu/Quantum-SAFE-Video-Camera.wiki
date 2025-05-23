Login to iblocker and stop the access container:

```docker-compose -f /home/iblocker/docker-compose.yml stop access```

Edit /etc/network/interfaces and make sure it contains ```auto wlan0```


Install needed tools:
```apk add wpa_supplicant wireless-tools```