

Login to iblocker (https://iBlocker_IP)

![](https://www.2transfer.eu/iblocker/github/external-wifi.PNG)



```docker-compose -f /home/iblocker/docker-compose.yml stop access```

Edit /etc/network/interfaces and make sure it contains ```auto wlan0```

Delete other lines related to wlan0.


Install needed tools:

```apk add wpa_supplicant wireless-tools```

Configure the Wi-Fi settings in /etc/wpa_supplicant/wpa_supplicant.conf. Use the wpa_passphrase command to generate the configuration:

```
wpa_passphrase 'YourSSID' 'YourPassword' > /etc/wpa_supplicant/wpa_supplicant.conf
```

Replace 'YourSSID' and 'YourPassword' with your Wi-Fi network's SSID and password respectively.

Bring the Wi-Fi interface down and then up again to apply the new configuration:

```
ifconfig wlan0 down
ifconfig wlan0 up
```

Cnfigure wpa_supplicant to start automatically on boot:

```
rc-update add wpa_supplicant default
```

Reboot.
