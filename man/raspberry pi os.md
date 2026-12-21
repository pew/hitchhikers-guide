---
date created: Monday, February 2nd 2026, 7:58:13 am
date modified: Monday, December 21st 2026, 8:32:53 am
tags:
  - raspberrypi
  - rpi
  - raspbian
title: raspbian / raspberry pi os
---

# raspberry pi os

formerly known as raspbian

## image and preconfigure a raspberry pi headlessly

**1. find your disk**

```shell
lsblk -o NAME,SIZE,MODEL,TRAN,MOUNTPOINTS
```

set the **whole disk**, not a partition like `sdX1`:

```shell
DISK=/dev/sdX
```

 **2. download and write the image**

this gets the latest raspberry pi os lite (64-bit), which runs on the pi 3, 4 and 5:

```shell
URL=https://downloads.raspberrypi.com/raspios_lite_arm64_latest
curl -fL -o raspios.img.xz $URL
echo "$(curl -fsSL $URL.sha256 | cut -d' ' -f1)  raspios.img.xz" > raspios.sha256
```

unmount the disk, write the image:

```shell
sudo umount ${DISK}?*
sha256sum -c raspios.sha256 && xzcat raspios.img.xz | sudo dd of=$DISK bs=4M conv=fsync status=progress
sudo partprobe $DISK
```

**3. add your settings**

change the hostname (`foobar`), the user (`foo`) and the ssh key:

```shell
sudo mount ${DISK}1 /mnt   # built-in sd card reader: ${DISK}p1
sudo tee /mnt/user-data <<'EOF'
#cloud-config
hostname: foobar
manage_etc_hosts: true
enable_ssh: true
ssh_pwauth: false
users:
  - name: foo
    groups: users,adm,sudo
    shell: /bin/bash
    lock_passwd: true
    sudo: ALL=(ALL) NOPASSWD:ALL
    ssh_authorized_keys:
      - ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAAIFAKEFAKEFAKEFAKEFAKEFAKEFAKEFAKEFAKEFAKEFAKE foo@bar
EOF
sudo umount /mnt
```

keep `#cloud-config` as the very first line, otherwise the file gets ignored.

`foo` has no password. you can only log in with the ssh key, and `sudo` doesn't ask for anything.

[cloud-init on raspberry pi os](https://www.raspberrypi.com/news/cloud-init-on-raspberry-pi-os/)

## create user for ssh on headless pi

the raspberry pi OS doesn't ship with the `pi` user anymore ([see here for more information and how to create a user](https://www.raspberrypi.com/news/raspberry-pi-bullseye-update-april-2022/)), they have outlined several ways how to create a user. so here's my own copy paste reference for the future when I need a user on a headless pi:

**generate an encrypted password**:

the openssl version which ships by default with macOS doesn't support generating sha512 passwords, so I'm using the homebrew version:

```shell
/opt/homebrew/opt/openssl/bin/openssl passwd -6
```

copy your generated password, and create a new file on the sd card:

```shell
vi /Volumes/bootfs/userconf.txt
```

the contents should look like `username:password`, for example:

```
jonas:$6$WI1IQhq59s3IayNg$h/CZGHz/hlH4ksVgW8mI5kWyZ1vURk3KCFcLajACuIfsUiITYW1zapqC8ov4AHBatpHdpM/uJ5IfSob0y2nBY.
```

## enable ssh on boot / headless login

* [source](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)

headless login, you know: create a file named `ssh` on the `boot` volume, ex:

```
touch /Volumes/bootfs/ssh
```

## configure wifi

* [source](https://www.raspberrypi.org/documentation/configuration/wireless/headless.md)

same as with ssh, create a file called `wpa_supplicant.conf` in the `boot` volume, like so:

```
/Volumes/bootfs/wpa_supplicant.conf
```

[then go here for the config](/man/wpa_supplicant)

### configure wifi on raspberry pi os 12 / bookworm

for some reason things are becoming more complicated with raspberry pi os.

this is how you can do it with a **TUI**:

```shell
sudo nmtui
```

or CLI:

```shell
sudo nmcli connection add type wifi ifname wlan0 con-name "MyNetwork" ssid "MyNetwork"
```

## install stable kernel / firmware

in case you played around with `rpi-update` and things went wrong:

```shell
apt-get update
sudo apt install --reinstall raspberrypi-bootloader raspberrypi-kernel raspi-firmware
```
