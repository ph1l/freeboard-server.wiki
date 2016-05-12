# Basic Raspian Setup

* Change your password from the default (raspberry)

        $ passwd

* Expand filesystem (and optionally overclock) with raspi-config

        $ sudo raspi-config

* Change your hostname

  replace `respberrypi` with `freeboard` in /etc/hosts and /etc/hostname, then reboot

      $ sudo vi /etc/hosts
      $ sudo vi /etc/hostname 
      $ sudo shutdown -r now
  
* reboot

# Installing freeboard

* Manually installing Oracle Java

        $ wget --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u91-b14/jdk-8u91-linux-arm32-vfp-hflt.tar.gz
        $ sodo mkdir /opt/jdk
        $ sudo tar -C /opt/jdk -zxvf jdk-8u91-linux-arm32-vfp-hflt.tar.gz
        $ sudo update-alternatives --install /usr/bin/java java /opt/jdk/jdk1.8.0_91/bin/java 100
        $ sudo update-alternatives --install /usr/bin/javac javac /opt/jdk/jdk1.8.0_91/bin/javac 100

* Install freeboard

        $ sudo apt-get update
        $ sudo apt-get install git
        $ git clone --branch raspian_jessie --depth=1 https://github.com/ph1l/freeboard-server.git
        $ sudo cp systemd.freeboard.environment /etc/default/freeboard
        $ sudo cp systemd.freeboard.service /etc/systemd/system/freeboard.service
        $ sudo systemctl enable freeboard

* reboot
