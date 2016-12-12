Janne rulez .. not so much..

### Display connection
[rpi display - connecting](https://www.raspberrypi.org/blog/the-eagerly-awaited-raspberry-pi-display/)

### Not able to SSH to PI

```
# sudo rm /etc/ssh/ssh_host_*
# dpkg-reconfigure openssh-server
```

### DNS
```
# sudo nano /etc/resolv.conf
```

127.0.0.1 -> 8.8.8.8