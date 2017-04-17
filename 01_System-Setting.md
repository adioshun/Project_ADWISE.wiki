![](http://i.imgur.com/DxKYyIp.png)

# 1. Ubuntu install 
 - apt-get purge wolfram-engine
 - sudo apt-get install xrdp
 - extend swap 100M -> 1000M
 - wget https://bootstrap.pypa.io/get-pip.py
 - python get-pip.py

# 2. ROS install
- [Installing ROS Kinetic on the Raspberry Pi](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)

# 3. [miniconda](https://conda.io/miniconda.html): python 2.7 32bit
 - <del> wget http://repo.continuum.io/miniconda/Miniconda2-latest-Linux-armv7l.sh </del>

# 4. OpenCv
 - sudo apt-get install python-opencv
 - sudo pip install imutils

# 5. Tensorflow For Python 2.7 [Link](https://github.com/samjabrahams/tensorflow-on-raspberry-pi#installing-from-pip) 
 - wget https://github.com/samjabrahams/tensorflow-on-raspberry-pi/releases/download/v1.0.0/tensorflow-1.0.0-cp27-none-linux_armv7l.whl
 - sudo pip install tensorflow-1.0.0-cp27-none-linux_armv7l.whl
 - sudo pip uninstall mock 
 - sudo pip install mock

# 6. IDE
 - sudo pip install jupyter [Link](http://mmays.hatenablog.com/entry/2016/09/25/165644)
 - jupyter notebook --allow-root

# 7. AP Mode 
- [GUI Config](http://askubuntu.com/questions/180733/how-to-setup-an-access-point-mode-wi-fi-hotspot)

- CUI Config [Eng](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/), [Kor](http://blog.naver.com/plaonn9/220894020586), [Script](https://gist.github.com/Lewiscowles1986/fecd4de0b45b2029c390)
```bash
apt-get install dnsmasq hostapd
vi /etc/dhcpcd.conf 
vi /etc/network/interfaces
service dhcpd restart
service dhcpcd restart
ifdown wlan0
ifup wlan0
vi /etc/hostapd/hostapd.conf 
/usr/sbin/hostapd /etc/hostapd/hostapd.conf # add to `/etc/rc.local` for start-up service
```
# 8. OBD2 Connection
## INSTALL THE SUPPORTING BLUETOOTH SOFTWARE:
```
apt-get install libusb-dev libdbus-1-dev libglib2.0-dev libudev-dev libical-dev libreadline-dev
# OR apt-get install glib2.0 libdbus-1-dev  libudev-dev
sudo apt-get install bluetooth blueman 

```

## bluez installation
```
cd ~
wget http://www.kernel.org/pub/linux/bluetooth/bluez-5.37.tar.xz
tar xvf bluez-5.37.tar.xz
./bluez-5.37/configure
make
make install
```
https://learn.adafruit.com/install-bluez-on-the-raspberry-pi/installation
## DETECT THE DEVICE - BLUETOOTH
```
lsusb #find OBD Address eg. 0a5c:2101 
lsusb -v -d 0a5c:2101 # show detailed infor.
dmesg | tail # check kernel msg eg. `Bluetooth: RFCOMM TTY layer initialized`
```

## LINKING the COMM PORT: SYMBOLIC vs HARD
```
ls -l /dev/ttyS*
ls -l /dev/rf*
sudo chmod 766 /dev/rfcomm0
sudo rm /dev/ttyS3
sudo ln /dev/rfcomm0 /dev/ttyS3
sudo chmod 766 /dev/ttyS3
```
- [How to enable BLUETOOTH in Ubuntu 10.04 for a BLUETOOTH ODBII Code Reader.](https://ubuntuforums.org/showthread.php?t=901550&page=5)
- [Bluetooth in RFCOMM mode (as a serial port)](https://www.raspberrypi.org/forums/viewtopic.php?f=36&t=78838)

- [BLUETOOTH COMMUNICATION BETWEEN RASPBERRY PI AND ARDUINO](http://www.uugear.com/portfolio/bluetooth-communication-between-raspberry-pi-and-arduino/)

- [Serial over Bluetooth](http://www.raspberry-projects.com/pi/pi-operating-systems/raspbian/bluetooth/serial-over-bluetooth)

# 9. OBD Programming (/w Python)
```
import obd #pip install obd
connection = obd.OBD() # auto-connects to USB or RF port
cmd = obd.commands.SPEED # select an OBD command (sensor)
response = connection.query(cmd) # send the command, and parse the response
print(response.value) # returns unit-bearing values thanks to Pint
print(response.value.to("mph")) # user-friendly unit conversions
```



- 

> [ref](http://python-obd.readthedocs.io/en/latest/#installation)


- http://www.patrickmin.com/linux/tip.php?name=obd2