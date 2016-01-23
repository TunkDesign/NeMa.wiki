On this page, we will be going through the different pages of NeManager and what they do. Every page will be explained in detail to give you a better understanding on how everything works.

#Login
This is the first page everyone will ever see when accessing NeManager. Think of this page like the gate to a castle, it is keeping the bad guys out and the good guys in. To access the rest of NeManager, you must first go through this gate. From this page you can go to either the [Register](#register) page or the [Forgot password](#forgot-password) page. 
When you have successfully logged in, you will be taken to the NeManager [Dashboard](#dashboard) where you will get an overview of your servers.

_Here's a preview of the login page:_

![Login form](http://i.imgur.com/LE4AXiF.png)

#Register
This is the page almost everyone needs to go through first to get access to what NeManager has to offer. _(We explain why not everyone needs to use this page on the [Add Account](#add-account) page.)_

When accessing this page, you will notice that there's no way to enter your name or the password you want. On top of needing to enter a Captcha, it is to prevent spam accounts from bogging up our systems. Although not being able to enter them here doesn't mean there's no need for a password. As you may have seen on the login page, there's a requirement for a password along with an email address. You will be able to give us your name and set a password on the [Activation](#activation) page.

_Here's a preview of the register page:_

![Register form](http://i.imgur.com/sZkjy5a.png)

After completing the form on this page, you will recieve an email that includes a welcome message and a link to activate your account!

_Here's a preview of the welcome email:_

![Welcome email](http://i.imgur.com/o8tvLhM.png)

#Activation
This is where you enter your name and set a password to protect your account. After you have filled out this form and clicked on Activate you will be taken back to the login page and a message will appear confirming that you have activated your account. It is now safe to login.

_Here's a preview of the activation page:_

![Activation page](http://i.imgur.com/VECTgkB.png)

#Dashboard
The dashboard will give you an overview of your servers. Here you can see if a server is online or offline, the ping, how many players each server it has and what version/server software it is running. Clicking on a server either in the quick list or in the default view will take you to that [Server](#server)'s control panel.

_If a server wrapper/daemon is offline, it will be replaced by a box that looks like this:_
![Wrapper offline](http://i.imgur.com/Eyub2sN.png)

_Here's a preview of the dashboard:_
![Dashboard](http://i.imgur.com/qRTjAIl.png)

This is also the first time you'll be seeing the navigation bar. It is very easy to navigate and fairly straight to the point. You have the two main buttons, the Dashboard button and the [Download](#download) button. They're going to be used the most, so they're fully visible all the time.

You also have two buttons to the right with dropdown lists. The first button called "Support" will have support related links for easy access.

_Here's a preview of the Support dropdown:_

![Support dropdown](http://i.imgur.com/0ucsiuh.png)

The first link called "Report Bug" will take you to the [Issues](https://github.com/TunkDesign/NeMa/issues) page of this GitHub repo, which is where you can submit any bug reports and issues you may come across.

The second link, "NeManager Wiki", will take you to the [Wiki](https://github.com/TunkDesign/NeMa/wiki) homepage. At which you can find all kinds of information and help on how to fully use NeManager. (Duh, you're already here and reading this article!)

The third link is something for the programmers out there, the "[NeManager API](https://panel.nemanager.com/docs/api/)"! This allows you to use NeManager from outside of NeManager.(Gasp! Mind blowing!) You can find all the current actions on the [Actions](https://panel.nemanager.com/docs/api/models/) list.

_Here's a preview of the Settings dropdown:_

![Settings dropdown](http://i.imgur.com/cTgu0so.png)

This is where you will find any pages that you can use to modify things within NeManager, such as adding new servers or changing your name.

The first link, "[Servers](#servers)", gives you an editable overview of your current servers and wrappers. 

The second link called "[System](#system)", gives you an overview of the system and allows you to change system related settings. The overview includes things such as license information and API access tokens.

The third link will take you to the "[Account](#account)" page, at which you can change settings related to your account and even enable Two-Factor Authentication!

The fourth link should be self explanatory. Clicking "Logout" will log you out of NeManager, kill your session if you wish, and send you back to the login page with no trace of you ever being logged in.

#Server
This is the control board for your servers. 

_Here's a preview of the main controls:_
![Server Control](http://i.imgur.com/QOTGyVU.png)

##Console
The console is the first page you will see when accessing this page. This is the page you're going to use the most.
This is your standard console that you can use to directly interact with your server. Although it is a reworked version of the default console, it is the same in terms of how the default one works.

##Players
This is a detailed list of connected players. This will also allow you to easily kick and ban someone.

_Here's a preview of the player list:_
![Player manager](http://i.imgur.com/L2wqdRx.png)

Clicking on either "Kick" or "Ban" will trigger a popup allowing you to enter a reason.

_Here's a preview of the player popup:_

![Player popup](http://i.imgur.com/H6JXtoo.png)

##Worlds
The worlds tab shows you a list of worlds on this server, and allows you to remove any of them.

_Here's a preview of the world list:_
![World manager](http://i.imgur.com/KpZb8O9.png)

Clicking "Remove" will show a popup. You will have to agree to removing a world, to prevent accidental removals.

_Here's a preview of the world removal popup:_

![World removal](http://i.imgur.com/sPQqJtd.png)

##Plugins/Mods
The plugin/mods tab will say different things depending on if you're using a server or a modpack. But the features are the same.

_Here's a preview of the plugin list:_

![Plugin management](http://i.imgur.com/TEHsCA8.png)

##Configuration
You will not find an easier way to edit your server config file. This and with instant saving? Can't get much better than this!

_Here's a preview of the configuration tab:_

![Configuration tab](http://i.imgur.com/ACOSdpm.png)

##Backups
Although this tab isn't completely finished as of the writing of this paragraph, it shows what it will include once done. Restore, remove and Save to cloud(!).

_Here's a preview of the backups tab:_

![Backups tab](http://i.imgur.com/Q1qkXMj.png)

##Schedule
You will never have a scheduling system like this in another panel. Our scheduling takes advantage of the cron syntax, allowing you to do essentially everything.

_Here's a preview of the scheduling tab:_
![Schedule tab](http://i.imgur.com/Eb94uNY.png)

We offer two ways of adding more tasks to your schedule.

###The Wizard
The easiest option being the Wizard, which is basically just a point and click type of wizard. It gives you an easy way to schedule tasks.

_Here's a preview of the wizard:_

![Schedule wizard](http://i.imgur.com/aIHtea7.png)

###The Raw Way
This is the way of the pro's. If you know your way around the cron syntax and use it on a regular basis, this shouldn't be a problem for you!

_Here's a preview of the raw input method:_

![Scheduler raw](http://i.imgur.com/Svq68Vx.png)

##Files
This is for the built in FTP server ([currently broken](https://github.com/TunkDesign/NeManager-Wrapper/commit/b36bc9e77286440693a99645e4477dfdf6b9b9f1) as the writing of this paragraph). Use this tab to get the ftp account information to access the files on your server.

This will tab later include a built in ftp client.

_Here's a preview of the files tab:_

![Files tab](http://i.imgur.com/koM1XGZ.png)

#Download
Here you can download the wrapper/daemon that will power your servers. You can choose between the two operating systems, Linux and Windows. The wrapper is very light weight for what it does and barely use any resources on your system of choice.

The requirements for running it on Windows are that you must be running it on Windows Vista and above. It can not be run on Windows XP. (As Microsoft stopped supporting it, we did as well.)

To run it on Linux/Unix you just need anything like CentOS 5 or above. Doesn't have to be CentOS, but it is recommended.

If you need help installing/setting up NeManager, check out the [Wrapper Setup](https://github.com/TunkDesign/NeMa/wiki/Getting-Started#wrapper-setup)

_Here's a preview of the download page:_

![Download page](http://i.imgur.com/N5DtC4G.png)

#Servers
This is where you will be able to add, edit and remove daemons and or servers you have added. The design of this page should be almost identical to the [Dashboard](#dashboard) to make it easier for you. The sidebar shows the current amount of servers and wrappers you have, and how many you can have. When you reach the maximum in each category, you will notice that the "[Add Wrapper](#add-wrapper)" and "[Add Server](#add-server)" buttons disappear. 

The button functions on the daemon/wrapper boxes are quite easy to understand by just looking at them, but we'll explain them anyway.

![Wrapper Layout](http://i.imgur.com/szxah30.png)

##### Wrapper Title
There are three buttons next to the daemon title.

The green one with a plus-sign and the text "[Add Server](#add-server)" is pretty self-explanatory. It will take you to the form to add another server to that daemon.

The blue button with a wrench will take you to the daemon [Edit](#edit-wrapper) page, where you will be able to change daemon settings.

The red button to the far right with a trashcan is pretty obvious as well. It will take you to the page where you can [Remove the Wrapper](#remove-wrapper).

##### Wrapper Servers
The servers that are added to a wrapper only have 2 buttons. They a also very self-explanitory and does the same as above but with the selected server instead.

The blue button with a wrench will take you to the [Edit Server](#edit-server) page, allowing you to change server related settings.

The red trashcan will go to the [Remove Server](#remove-server) page, giving you the option to remove the selected server and generating a backup.

_Here's a preview of the servers page:_
![Servers page](http://i.imgur.com/tbV77DS.png)

#Add Wrapper
This is the page you will first see when adding a new wrapper/daemon to NeManager. Filling out this form will add a wrapper/daemon to your panel.

I will go through the inputs you will find on this page, because they can seem confusing at first, but I assure you, they're not.

#####Name
As the name suggest (see what I did there?), it is the display name. This is the piece of text that will help you identify your wrapper/daemon within NeManager.

_Here's a preview of what it looks like:_

![Wrapper name preview](http://i.imgur.com/tnBgWqe.png)

#####Host
This is where you enter the IP/URL of where your wrapper/daemon is located. To easily find out on any computer go to [Google](https://google.com), search "ip" and Google will tell you what your IP is.

_Here's a preview of what that could look like:_

![Google IP search](http://i.imgur.com/P7t9287.png)

#####Wrapper port
Unless you haven't changed any [Configuration](https://github.com/TunkDesign/NeMa/wiki/Configuration) settings, this should be 20000. Don't change this unless you know what you're doing. 

#####Wrapper key
This is the part that can be confusing to most. "Wrapper key? I need a key?". Yes, this is the identification key that only shows up once when starting the wrapper/daemon. It is a private key and should **never** is a million years, be shown to anyone, or posted publically. This allows NeManager and only your panel to securely talk to the wrapper/daemon. 

_Here's the key that shows up the first time you're starting your wrapper:_

![Wrapper secret key](http://i.imgur.com/n2o2IjQ.png)

Don't worry, I am not showing everyone your key by displaying this image. The key is a randomly generated **unique** key. It will never be the same as anyone.

#####IPs and Ports
This one is completely optional and is there to give more flexibility to sysadmins. Here you can assign more IP's for servers to use.

_Here's a preview of what it looks like with more ips added:_
![Wrapper ips and ports](http://i.imgur.com/GiZHPub.png)

_Here's a preview of the wrapper adding page:_
![Add a wrapper](http://i.imgur.com/6Go76Yi.png)

#Add Server
This is where you will be able to add servers to a wrapper/daemon. I will also go through the input boxes of this form to give you a better understanding on how it works. 

#####Name
As the wrapper adding page, this is the display name. This will help you identify your server after adding it.

#####Available IPs
Remember the optional [IP's and Ports](#ips-and-ports) setting when you added a wrapper? If you didn't specify anything in those boxes, we will have done that automatically for you. Select the IP you want to assign the server to.

#####Available Ports
After selecting an IP, you will be able to set a port for your server. The default range should be 25565 (Default) to 25575, allowing you to select what port you want your server to run on.

#####Minimum RAM
This is what the absolute minimum of ram, in megabytes, the server should use.

#####Maximum RAM
This is the absolute maximum amount of ram, also in megabytes, that the server should use.

#####Server Type
There are quite a few types of Minecraft servers out there. This list will tell you what NeManager can run, so just select what you plan on using.

#####Server Jar
No server jars will be provided with NeManager, this is because the laws prevent us from doing so. So instead you will need to add your own to the wrapper/daemon folder called "jars", before you can use NeManager.

#####Startup Arguments
This is optional, and pretty self explanitory for sysadmins that need it. So I won't go into detail to what it does.

#####Public
This is whether or not you want your server to be shown in the public server list at the main website, [nemanager.com](http://nemanager.com). Only set this to true if you want your server to be shown as public. This doesn't affect any server settings at all, and is just for us to see if you want to show it on the website or not.

_Here's a preview of the server adding page:_
![Add a server](http://i.imgur.com/YBnoeMv.png)

#Edit Wrapper
This page is used if you need to update your secret key, or need to change something.

_See [Add Wrapper](#add-wrapper) for more information._

#Remove Wrapper
This is the page you will see when you want to remove a wrapper. You will know what to do when going to this page.
All you need to do is type "DELETE" in the only input box, and set "Backup" to _YES_ if you want a backup sent to you (For users on the premium plan only!).

Something to note is that this will not actually delete the actual wrapper files from the computer/server it is running on. It will only delete the server files and the data related to the wrapper/servers inside of NeManager.

_Here's a preview of the wrapper removal page:_
![Remove a wrapper](http://i.imgur.com/xm3fkqR.png)

#Edit Server
This page is used if you need to change server related settings.

_See [Add Server](#add-server) for more information._

#Remove Server
This page is identical to the [wrapper removal](#remove-wrapper) page in terms of function and design, so _see [Remove Wrapper](#remove-wrapper) for more information._

#System
This is the "landing" page of the system pages. This page shows you your current license status, and if no license has been purchased it will show you directions on how to purchase one and a button to the [Purchase](#purchase)page. This "landing" page also gives you the ability to [Generate Token](#generate-token)s for the [NeManager API](https://panel.nemanager.com/docs/api/)

_Here's a preview of the system page:_
![System page](http://i.imgur.com/zfVSM51.png)

There are 4 other pages you can access from the landing page.

The first one is the [Logs](#logs), which will show you a list of every action that has been made within NeManager from any of the users on your panel.

The second one is a list of the current [Accounts](#accounts) on this panel. Including yourself.

The third one is a list of all permission [Groups](#groups). These are for restricting certain areas within NeManager.

The fourth and last page, is an [About](#about) page, with a list of all the current technologies that NeManager is built upon.

#Generate Token
There's nothing to really describe about this popup. The only thing to note is that if you want someone to be able to modify something on your NeManager installation, from a distance, you need to check the "write data" checkbox.

_Here's a preview of the token generation popup:_

![Token Generation](http://i.imgur.com/XeYn8v3.png)

#Remove Token
To remove a token, just click the red trashcan button after generating a token.

Here's a preview of what it will look like:_

![Token removal](http://i.imgur.com/NTquHm5.png)

**Note:** You need to accept the deletion. The process is just like, [Removing a wrapper](#remove-wrapper) and [Removing a server](#remove-server).

#Logs
NeManager will log any action within NeManager, so you (and us), can see everything that happens and will help us find out who did what if something goes wrong.

_Here's a preview of the logs page:_
![Logs page](http://i.imgur.com/AcNYMz5.png)

#Accounts
This is a list of all accounts that has been connected to your NeManager installation. You will usually be at the top, placed in the group "Superuser". This means that you have access to everything and can't be changed, or removed by anyone.

As you may notice about the preview below is that there's a column called "Secured" and everyone but Thomas Palmer has it. NeManager includes [Two Factor Authentication](#two-factor-authentication), which is a very simple way to make your account very secure. Although it is recommended, Thomas don't actually need it because his permission group doesn't give him access to anything of importance. Thomas is not trusted with those things.

_Here's a preview of the account list:_
![Account list](http://i.imgur.com/WRK3Vy8.png)

From this page you will be able to [Add Account](#add-account)s, [Edit Account](#edit-account)s and [Remove Account](#remove-account)s. You will be able to find those buttons very easily.

#Add Account
There's not much you need to add a new account to your NeManager installation. All you need is the email of a person you want to invite to help you with your servers. Well, you may want to [Add a Group](#add-group) with special permissions, if you don't want to use the default permissions.

_Here's a preview of the account adding page:_
![Add account](http://i.imgur.com/qCg8bLX.png)

#Edit Account
If you ever need to change the permission group of a user, you will need to edit their account. This page is exactly like the [Add Account](#add-account) page, except you can't change their email address.

_See [Add Account](#add-account) for more information._

#Remove Account
As any previous removal page, this procedure is the same. It is kept the same to make it easier for users.

_See [Remove Wrapper](#remove-wrapper) for more information._

#Groups
This page will show you a list of the current permission groups, and give you the ability to [Add a Group](#add-group), [Edit a Group](#edit-group) or [Remove a Group](#remove-group). As with any previous list, this functions the same.

_Here's a preview of the permission groups:_
![Group list](http://i.imgur.com/HI58AfH.png)

#Add Group
This is one of the most advanced pages you will come across when using NeManager. This page allows you to basically do anything with the permissions system NeManager has. I think it is safe to say that no other panel will allow you to do this much with their permissions.

To change the permissions of a user, all you need to do is to create a group using this page with the permissions you want the user to have and simply change their permission group. _See [Add Account](#add-account) for more information._

_Here's a preview of the group adding page:_
![Add Group](http://i.imgur.com/garZSEx.png)
_Due to the size of this page, we are not able to show you the entire page. You will have to see it by yourself to understand._

#Edit Group
As with any previous edit pages, this is simply a copy of the [Add Group](#add-group) page.

_See [Add Group](#add-group) for more information._

#Remove Group
To keep the design simple, we keep the same layout throughout the whole software.

_See [Remove Wrapper](#remove-wrapper) for more information._

#About
Here's all the people and technologies that helped make NeManager a thing. If you get time, make sure to check them out! We couldn't have done it without them!

_Here's a preview of the about page:_
![About page](http://i.imgur.com/ncG7WNe.png)

#Account
This is your own account settings. The settings you find on this page correspond to your account, and yours only. This gives you the ability to change the language and styling of NeManager. As time passes, more and more languages and styles will get added.

You can change you name, but not your email (for reasons) and toggle email notifications on an off. Email notifications are default turned on, so if you don't want any email notifications, turn this off.

From here you can even turn on [Two-Factor Authentication](#two-factor-authentication), to make your account even more secure!

_Here's a preview of the account page:_
![Account settings](http://i.imgur.com/5NB5qU8.png)

#Two-Factor Authentication
This is one of the more important pages you will find within NeManager. This will allow you to enable that extra protection to your account.

This page is pretty self-explanitory and has most of its information on the page already, so I won't go into detail on what it is here. Just check it out! :)

_Here's a preview of the two-factor authentication page:_
![TFA](http://i.imgur.com/UN6okX4.png)