![](http://i.imgur.com/DxKYyIp.png)

1. Ubuntu install 
 - apt-get purge wolfram-engine
 - extend swap 100M -> 1000M
 - wget https://bootstrap.pypa.io/get-pip.py
 - python get-pip.py
2. [ROS install](http://wiki.ros.org/ROSberryPi/Installing%20ROS%20Kinetic%20on%20the%20Raspberry%20Pi)
3. [miniconda](https://conda.io/miniconda.html): python 2.7 32bit
 - <del> wget http://repo.continuum.io/miniconda/Miniconda2-latest-Linux-armv7l.sh </del>
4. OpenCv
 - sudo apt-get install python-opencv
 - sudo pip install imutils
5. Tensorflow For Python 2.7 [Link](https://github.com/samjabrahams/tensorflow-on-raspberry-pi#installing-from-pip) 
 - wget https://github.com/samjabrahams/tensorflow-on-raspberry-pi/releases/download/v1.0.0/tensorflow-1.0.0-cp27-none-linux_armv7l.whl
 - sudo pip install tensorflow-1.0.0-cp27-none-linux_armv7l.whl
 - sudo pip uninstall mock 
 - sudo pip install mock
6. IDE
 - sudo pip install jupyter [Link](http://mmays.hatenablog.com/entry/2016/09/25/165644)
 - jupyter notebook --allow-root
7. AP Mode 
 - USING YOUR NEW RASPBERRY PI 3 AS A WIFI ACCESS POINT WITH HOSTAPD : [Eng](https://frillip.com/using-your-raspberry-pi-3-as-a-wifi-access-point-with-hostapd/), [Kor](http://blog.naver.com/plaonn9/220894020586), [Script](https://gist.github.com/Lewiscowles1986/fecd4de0b45b2029c390)