This page will help you get started with using the NeManager Wrapper.

### Table of Contents
* [CentOS](#centos)
* [Ubuntu](#ubuntu)
* [Windows](#windows)

### Creating a server inside the Panel
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** and then on **Servers**
3. Click on **Add Server** under the actions to the left.
4. Enter the correct information in the correct places.
5. Click **Add**, and you're done!

## CentOS
_Keep in mind that the guide below was made on a clean minimal installation of CentOS 6.5 x86_64_
### Running the wrapper
1. Make sure everything is up to date with **`yum update -y`**
2. Install missing libraries if you haven't already with **`yum install gtk2.i686 -y`**
3. To download the wrapper archive, you will need to install **`wget`** if you haven't already with **`yum install wget -y`**
4. If not already installed, install **`unzip`** with **`yum install unzip -y`**
5. Java is required to start a server, you can usually install it with **`yum install java7 -y`**
6. Download the archive with **`wget https://panel.nemanager.com/download/lin/archive`**
7. Unzip the archive with **`unzip archive`**
8. If needed run **`chmod 711 run.sh`** and **`chmod 711 bin/*`** to give everything the correct permissions to run.
9. Start the wrapper with **`./run.sh`**

### Connecting the wrapper to the panel
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**
3. Select a server and click the button called **Show Secret Key**
4. Copy that key with `CTRL+C`
5. Edit the file called `NeManager.ini` in the folder you extracted the archive earlier, by using **`vi NeManager.ini`**, or an editor to your liking.
6. Paste the key you copied after **`SecretKey=`**. So it looks something like this `SecretKey=d41d8cd98f00b204e9800998ecf8427e`
7. Save the file. If you're using the `vi` editor, press escape and type `:wq`, then press enter. 
8. Start or restart the wrapper and you're ready to go! You should be able to access your server via the panel now.

## Ubuntu
_Keep in mind that the guide below was made on a clean minimal installation of Ubuntu 14.04.1 Server x86_64_

Credits to [Peter K](https://twitter.com/Serzerar).
### Running the wrapper
1. Make sure everything is up to date with **`sudo apt-get update -y`**
2. To download the wrapper archive, you will need to install **`wget`** if you haven't already with **`sudo apt-get install wget -y`**
3. If not already installed, install **`unzip`** with **`sudo apt-get install unzip -y`**
5. Java is required to start a server, you can usually install it with **`sudo apt-get install default-jre -y`**
6. Download the archive with **`wget https://panel.nemanager.com/download/lin/archive`**
7. Rename the file you just downloaded with **`mv archive nema.zip`**
8. Unzip the archive with **`unzip nema.zip`**
9. Change the required files to executables by running the following commands **`chmod +x run.sh`** and **`chmod +x bin/NeMa`**
10. Change the owner with **`sudo chown USER * -R`**. _Replace USER with your username_
11. Start the wrapper with **`./run.sh`**

### Connecting the wrapper to the panel
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**
3. Select a server and click the button called **Show Secret Key**
4. Copy that key with `CTRL+C`
5. Edit the file called `NeManager.ini` in the folder you extracted the archive earlier, by using **`vi NeManager.ini`**, or an editor to your liking.
6. Paste the key you copied after **`SecretKey=`**. So it looks something like this `SecretKey=d41d8cd98f00b204e9800998ecf8427e`
7. Save the file. If you're using the `vi` editor, press escape and type `:wq`, then press enter. 
8. Start or restart the wrapper and you're ready to go! You should be able to access your server via the panel now.

## Windows
### Running the wrapper
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Download** in the navigation bar.
3. Click on the **Windows Flag**.
4. Save to desired folder.
5. Doubleclick **`NeMa.exe`** and you're done!

### Connecting the wrapper to the panel
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**
3. Select a server and click the button called **Show Secret Key**
4. Copy that key with `CTRL+C`
5. Open the file named `NeManager.ini` with a text editor of your choice. _Anything but regular notepad is recommended_
6. Paste the key you copied after **`SecretKey=`**, so it looks something like this `SecretKey=d41d8cd98f00b204e9800998ecf8427e`
7. Press save and either Start or restart the wrapper, and you're done!