The NeManager wrapper configuration file **`NeManager.ini`** is devided into 3 sections. We will try to explain every section and its keys and values as best as we can.

The configuration file is formatted as `key=value`, and comments are prefixed with a `;`

## [Wrapper]

`FirstStart` | **Default value:** _False_<br>
If you want the wrapper to reset all configs and start all over again, set this to **True** and restart the wrapper.

`Port` | **Default value:** _20000_<br>
This is the port the wrapper should run on. If you want more than one wrapper running on the same machine, you will need to change this. You can also change this number if you don't want the wrapper to listen on the default port.

`SecretKey` | **No default value**<br>
The SecretKey is a key required for the panel to talk to the wrapper. It acts as a way to authenticate the panel, so your server can't be controlled from another source other than NeManager. This is empty as default and you need to enter it yourself. So go to https://panel.nemanager.com/servers/ and click on **Show Secret Key** on the desired server, copy it, and then paste it here.

`Debug` | **Default value:** _False_<br>
If you want to know some more detailed stuff the wrapper is doing, change this to True and it will print some, hopefully, useful information.

`AutoUpdate` | **Default value:** _True_<br>
The wrapper is automatically set to update whenever a new update becomes available. This will not stop your server and update whenever the wrapper want, it will update the wrapper next time you start it. If you do not wish for the wrapper to update automatically, change this to **False** and restart the wrapper.

## [Minecraft]

`JVM` | **Default value:** _client_<br>
This is where you can change which Java Virtual Machine the wrapper should use. If you do not know what to do with this, leave it be.

`RestartOnCrash` | **Default value:** _True_<br>
The wrapper is automatically set to restart your Minecraft server whenever it crashes. This will ensure your server is always online. If you do not want it to restart on crash, or if you are testing a plugin, change this to **False** and restart the wrapper.

`MaxMemory` | **Default value:** _1024_<br>
This is the maximum amount of RAM your Minecraft server can use in megabytes. You can change this to anything you want, but values less than 1024, or 1 gigabyte, are not recommended.

`MinMemory` | **Default value:** _256_<br>
This is the minimum amount of RAM your Minecraft server can use in megabytes. You can change this to anything you want.

`Path` | **Default value:** _/minecraft/_<br>
This is the directory your Minecraft server will be runned from. If you want to rename it, or have multiple server directories just change this to the appropriate folder name and restart the wrapper.

`Args` | **No default value**<br>
If you want to start Minecraft with custom arguments, change this accordingly. This is for advanced users only!

## [Server]

`Brand` | **Default value:** _vanilla_<br>
Different server softwares require different arguments to run, so we've supplied you with the most common, so you don't have to add your own arguments for it to run properly. If you change to another server software, change this!

`JarName` | **Default value:** _minecraft_server_<br>
If you ever change the name of your server .jar file, you will need to change this, or the wrapper will not find the correct file to run.