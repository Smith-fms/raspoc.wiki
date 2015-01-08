-- Schritt 1:<br>
RTL_SDR kompilieren:<br>
`# Install dependencies`
`sudo apt-get update `
`sudo apt-get -y install git cmake build-essential libusb-1.0 qt4-qmake libpulse-dev libx11-dev`

`# Fetch and compile rtl-sdr source`
`mkdir -p ~/src/ `
`cd ~/src/ `
`git clone git://git.osmocom.org/rtl-sdr.git`
`cd rtl-sdr `
`mkdir build && cd build`
`cmake ../ -DINSTALL_UDEV_RULES=ON && make && sudo make install `
`sudo ldconfig`

-- Schritt 2:<br>
<br>
Multimon-NG kompilieren und installieren:
`sudo su -`
`apt-get install libpulse-dev libx11-dev qt4-qmake git cmake build-essential`
`git clone https://github.com/EliasOenal/multimonNG.git `
`cd multimonNG/ `
`mkdir build`
`cd build `
`qmake ../multimon-ng.pro && make && make install`

-- Schritt 3:<br>
Pyton MySQL-Support installieren:<br>
(Das raspoc-Script benutzt eine nicht in der Standardversion von Python vorhandene MySQL-Libary welche noch installiert werden muss)

`wget "http://dev.mysql.com/get/Downloads/Connector-Python/mysql-connector-python-1.0.9.tar.gz/from/http://cdn.mysql.com/" -O mysql-connector.tar`
`tar xfv mysql-connector.tar`
`cd mysql-connector-python*`
`chmod +x ./setup.py `
`sudo ./setup.py install`

-- Schritt 4:<br>
Ordner für raspoc anlegen:<br>

`mkdir /home/pi/py-sripte && cd /home/pi/py-sripte`
`git clone https://github.com/Smith-fms/raspoc.git`

-- Schritt 5:
Script ausführbar machen:

`cd raspoc`
`sudo chmod +x *`

-- Schritt 6:
Autotart:
Ich verweise dafür auf:

[Autostart raspberry pi](http://www.forum-raspberrypi.de/Thread-tutorial-autostart-eines-python-script?pid=24741#pid24741)

