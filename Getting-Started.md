This page will help you get started with using NeManager.

### Table of Contents
* [CentOS](#centos)
* [Ubuntu](#ubuntu)
* [Windows](#windows)

#### Creating an account
1. Go to the panel at https://panel.nemanager.com/
2. Click on **Register**.
3. Complete the form and click on **Register**.
4. Go to your email client and find the activation email.
5. Click on '**Click here to activate your account!**' to continue the setup.
6. Complete the form and click on **Activate**.
7. Login and you're done!

# Getting started
## CentOS
_Keep in mind that the guide below was made on a clean minimal installation of CentOS 6.5 x86_64_
### Running the wrapper
1. Make sure everything is up to date with **`yum update -y`**
2. Install missing libraries if you haven't already with **`yum install gtk2.i686 -y`**
3. To download the latest wrapper wrapper, you will need to install **`wget`** if you haven't already with **`yum install wget -y`**
4. Java is required to start a server, you can usually install it with **`yum install java7 -y`**
5. Download the latest wrapper with **`wget https://nemanager.s3.amazonaws.com/wrapper/lin/NeMa`**
6. If needed run **`chmod 711 ./NeMa`** to give the wrapper the correct permissions to run.
7. Start the wrapper with **`./NeMa`**
8. **IMPORTANT**: Keep note of the key that is generated upon starting the wrapper for the first time. _(To generate a new key remove `data/nema.key` and restart the wrapper.)_

### Linking the wrapper to the panel
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**.
3. Click on **Add Wrapper**.
4. Use the following template to fill in the form:<br>
`Name` | The name to be shown on the panel when accessing the wrapper.<br>
`Host` | The IP address to the server where the wrapper is located.<br>
`Wrapper port` | The port the wrapper is running on _(Usually **20000**)_.<br>
`Wrapper key` | This is the key you took note of in the previous part.<br>
`IPs and Ports` | This part is **optional** if you want to specify other ips and port ranges that you want to use.
5. Click on **Add** to add this wrapper to the panel.

### Creating a server
_**Note**: Make sure to add any server .jar files you want to be able to use to the folder `jars` inside the NeManager root folder._

1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**.
3. Select the wrapper you want to add a server on and click on **Add Server**.
4. Use the following template to fill in the form:<br>
`Name` | The name to be shown on the panel when accessing the server.<br>
`IP and Port` | The IP and Port you want to use.<br>
`Minimum RAM` | This is the minimum amount of ram you want the server to use in megabytes.<br>
`Maximum RAM` | This is the maximum amount of ram you want the server to use in megabytes.<br>
`Server Type` | This is the type of server you are going to be running.<br>
`Server Jar` | This is the jar you want the server to use when running. _(Check out the note before the steps in this section)_<br>
`Startup Arguments` | This is **optional** and should only be used if you know what you're doing. Self explanatory.<br>
`Public` | Set this to _Yes_ if you want your server to be shown on the main website serverlist.<br>
5. Click on **Add** to add this server to the selected wrapper.

## Ubuntu
_Keep in mind that the guide below was made on a clean minimal installation of Ubuntu 14.04.1 Server x86_64_<br>
Credits to [Peter K](https://twitter.com/PeterKr46).
### Running the wrapper
1. Make sure everything is up to date with **`sudo apt-get update -y`**
2. To download the latest wrapper, you will need to install **`wget`** if you haven't already with **`sudo apt-get install wget -y`**
3. Java is required to start a server, you can usually install it with **`sudo apt-get install default-jre -y`**
4. Download the latest wrapper with **`wget https://nemanager.s3.amazonaws.com/wrapper/lin/NeMa`**
5. Change the required files to executables by running the following commands **`chmod +x NeMa`**
6. Change the owner with **`sudo chown USER * -R`**. _Replace USER with your username_
7. Start the wrapper with **`./NeMa`**
8. **IMPORTANT**: Keep note of the key that is generated upon starting the wrapper for the first time. _(To generate a new key remove `data/nema.key` and restart the wrapper.)_

### Linking the wrapper to the panel
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**.
3. Click on **Add Wrapper**.
4. Use the following template to fill in the form:<br>
`Name` | The name to be shown on the panel when accessing the wrapper.<br>
`Host` | The IP address to the server where the wrapper is located.<br>
`Wrapper port` | The port the wrapper is running on _(Usually **20000**)_.<br>
`Wrapper key` | This is the key you took note of in the previous part.<br>
`IPs and Ports` | This part is **optional** if you want to specify other ips and port ranges that you want to use.
5. Click on **Add** to add this wrapper to the panel.

### Creating a server
_**Note**: Make sure to add any server .jar files you want to be able to use to the folder `jars` inside the NeManager root folder._

1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**.
3. Select the wrapper you want to add a server on and click on **Add Server**.
4. Use the following template to fill in the form:<br>
`Name` | The name to be shown on the panel when accessing the server.<br>
`IP and Port` | The IP and Port you want to use.<br>
`Minimum RAM` | This is the minimum amount of ram you want the server to use in megabytes.<br>
`Maximum RAM` | This is the maximum amount of ram you want the server to use in megabytes.<br>
`Server Type` | This is the type of server you are going to be running.<br>
`Server Jar` | This is the jar you want the server to use when running. _(Check out the note before the steps in this section)_<br>
`Startup Arguments` | This is **optional** and should only be used if you know what you're doing. Self explanatory.<br>
`Public` | Set this to _Yes_ if you want your server to be shown on the main website serverlist.<br>
5. Click on **Add** to add this server to the selected wrapper.

## Windows
### Running the wrapper
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Download** in the navigation bar.
3. Click on the **Windows Flag**.
4. Save to desired folder.
5. Doubleclick **`NeMa.exe`** and you're done!
6. **IMPORTANT**: Keep note of the key that is generated upon starting the wrapper for the first time. _(To generate a new key remove `data/nema.key` and restart the wrapper.)_

### Linking the wrapper to the panel
1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**.
3. Click on **Add Wrapper**.
4. Use the following template to fill in the form:<br>
`Name` | The name to be shown on the panel when accessing the wrapper.<br>
`Host` | The IP address to the server where the wrapper is located.<br>
`Wrapper port` | The port the wrapper is running on _(Usually **20000**)_.<br>
`Wrapper key` | This is the key you took note of in the previous part.<br>
`IPs and Ports` | This part is **optional** if you want to specify other ips and port ranges that you want to use.
5. Click on **Add** to add this wrapper to the panel.

### Creating a server
_**Note**: Make sure to add any server .jar files you want to be able to use to the folder `jars` inside the NeManager root folder._

1. Login to the panel at https://panel.nemanager.com/
2. Click on **Settings** in the top right corner, then click on **Servers**.
3. Select the wrapper you want to add a server on and click on **Add Server**.
4. Use the following template to fill in the form:<br>
`Name` | The name to be shown on the panel when accessing the server.<br>
`IP and Port` | The IP and Port you want to use.<br>
`Minimum RAM` | This is the minimum amount of ram you want the server to use in megabytes.<br>
`Maximum RAM` | This is the maximum amount of ram you want the server to use in megabytes.<br>
`Server Type` | This is the type of server you are going to be running.<br>
`Server Jar` | This is the jar you want the server to use when running. _(Check out the note before the steps in this section)_<br>
`Startup Arguments` | This is **optional** and should only be used if you know what you're doing. Self explanatory.<br>
`Public` | Set this to _Yes_ if you want your server to be shown on the main website serverlist.<br>
5. Click on **Add** to add this server to the selected wrapper.