## INSTALL OS
1. Create a 300 MiB FAT32 Partition and copy the content of untarred alpine-rpi-3.2X.Y-aarch64.tar.gz from https://alpinelinux.org/downloads/.

Create a second partition - ext4, for the rest of the available space

2. ```mkdir /tmp/fat32``` and ```mount /dev/sdb1  /tmp/fat32```

Then copy untarred .gz to /tmp/fat32 and ```umount /tmp/fat32```

3. Insert microSD card in Pi, login with root (without pass) and follow the ```setup-alpine``` steps:
```
ALPINE LINUX INSTALL
----------------------

 Keymap
--------
af    al    am    ara   at    az    ba    bd    be    bg    br    brai  by    ca    ch    cm    cn    cz    de    dk    dz    ee    epo   es    fi    fo    fr    gb    ge    gh    gr    hr    hu    id    ie    il    in    iq    
ir    is    it    jp    ke    kg    kr    kz    la    latam lk    lt    lv    ma    md    me    mk    ml    mm    mt    my    ng    nl    no    nz    ph    pk    pl    pt    ro    rs    ru    se    si    sk    sy    th    tj    
tm    tr    tw    ua    us    uz    vn    

Select keyboard layout: [de] 
de-T3             de-deadacute      de-deadgraveacute de-deadtilde      de-dsb            de-dsb_qwertz     de-dvorak         de-e1             de-e2             de-mac            de-mac_nodeadkeys de-neo            
de-nodeadkeys     de-qwerty         de-ro             de-ro_nodeadkeys  de-ru             de-tr             de-us             de                

Select variant (or 'abort'): [de] 
 * Setting keymap ... [ ok ]

 Hostname
----------
Enter system hostname (fully qualified form, e.g. 'foo.example.org') [localhost] 
 Interface
-----------
Available interfaces are: eth0 wlan0.
Enter '?' for help on bridges, bonding and vlans.
Which one do you want to initialize? (or '?' or 'done') [eth0] 
Ip address for eth0? (or 'dhcp', 'none', '?') [dhcp] 
Available interfaces are: wlan0.
Enter '?' for help on bridges, bonding and vlans.
Which one do you want to initialize? (or '?' or 'done') [done] 
Do you want to do any manual network configuration? (y/n) [n] 
udhcpc: started, v1.36.1
udhcpc: broadcasting discover
udhcpc: broadcasting select for 192.168.178.61, server 192.168.178.1
udhcpc: lease of 192.168.178.61 obtained from 192.168.178.1, lease time 864000

 Root Password
---------------
Changing password for root
New password: 
Retype password: 
passwd: password for root changed by root

 Timezone
----------
Africa/            Australia/         Cuba               Etc/               GMT+0              Iceland            Kwajalein          NZ                 Poland             UCT                Zulu
America/           Brazil/            EET                Europe/            GMT-0              Indian/            Libya              NZ-CHAT            Portugal           US/                leap-seconds.list
Antarctica/        CET                EST                Factory            GMT0               Iran               MET                Navajo             ROC                UTC                posixrules
Arctic/            CST6CDT            EST5EDT            GB                 Greenwich          Israel             MST                PRC                ROK                Universal
Asia/              Canada/            Egypt              GB-Eire            HST                Jamaica            MST7MDT            PST8PDT            Singapore          W-SU
Atlantic/          Chile/             Eire               GMT                Hongkong           Japan              Mexico/            Pacific/           Turkey             WET

Which timezone are you in? [UTC] Europe

What sub-timezone of 'Europe' are you in? Berlin
 * WARNING: clock skew detected!
 * Seeding random number generator ...
 * Saving 256 bits of creditable seed for next boot
 [ ok ]
 * WARNING: clock skew detected!
 * Starting busybox acpid ... [ ok ]
 * Starting busybox crond ... [ ok ]

 Proxy
-------
HTTP/FTP proxy URL? (e.g. 'http://proxy:8080', or 'none') [none] 
 Network Time Protocol
-----------------------
Mon Apr  8 08:09:58 CEST 2024
Which NTP client to run? ('busybox', 'openntpd', 'chrony' or 'none') [chrony]  
 * service chronyd added to runlevel default
 * Starting chronyd ... [ ok ]

 APK Mirror
------------
 (f)    Find and use fastest mirror
 (s)    Show mirrorlist
 (r)    Use random mirror
 (e)    Edit /etc/apk/repositories with text editor
 (c)    Community repo enable
 (skip) Skip setting up apk repositories

Enter mirror number or URL: [1] 
Added mirror dl-cdn.alpinelinux.org
Updating repository indexes... done.

 User
------
Setup a user? (enter a lower-case loginname, or 'no') [no] iblocker
Full name for user iblocker [iblocker] 
Changing password for iblocker
New password: 
Retype password: 
passwd: password for iblocker changed by root

Enter ssh key or URL for iblocker (or 'none') [none] 
(1/1) Installing doas (6.8.2-r7)
Executing busybox-1.36.1-r29.trigger
OK: 23 MiB in 37 packages

Which ssh server? ('openssh', 'dropbear' or 'none') [openssh]  
* service sshd added to runlevel default
 * Caching service dependencies ... [ ok ]
ssh-keygen: generating new host keys: RSA ECDSA ED25519 
 * Starting sshd ... [ ok ]

 Disk & Install
----------------
No disks available. Try boot media /media/mmcblk0p1? (y/n) [y] 
* WARNING: you are stopping a sysinit service
 * Unmounting /.modloop ... [ ok ]
Available disks are:
  mmcblk0	(31.9 GB  )

Which disk(s) would you like to use? (or '?' for help or 'none') [mmcblk0] 
The following disk is selected:
  mmcblk0	(31.9 GB  )

How would you like to use it? ('sys', 'data', 'crypt', 'lvm' or '?' for help) [sys] 
/sbin/update-raspberrypi-bootloader: WARNING: no kernel found

WARNING: The following disk(s) will be erased:
  mmcblk0	(31.9 GB  )

WARNING: Erase the above disk(s) and continue? (y/n) y

Please reboot!
```
After reboot set the time with below command (if necessary):
```
date --set="2024-10-14 10:07:00"
```
Or copy below answerfile on the FAT32 partition, boot the machine and use ```mount``` command to check that file is present in ```media/mmcblk0p1/answerfile```.  Command used to generate the passwords for root and user is: ```openssl passwd -6 'test1234'```.

answerfile:

```
# Alpine Linux setup answerfile

KEYMAPOPTS="de de"
HOSTNAMEOPTS="-n localhost"
INTERFACESOPTS="auto lo
iface lo inet loopback
auto eth0
iface eth0 inet dhcp
"
DNSOPTS=""
TIMEZONEOPTS="-z Europe/Berlin"
PROXYOPTS="none"
APKREPOSOPTS="-1"
ROOTOPTS="-p '$6$rounds=656000$3q8iK0JrK8A6q4a7$4h0mM5nD1i3dZ1xvA6z5HqW7Q0YvP8M4VgkK6W7TQjQmQn7j3dM6V0o0JjM8R4M8fD6n7Jx2nYf3k8gK8YQ5s1'"
USEROPTS="-a -u -g audio,video,netdev,wheel -p '$6$rounds=656000$3q8iK0JrK8A6q4a7$4h0mM5nD1i3dZ1xvA6z5HqW7Q0YvP8M4VgkK6W7TQjQmQn7j3dM6V0o0JjM8R4M8fD6n7Jx2nYf3k8gK8YQ5s1' iblocker"
SSHDOPTS="-c openssh"
NTPOPTS="-c chrony"
DISKOPTS="-m sys /dev/mmcblk0"
```
Setup command is: ```mount /dev/mmcblk0p1 /media/mmcblk0p1``` followed by ```USE_BOOT_MEDIA=1 setup-alpine -f /media/mmcblk0p1/answerfile```

-----------------------------//-------------------------

For router scenario (iBlocker attached via eth to your Internet router), after reboot and login as root, download below script in /tmp folder:
```
wget www.2transfer.eu/iblocker/camera/router/Alpine_Router_Install.sh -P /tmp
```

After changing rights to 755, launch the installation script, but before the user needs to adjust below settings:

```
interface='eth0'   ### eth0 for router variant, usb0 for modem variant ############
wifipass='Test#1234'
iblockerssid="Alpine_iBlockerv4"
cameraport="8085"
motionpass="Test#1234"
server="your_server.your_domain" ### user iblocker created in advance on server!
dns_server="dns_server_IP"  ### e.g. 8.8.8.8

```

The script would perform the steps described from "Access Point" section to the "Firewall" section.
*in case there is no server available, the user can setup his router for external access - section Open Ports in Router (Router Scenario)
-----------------------------------//-----------------------------------------

## ACCESS POINT


### Configure NW interfaces

**cat /etc/network/interfaces**

```
auto lo
iface lo inet loopback

auto eth0
iface eth0
   use dhcp
   use ipv6-ra

auto wlan0
iface wlan0
   address 172.25.1.1/24
   address fdda:8765:4321:fdda::1/64
```

--------------------------------------------------------------------------

### DNS - OPTIONAL
Edit **/etc/resolv.conf**
```
search yourdomain.xyz 

nameserver x.a.b.c
```
Uncomment  below line 

``` #RESOLV_CONF="no" ```  in file **/etc/udhcpc/udhcpc.conf**


``` Reboot ```

------------------------------------------------------------------------

###  DHCP SERVER

Install dhcp: ```apk add dhcp```

edit /etc/dhcp/dhcpd.conf   - **content is below**


## Enable ipv6 on eth0
```
apk add dhcpcd

rc-update add dhcpcd

rc-service  dhcpcd start
```
------------------------------------------------------------------------

**/etc/dhcp/dhcpd.conf** should contain below lines:

```option domain-name "yourdpmain.xyz";

option domain-name-servers yourserver.xyz;

default-lease-time 600;

max-lease-time 7200;

authoritative;

log-facility local7;

#####This is a very basic subnet declaration.

subnet 172.25.1.0 netmask 255.255.255.0 {

  range 172.25.1.10 172.25.1.200;

 option domain-name-servers yourserver.xyz; 

  option routers 172.25.1.1;

} 
```


```rc-update add dhcpd```

```rc-service dhcpd start``` - or started after reboot!!!

**Note**: DHCP IPv6 server not ready yet.


------------------------------------------------------------------------

## Enable NAT

Here is how to enable Network Address Translation (NAT) on an Alpine Linux server:


### IPv4

```echo "net.ipv4.ip_forward=1" | tee -a /etc/sysctl.conf```

Save: ```sysctl -w``` 

Display: ```sysctl -p ```
```
apk add iptables ipset

rc-update add iptables
```
--- wlan0 is the internal interface ---

``` iptables -A FORWARD -i wlan0 -j ACCEPT```

--- eth0 is the external interface (connected to the internet) ---
```
 iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

 /etc/init.d/iptables save
```
 
 
### IPv6

```echo "net.ipv6.conf.all.forwarding=1" | tee -a /etc/sysctl.conf```

Save: ```sysctl -w```
   
Display: ```sysctl -p```   
```
apk add ip6tables 

rc-update add ip6tables

ip6tables -A FORWARD -i wlan0 -j ACCEPT

ip6tables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

/etc/init.d/ip6tables save
```
**Note**: DHCP IPv6 server not ready yet.


### TEST IPV6 Connectivity

On ubuntu for example: 
```
ip addr add dev wlan0 fdda:8765:4321:fdda::10/64

ip -6 route add default via fdda:8765:4321:fdda::1
```

Then test-ipv6 is ok:
```
traceroute6 www.google.com or http://test-ipv6.com
```
traceroute to www.google.com (2a00:1450:4001:806::2004) from fdda:8765:4321:fdda::10, 30 hops max, 24 byte packets

 1  gateway (fdda:8765:4321:fdda::1)  4,0680 ms  1,0228 ms  0,9290 ms

 2  200116b826cb26009a9bcbfffe026 (2001:16b8:26cb:2600:9a9b:cbff:fe02:6c4e)

------------------------------------------------------------------------
 
## HOSTAPD
 ```
 apk add hostapd

 rc-service hostapd start

 rc-update add hostapd
```

 
 **/etc/hostapd/hostapd.conf** should contain below lines:

-----------------------------------//------------------------------------------  
```
interface=wlan0
logger_syslog=-1
logger_syslog_level=2
logger_stdout=-1
logger_stdout_level=2
ctrl_interface=/var/run/hostapd
ctrl_interface_group=0
ssid=iBlocker-ALPINE
hw_mode=g
channel=1
beacon_int=100
dtim_period=2
max_num_sta=255
rts_threshold=-1
fragm_threshold=-1
macaddr_acl=0
auth_algs=3
ignore_broadcast_ssid=0
wmm_enabled=1
wmm_ac_bk_cwmin=4
wmm_ac_bk_cwmax=10
wmm_ac_bk_aifs=7
wmm_ac_bk_txop_limit=0
wmm_ac_bk_acm=0
wmm_ac_be_aifs=3
wmm_ac_be_cwmin=4
wmm_ac_be_cwmax=10
wmm_ac_be_txop_limit=0
wmm_ac_be_acm=0
wmm_ac_vi_aifs=2
wmm_ac_vi_cwmin=3
wmm_ac_vi_cwmax=4
wmm_ac_vi_txop_limit=94
wmm_ac_vi_acm=0
wmm_ac_vo_aifs=2
wmm_ac_vo_cwmin=2
wmm_ac_vo_cwmax=3
wmm_ac_vo_txop_limit=47
wmm_ac_vo_acm=0
eapol_key_index_workaround=0
eap_server=0
own_ip_addr=127.0.0.1
wpa=2    
wpa_passphrase=Test#1234
```
-----------------------------------//-----------------------------------------
## CRONTAB

Use ```crontab -e``` and below lines:

```
# do daily/weekly/monthly maintenance
# min   hour    day     month   weekday command
#*/15    *       *       *       *       /etc/periodic/15min/empty_motion
0       *       *       *       *       /etc/periodic/hourly/empty_motion
0       2       *       *       *       run-parts /etc/periodic/daily
0       3       *       *       6       run-parts /etc/periodic/weekly
0       5       1       *       *       run-parts /etc/periodic/monthly
@reboot /var/www/localhost/cgi-bin/modem/AT/ushubctl-reset-hub.cgi
@reboot /var/www/localhost/cgi-bin/piwall/camera.cgi &
@reboot /var/www/localhost/cgi-bin/piwall/check_ssh_tunnel.cgi &
@reboot /var/www/localhost/cgi-bin/modem/AT/Read_SMS_Daemon.cgi &
@reboot /var/www/localhost/cgi-bin/modem/AT/Usb0-Reboot-Daemon.cgi &

```


After reeboot the iBlocker-ALPINE should be available.
Attach your Wifi device using passw=Test#1234 and check the Internet connectivity, including the https://test-ipv6.com/

-----------------------------------//-----------------------------------------
## Awall FIREWALL

The following steps will install and configure the Firewall:
```
apk add AWALL
```
Below files are created in ```/etc/awall/optional``` and  firewall is started with below commands:

```awall enable iBlocker ping ssh motion apache monitoring
awall list
awall activate
```
Firewall Files located in /etc/awall/optional:

**iBlocker.json**
```
{
  "description": "Default awall policy to protect iBlocker",

  "variable": { "internet_if": "eth0" },

  "zone": {
    "internet": { "iface": "" },
    "LAN": { "iface": "wlan0" }
  },


"service": {
  "motion": { "proto": "tcp", "port": 8081 },
  "prometheus": { "proto": "tcp", "port": 9090 },
  "grafana": { "proto": "tcp", "port": 3000 }
  },

  "policy": [
    { "in": "_fw", "action": "accept" },
    { "in": "LAN", "out": "internet", "action": "accept" },
    { "in": "internet", "action": "drop" }
],

  "snat": [
    { "out": "internet" }
  ]
}

```
**ssh.json**
```
{
 
    "description": "Allow incoming SSH access (TCP/22)",
 
    "filter": [
        {
            "in": "internet",
            "out": "_fw",
            "service": "ssh",
            "action": "accept",
            "src": [ "192.168.178.0/24", "172.25.1.0/24"],
	    "conn-limit": { "count": 3, "interval": 60 }
        },
        {
            "in": "LAN",
            "out": "_fw",
            "service": "ssh",
            "action": "accept",
            "src": [ "192.168.178.0/24", "172.25.1.0/24" ],
	    "conn-limit": { "count": 3, "interval": 60 }
        }
    ]
}
```
**ping.json**
```
{
    "description": "Allow ping-pong",

    "filter": [
        {
              "in": "internet",
              "service": "ping",
              "action": "accept",
              "flow-limit": { "count": 10, "interval": 6 }
        },
       {
              "in": "LAN",
              "service": "ping",
              "action": "accept",
              "flow-limit": { "count": 10, "interval": 6 }
        }

    ]
}
```
**monitoring.json**
```
{
        "description": "Monitoring via Prometheus/Grafana/node_exporter (port 9100)",
        "filter": [
                {
                        "in": "internet",
                        "out": "_fw",
                        "service": "hp-pdl",
                        "action": "accept"
                }
        ]
}

```
**apache.json**
```
{
    "description": "Allow incoming Apache HTTP/HTTPS (TCP/80 and 443) ports",
    "filter": [
        {
            "in": "internet",
            "out": "_fw",
            "service": [ "http", "https"],
            "action": "accept"
        },
       {
            "in": "LAN",
            "out": "_fw",
            "service": [ "http", "https"],
            "action": "accept"
        }

    ]
}

```
**prometheus.json**
```
{
    "description": "Allow incoming Prometheus access (TCP/9090)",

    "filter": [
        {
            "in": "internet",
            "out": "_fw",
            "service": "ssh",
            "action": "accept",
            "src": [ "192.168.178.0/24", "172.25.1.0/24"],
            "conn-limit": { "count": 3, "interval": 60 }
        },
        {
            "in": "LAN",
            "out": "_fw",
            "service": "ssh",
            "action": "accept",
            "src": [ "192.168.178.0/24", "172.25.1.0/24" ],
            "conn-limit": { "count": 3, "interval": 60 }
        }
    ]
}

```
**grafana.json**

```
{

    "description": "Allow incoming Grafana access (TCP/3000)",

    "filter": [
        {
            "in": "internet",
            "out": "_fw",
            "service": "grafana",
            "action": "accept",
            "src": [ "192.168.178.0/24", "172.25.1.0/24"]
        },
        {
            "in": "LAN",
            "out": "_fw",
            "service": "grafana",
            "action": "accept",
            "src": [ "192.168.178.0/24", "172.25.1.0/24" ]
        }
    ]
}

```

**motion.json**
```
{
        "description": "Motion local accessible (port 8081)",
        "filter": [
                {
                        "in": "LAN",
                        "service": "motion",
                        "action": "accept"
                },
                {
                        "in": "internet",
                        "service": "motion",
                        "action": "accept"
                }
        ]
}
```
In case user needs to restrict access to camera, he has to add "src" lines under "action". 
E.g.
```
                        "action": "accept",
                        "src": [ "192.168.178.0/24", "172.25.1.0/24" ]

```

-----------------------------------//-----------------------------------------
## NFTABLES

/etc/nftables.nft below:

```
#!/usr/sbin/nft -f
flush ruleset
#define home_ip = w.x.y.z
#define wan_if = eth0
#define dck_web_if = wlan0
#define server_ip = a.b.c.d
table inet filter {
        chain input {
                type filter hook input priority filter; policy drop;
                iifname lo accept;
                ct state established,related accept
                ct state invalid drop;
                icmp type echo-request counter limit rate 1/second accept;
                tcp dport ssh accept;
                ip6 nexthdr icmpv6 accept;
                tcp dport { http, https } accept;
                tcp dport 8081 accept;                 
                tcp dport 8082 accept;
                tcp dport 8083 accept;
                tcp dport 8084 accept;
                tcp dport 3000 accept;
                tcp dport 9100 accept;
                tcp dport 2022 accept;
        }
        chain forward {
                type filter hook forward priority filter; policy accept;
                ct state established,related accept
                ct state invalid drop;
                ether saddr { 11:22:33:44:55:66 } oifname eth0 drop;
                iifname wlan0 accept;
        }
        chain output {
                type filter hook output priority filter; policy accept;
        }
        chain postrouting {
                type nat hook postrouting priority srcnat; policy accept;
                oifname eth0 masquerade;
        }
}
```
Commands:  ```nft -f /etc/nftables.nft, nft list tables, nft list table inet filter```

-----------------------------------//-----------------------------------------

## Install Armbian on Rockpi 4C+

DL the image from https://armbian.com/boards/rockpi-4cplus (Debian 13) 

0. Prepare de microSD card

 Delete the signatures
```
lsblk
e.g. umount /media/iblocker/armbi_root
wipefs -a /dev/sdb
```

Create a new MBR table
```
fdisk /dev/sdb

o      # create a new DOS (MBR) table
n      # new partition
p      # primary
1      # partition number
<Enter> # first secotr
<Enter> # last sector (whole microSD)
w      # write and exit
```

Create the file system
```
mkfs.ext4 -F /dev/sdb1
```
or use below script prepare_Rock_card.sh (microSD=/dev/sdb) 

```
#!/bin/bash

DISK="/dev/sdb"
IMAGE="Armbian_community_26.8.0-trunk.170_trixie_ROCK.img.xz"

# Root check
[[ $EUID -ne 0 ]] && { echo "Run as root!"; exit 1; }

# Disk check
[[ ! -b "$DISK" ]] && { echo "$DISK does not exist."; exit 1; }

echo "Unmounting partitions..."
lsblk -nr -o MOUNTPOINT "$DISK" | grep -v '^$' | xargs -r umount

echo "WARNING: All data on $DISK will be erased!"
read -p "Continue? (yes/no): " confirm
[[ "$confirm" != "yes" ]] && exit 0

echo "Delete signatures..."
wipefs -a "$DISK"

echo "Writing Armbian image..."
xzcat "$IMAGE" | dd of="$DISK" bs=4M status=progress conv=fsync

sync
echo "Done!"
```

1. Insert the microSD card in SBC, power on via button, boot and set the user and password. An ```apt update``` followed by ```apt upgrade``` and ```reboot``` is recommended.

The ssh is enabled and the eth0 and wlan0 are up un running. Use ```arp -a``` to find out the IP for rockpi-4cplus

2. Install docker and docker compose

Run the installer (Armbian_Router_Install_ACCESS.sh - modify the iblocker name - e.g. iblocker30106) and reboot

3. How to identify the camera
```
apt install v4l-utils
v4l2-ctl --list-devices
ls -l /dev/v4l/by-id/

--->
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-046d_HD_Pro_Webcam_C920-video-index0 -> ../../video2
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-046d_HD_Pro_Webcam_C920-video-index1 -> ../../video3
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-HD_USB_Camera_HD_USB_Camera-video-index0 -> ../../video5
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-HD_USB_Camera_HD_USB_Camera-video-index1 -> ../../video6

```

In docker-compose.yml you could add below lines:
```
devices:
  - /dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920-video-index0:/dev/videoX
```

-----------------------------------//-----------------------------------------

## Install Armbian on Raspberry PI

DL the image from https://armbian.com/boards/rpi4b (Minimal / IOT Debian 13) 

0. Prepare de microSD card

 Delete the signatures
```
lsblk
e.g. umount /media/iblocker/armbi_root
wipefs -a /dev/sdb
```

Create a new MBR table
```
fdisk /dev/sdb

o      # create a new DOS (MBR) table
n      # new partition
p      # primary
1      # partition number
<Enter> # first secotr
<Enter> # last sector (whole microSD)
w      # write and exit
```

Create the file system
```
mkfs.ext4 -F /dev/sdb1
```
or use below script prepare_PI_card.sh (microSD=/dev/sdb) 

```




DOCKER BASED iBlokcer
1. Card preparation:
Connect the card to Ubuntu and launch ./prepare_PI_Alpine_card.sh

2. Boot iBlocker from the card and # setup-alpine
https://github.com/iBlocker-eu/Quantum-SAFE-Video-Camera/wiki/iBlocker-Access-POINT





#!/bin/bash
set -Eeuo pipefail

DISK="/dev/sdb"
IMAGE="alpine-rpi-3.24.3-aarch64.tar.gz"
BOOT_SIZE="300MiB"

# Root check
if [[ $EUID -ne 0 ]]; then
    echo "Run the script as root!"
    exit 1
fi

# Disk and archive checks
if [[ ! -b "$DISK" ]]; then
    echo "Disk $DISK does not exist. EXIT!!!"
    exit 1
fi

if [[ ! -f "$IMAGE" ]]; then
    echo "Archive $IMAGE does not exist. EXIT!!!"
    exit 1
fi

# Required commands
for cmd in parted mkfs.vfat mkfs.ext4 lsblk \
           wipefs mount umount tar partprobe; do
    command -v "$cmd" >/dev/null 2>&1 || {
        echo "Lipseste comanda: $cmd"
        exit 1
    }
done

echo "WARNING: data from $DISK will be deleted!"
lsblk "$DISK"
read -r -p "Write YES to continue: " confirm
[[ "$confirm" == "YES" ]] || exit 0

# Unmount all mounted partitions belonging to the disk
while read -r part; do
    [[ -n "$part" ]] || continue
    while read -r mountpoint; do
        [[ -n "$mountpoint" ]] || continue
        umount "$mountpoint"
    done < <(findmnt -rn -S "$part" -o TARGET)
done < <(lsblk -lnpo NAME "$DISK" | tac)

# Temporary mount directory
MNT=$(mktemp -d)
cleanup() {
    mountpoint -q "$MNT" && umount "$MNT" || true
    mountpoint -q "$MNT/rototfs" && umount "$MNT/rootfs" || true
    rmdir "$MNT/rootfs" "$MNT" 2>/dev/null || true
}
trap cleanup EXIT

echo "Delete existent signatures..."
wipefs -af "$DISK"

echo "Create MBR..."
parted -s "$DISK" mklabel msdos

echo "Create partitition FAT32 of 300 MiB..."
parted -s "$DISK" mkpart primary fat32 1MiB "$BOOT_SIZE"
parted -s "$DISK" set 1 boot on

echo "Create partition ext4 - rest of the disksize..."
parted -s "$DISK" mkpart primary ext4 "$BOOT_SIZE" 100%

partprobe "$DISK"
udevadm settle

# Determine partition device names
if [[ "$DISK" =~ [0-9]$ ]]; then
    PART1="${DISK}p1"
    PART2="${DISK}p2"
else
    PART1="${DISK}1"
    PART2="${DISK}2"
fi

# Wait for partition devices
for part in "$PART1" "$PART2"; do
    for i in {1..10}; do
        [[ -b "$part" ]] && break
        sleep 1
    done
    [[ -b "$part" ]] || {
        echo "Partitia $part nu a aparut."
        exit 1
    }
done

echo "Formating FAT32..."
mkfs.vfat -F 32 -n ALPINE_BOOT "$PART1"

echo "Formating ext4..."
mkfs.ext4 -F -L ALPINE_ROOT "$PART2"

echo "Mount partitition FAT32..."
mount "$PART1" "$MNT"

echo "Extract archive Alpine on FAT32..."
tar -xzvf "$IMAGE" -C "$MNT"

sync
umount "$MNT"

echo "Boot files installation completed."
echo
echo "Created partitions:"
lsblk -f "$DISK"
echo
echo "WARNING: The ext4 partition is formatted, but it does not contain"
echo "an Alpine root filesystem. This must be installed separately"
echo "if the archive contains only the boot files."
```

1. Insert the microSD card in SBC, ppower on via button, boot and set the user and password

The ssh is enabled and the eth0 and wlan0 are up un running. Use ```arp -a``` to find out the IP for rockpi-4cplus

2. Install docker and docker compose

Run the installer (Armbian_Router_Install_ACCESS.sh - modify the iblocker name - e.g. iblocker30106) and reboot


3. How to identify the camera
```
apt install v4l-utils
v4l2-ctl --list-devices
ls -l /dev/v4l/by-id/

--->
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-046d_HD_Pro_Webcam_C920-video-index0 -> ../../video2
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-046d_HD_Pro_Webcam_C920-video-index1 -> ../../video3
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-HD_USB_Camera_HD_USB_Camera-video-index0 -> ../../video5
lrwxrwxrwx 1 root root 12 Jul  7 11:01 usb-HD_USB_Camera_HD_USB_Camera-video-index1 -> ../../video6

```
* The cameras are identified automatically at boot time. Condition is to have the USB cables inserted before reboot.


In docker-compose.yml you could add below lines:
```
devices:
  - /dev/v4l/by-id/usb-046d_HD_Pro_Webcam_C920-video-index0:/dev/videoX
```
docker-compose.yml example:

```
services:
  motion:
    image: iblocker/motionq:v2.0.14
    ports:
    - "8081:8081"
    - "8082:8082"
    - "8083:8083"
    - "8084:8084"
    - "2022:2022"
    volumes:
    - /etc/resolv.conf:/etc/resolv.conf
    - /etc/nftables.conf:/etc/nftables.nft
    - /opt/IB/MOTION:/opt/IB/MOTION
    - /opt/IB/motion.conf:/usr/local/etc/motion/motion.conf
    - /opt/IB/camera1.conf:/usr/local/etc/motion/camera1.conf
    - /opt/IB/camera2.conf:/usr/local/etc/motion/camera2.conf    
    - /opt/IB/camera3.conf:/usr/local/etc/motion/camera3.conf
    - /opt/IB/camera4.conf:/usr/local/etc/motion/camera4.conf
    - /etc/localtime:/etc/localtime:ro
    - /etc/timezone:/etc/timezone:ro
    - /dev:/dev
    - /opt/IB/ssh_config:/opt/oqs-ssh/ssh_config
    device_cgroup_rules:
      - 'c 81:* rmw'
    group_add:
      - video
    container_name: motion
    uts: host
    command:
    - "hostname"
    logging:
      options: 
        max-size: "100m"
    restart: always
    entrypoint: "./entrypoint.sh"


  monitor:
    image: iblocker/monitor:v2.0.5
    container_name: monitor
    ports:
      - "9090:9090"
      - "3000:3000"
      - "9100:9100"
      - "9115:9115"
    volumes:
      - /opt/IB/grafana.ini:/etc/grafana.ini
      - /opt/IB/prometheus.yml:/etc/prometheus/prometheus.yml
      - /opt/IB/blackbox.yml:/etc/prometheus/blackbox.yml
      - /sys/fs/cgroup:/rootfs/sys/fs/cgroup
      - /etc/localtime:/etc/localtime:ro
      - /etc/timezone:/etc/timezone:ro
    restart: always
    uts: host    
    logging:
      options: 
        max-size: "100m"
    command:
    - "hostname"
    entrypoint: "./docker-entrypoint.sh"


  access:
    container_name: access
    uts: host
    command:
    - "hostname"
    image: iblocker/access:v2.0.7
    cap_add:
    - NET_ADMIN
    - NET_RAW
    network_mode: "host"
    logging:
      options: 
        max-size: "100m"
    volumes:
    - /etc/nftables.conf:/etc/nftables.nft
    - /opt/IB/hostapd.conf:/etc/hostapd/hostapd.conf
    - /etc/localtime:/etc/localtime:ro
    - /etc/timezone:/etc/timezone:ro
    restart: always
    entrypoint: "./docker-entrypoint.sh"

  motionqs:
    image: iblocker/motionqs:v2.0.7
    cap_add:
    - SYS_ADMIN
    security_opt:
    - seccomp:unconfined
    ports:
    - "30101:30101"
    - "30103:30103"
    - "30105:30105"
    - "30107:30107"
    - "30109:30109"
    - "30111:30111"
    - "2022:2022"
    volumes:
    - /opt/IB/authorized_keys:/opt/oqs-ssh/authorized_keys
    - /opt/IB/sshd_config:/opt/oqs-ssh/sshd_config
    - /etc/localtime:/etc/localtime:ro
    - /etc/timezone:/etc/timezone:ro
    - /sys/fs/cgroup:/sys/fs/cgroup:rw
    container_name: motionqs
    uts: host
    command:
    - "hostname"
    restart: unless-stopped
    entrypoint: "./entrypoint.sh"

```
