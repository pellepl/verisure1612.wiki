Janne rulez .. not so much..

### Display connection
[rpi display - connecting](https://www.raspberrypi.org/blog/the-eagerly-awaited-raspberry-pi-display/)

### Display - flip upsidedown

```
# sudo nano /boot/config.txt
```
add
```
lcd_rotate=2
```

### Not able to SSH to PI

```
# sudo rm /etc/ssh/ssh_host_*
# sudo dpkg-reconfigure openssh-server
```

### DNS
```
# sudo nano /etc/resolv.conf
```

127.0.0.1 -> 8.8.8.8