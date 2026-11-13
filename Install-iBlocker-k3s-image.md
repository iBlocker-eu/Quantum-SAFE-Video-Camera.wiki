0. Image created with: 

```sudo umount /dev/sdb*```

```sudo dd if=/dev/sdb of=iBlocker-k3s.img bs=4M conv=fsync  status=progress```

1. Download the iBlocker-k3s.img from http://www.2transfer.eu/iblocker/camera/iBlocker-k3s.img

2. Write it to your microSD card as below:

```sudo umount /dev/sdb*```

```sudo dd if=iBlocker-k3s.img of=/dev/sdb bs=4M conv=fsync  status=progress```

3. Insert the microSD card in your iBlocker device. After boot please check:

```
kubectl get all -A
NAMESPACE     NAME                                          READY   STATUS      RESTARTS       AGE
kube-system   pod/coredns-577d995dff-6xczl                  1/1     Running     2 (59m ago)    3h10m
kube-system   pod/helm-install-gateway-api-crd-bn887        0/1     Completed   0              3h10m
kube-system   pod/helm-install-traefik-crd-q8mn8            0/1     Completed   0              3h10m
kube-system   pod/helm-install-traefik-jj8ht                0/1     Completed   1 (3h8m ago)   3h10m
kube-system   pod/local-path-provisioner-56c6584955-j4ls2   1/1     Running     2 (59m ago)    3h10m
kube-system   pod/metrics-server-778c4649b4-qs89b           1/1     Running     2 (59m ago)    3h10m
kube-system   pod/svclb-traefik-dfc6e030-cccf5              2/2     Running     4 (59m ago)    3h7m
kube-system   pod/traefik-68df944ff7-q9s8h                  1/1     Running     3 (59m ago)    3h7m

NAMESPACE     NAME                     TYPE           CLUSTER-IP      EXTERNAL-IP       PORT(S)                      AGE
default       service/kubernetes       ClusterIP      10.43.0.1       <none>            443/TCP                      3h10m
kube-system   service/kube-dns         ClusterIP      10.43.0.10      <none>            53/UDP,53/TCP,9153/TCP       3h10m
kube-system   service/metrics-server   ClusterIP      10.43.116.237   <none>            443/TCP                      3h10m
kube-system   service/traefik          LoadBalancer   10.43.80.25     192.168.178.107   80:31700/TCP,443:30297/TCP   3h7m

NAMESPACE     NAME                                    DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
kube-system   daemonset.apps/svclb-traefik-dfc6e030   1         1         1       1            1           <none>          3h7m

NAMESPACE     NAME                                     READY   UP-TO-DATE   AVAILABLE   AGE
kube-system   deployment.apps/coredns                  1/1     1            1           3h10m
kube-system   deployment.apps/local-path-provisioner   1/1     1            1           3h10m
kube-system   deployment.apps/metrics-server           1/1     1            1           3h10m
kube-system   deployment.apps/traefik                  1/1     1            1           3h7m

NAMESPACE     NAME                                                DESIRED   CURRENT   READY   AGE
kube-system   replicaset.apps/coredns-577d995dff                  1         1         1       3h10m
kube-system   replicaset.apps/local-path-provisioner-56c6584955   1         1         1       3h10m
kube-system   replicaset.apps/metrics-server-778c4649b4           1         1         1       3h10m
kube-system   replicaset.apps/traefik-68df944ff7                  1         1         1       3h7m

NAMESPACE     NAME                                     STATUS     COMPLETIONS   DURATION   AGE
kube-system   job.batch/helm-install-gateway-api-crd   Complete   1/1           2m45s      3h10m
kube-system   job.batch/helm-install-traefik           Complete   1/1           3m29s      3h10m
kube-system   job.batch/helm-install-traefik-crd       Complete   1/1           2m44s      3h10m
```
4. Check the microSD card:

```
# lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT
NAME         SIZE FSTYPE MOUNTPOINT
mmcblk0      3.7G        
├─mmcblk0p1  300M vfat   /boot
└─mmcblk0p2  1.6G ext4   /
```

5. Extend the size to maximum remaining space:

```
# apk add parted e2fsprogs e2fsprogs-extra
(1/1) Installing parted (3.7-r0)
Executing busybox-1.37.0-r31.trigger
OK: 455.6 MiB in 267 packages

# parted /dev/mmcblk0 print
Model: SD USD (sd/mmc)
Disk /dev/mmcblk0: 4025MB
Sector size (logical/physical): 512B/512B
Partition Table: msdos
Disk Flags: 

Number  Start   End     Size    Type     File system  Flags
 1      1049kB  316MB   315MB   primary  fat32        boot, lba
 2      316MB   2003MB  1687MB  primary  ext4

# parted /dev/mmcblk0 resizepart 2 100%

# resize2fs /dev/mmcblk0p2

# reboot

```
