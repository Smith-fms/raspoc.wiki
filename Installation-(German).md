-- Schritt 1:<br>
RTL_SDR kompilieren:<br>
`# Install dependencies`<br>
`sudo apt-get update `<br>
`sudo apt-get -y install git cmake build-essential libusb-1.0 qt4-qmake libpulse-dev libx11-dev`<br>

`# Fetch and compile rtl-sdr source`<br>
`mkdir -p ~/src/ `<br>
`cd ~/src/ `<br>
`git clone git://git.osmocom.org/rtl-sdr.git`<br>
`cd rtl-sdr `<br>
`mkdir build && cd build`<br>
`cmake ../ -DINSTALL_UDEV_RULES=ON && make && sudo make install `<br>
`sudo ldconfig`<br>

-- Schritt 2:<br>
<br>
Multimon-NG kompilieren und installieren:<br>
`sudo su -`<br>
`apt-get install libpulse-dev libx11-dev qt4-qmake git cmake build-essential`<br>
`git clone https://github.com/EliasOenal/multimonNG.git `<br>
`cd multimonNG/ `<br>
`mkdir build`<br>
`cd build `<br>
`qmake ../multimon-ng.pro && make && make install`<br>

-- Schritt 3:<br>
Pyton MySQL-Support installieren:<br>
(Das raspoc-Script benutzt eine nicht in der Standardversion von Python vorhandene MySQL-Libary welche noch installiert werden muss)<br>

`wget "http://dev.mysql.com/get/Downloads/Connector-Python/mysql-connector-python-1.0.9.tar.gz/from/http://cdn.mysql.com/" -O mysql-connector.tar`<br>
`tar xfv mysql-connector.tar`<br>
`cd mysql-connector-python*`<br>
`chmod +x ./setup.py `<br>
`sudo ./setup.py install`<br>

-- Schritt 4:<br>
Ordner für raspoc anlegen:<br>
<br>
`mkdir /home/pi/py-sripte && cd /home/pi/py-sripte`<br>
`git clone https://github.com/Smith-fms/raspoc.git`<br>
<br>
-- Schritt 5:<br>
Script ausführbar machen:<br>
<br>
`cd raspoc`<br>
`sudo chmod +x *`<br>
<br>
-- Schritt 6:
Testen. <br>
`sudo ./multimon_rtl_mysql.py [KANAL] [DEVICENUMBER] [DEMOD1] [DEMOD2] [DEMOD3]`<br>
(Parameter siehe README)<br>
<br>
(-- Schritt 7:)<br>
Autotart:<br>
Ich verweise dafür auf:<br>

[Autostart raspberry pi](http://www.forum-raspberrypi.de/Thread-tutorial-autostart-eines-python-script?pid=24741#pid24741)

