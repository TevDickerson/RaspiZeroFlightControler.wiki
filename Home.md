Welcome to the RaspiZero2FlightControler wiki! 

This is a setup configuration for a Raspberry Pi 2W using a unix based host device. 

# SetUp

1. Install RaspberryPi Imager software
2. Choose RapberryPi device to setup
3. Choose Operating System and Navigate to Ubuntu Server 20.04 LTS (64 bit)
4. Setup Configuration setting and allow for ssh and remember hostname and username
6. Burn Image to Micro SD Card

18. Navigate to system-boot folder
5. Update cmdline.txt file after rootwait
```
modules-load=dwc2,g_ether
```



g_ether is a driver for allowing usb port to act as an ethernet interface

https://linuxlink.timesys.com/docs/wiki/engineering/HOWTO_Use_USB_Gadget_Ethernet

dwc2 is a driver for using usb_otg or usb on the go functionality. It allows for a device to be treated as a host or a device. 

https://en.wikipedia.org/wiki/USB_On-The-Go



7. Update config.txt file
```
# Config settings specific to arm64
arm_64bit=1
dtoverlay=dwc2
dtoverlay=dwc2,dr_mode=peripheral
```
8. Update network-config
```
version: 2
ethernets:
  eth0:
    dhcp4: true
    optional: true
  usb0:
    dhcp4: false
    optional: true
    addresses: [10.55.0.1/29]
```
9. create ssh file
```
touch ssh 
```
10. load micro sd card into pi
11. Go to network settings on host computer and setup RNDIS/Ethernet Gadget device
12. Configure network for ipv4 manually and use 10.55.0.1/29
13. Configure network for ipv6 for link-local only
14. Check if pi is connected to host
15. ssh using 
``` 
ssh <username>@<hostname>.local

```

15. update pi
```
sudo apt update && apt upgrade
```

16. Remove cloud-init service
```
sudo touch /etc/cloud/cloud-init.disabled
```

17. Using a network management tool setup configure network. Otherwise you will not be able to reconnect

current tool on UBUNTU Server 20.04 LTS (64 bit) is systemd-networkd

18. run 
```
networkctl
```
Make sure usb0 is an option

19. Notice network is reconfigured for dhcp4 
Ive been able to find configurations in Link File: and Network File:

20. Navigate to 
```
cd /etc/systemd/network
```

21. Create configuration file for usb0
```
sudo nano 00-usb0.network
``` 
Include configuration into the file

```
[Match]
Name=usb0

[Network]
DHCP=ipv4
LinkLocalAddressing=ipv6

[DHCP]
RouteMetric=100
UseMTU=true
```

22. Reboot pi
```
sudo reboot
```

You should be able to connect to the pi using ssh via usb
