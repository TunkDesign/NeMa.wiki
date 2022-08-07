The NeManager wrapper configuration file **`NeManager.ini`** is devided into 4 sections. We will try to explain every section and its keys and values as best as we can.

The configuration file is formatted as `key = value`, and comments are prefixed with a `;`

## [Security]

`hosts` | **Default value:** _['http://panel.nemanager.com', 'https://panel.nemanager.com']_<br>
This is a list of hosts that will be allowed to connect to the wrapper. Editing this is not recommended unless you know what you are doing.

`encoding` | **Default value:** _ISO-8859-1_<br>
This is the encoding that will be used when processing data.

`polling` | **Default value:** _0.1_<br>
This is the rate of which the wrapper sends and recieves data from the panel.

## [Java]

`path` | **Default value:** _java_<br>
This is the path to your java installation. This can be `java` if a system path has been set.

`vm` | **Default value:** _client_<br>
This is the type of Virtual Machine that java should start. Changing this to `server` allows the use of the server JVM which improves performance. (This is not installed by default and requires JDK)

## [Wrapper]

`port` | **Default value:** _20000_<br>
This is the port the wrapper should run on. If you want more than one wrapper running on the same machine, you will need to change this. You can also change this number if you don't want the wrapper to listen on the default port.

`ip` | **Default value:** _0.0.0.0_<br>
This is the ip the wrapper should listen on. 0.0.0.0 being all interfaces/available ips.

`ftp` | **Default value:** _20021_<br>
This is the port the wrapper file manager should run on.

`backups` | **Default value:** _/backups_<br>
This is where the wrapper should save the backup it generates.

`servers` | **Default value:** _/servers_<br>
This is where the wrapper should store the servers you have added.

`jars` | **Default value:** _/jars_<br>
This is where all of your server .jar files are located for the wrapper to use.

## [Console]

`colorsevere` | **Default value:** _True_<br>
This will show `SEVERE` errors inside the console as red.

`colorwarning` | **Default value:** _True_<br>
This will show `WARNING` errors inside the console as orange.

`colorinfo` | **Default value:** _False_<br>
This will show `INFO` strings inside the console as gray.