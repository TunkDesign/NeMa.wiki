This page will help you get started with using the NeManager Wrapper.

## CentOS
_Keep in mind that the guide below was made on a clean minumal installation of CentOS 6.5 x86_64_
### Run the wrapper
1. Make sure everything is up to date with **`yum update -y`**
2. Install missing libraries if you haven't already with **`yum install gtk2.i686 -y`**
3. To download the wrapper archive, you will need to install **`wget`** if you haven't already with **`yum install wget -y`**
4. If not already installed, install **`unzip`** with **`yum install unzip -y`**
5. Java is required to start a server, you can usually install it with **`yum install java7 -y`**
6. Download the archive with **`wget https://panel.nemanager.com/download/lin/archive`**
7. Unzip the archive with **`unzip archive`**
8. If needed run **`chmod 711 run.sh`** and **`chmod 711 bin/*`** to give everything the correct permissions to run.
9. Start the wrapper with **`./run.sh`**
