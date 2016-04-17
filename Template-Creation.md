If you want NeManager to have another style, you can easily make one with HTML knowledge. Although, before you and everyone else can use it, it needs to be approved by the NeManager staff. This is to make sure everything works correctly and follows the guidelines.

## Recommended
Although giving NeManager a new look is easy, we recommend people have:
* Above avarage HTML and JavaScript knowledge
* Knowledge on how to setup a webserver with PHP and Apache
* [Smarty](http://www.smarty.net/) knowledge

## Guidelines
Common sense is basically the only thing you need, albeit, we need some "rules" so people don't go all crazy.
* **Readable code** - _The approval process will go faster if the code is clean and easy to read. It's just nicer for everyone._
* **Nothing malicious** - _This includes everything from automatic downloading to running your own ads._
* **Keep restrictions** - _This one is important. NeManager has a free plan that is restricted and you need to respect that._
* **Be mature** - _No immature comments or variable names. Keep it clean._
* **No memory leaks** - _Try to use as few resources as possible. The fewer the better._

## Bootstrap - Unfinished
We've included a way to easily create templates. Below is a link to a 'hardcoded' copy of NeManager. This will serve as a bootstrap for you to create your own templates. It will include dummy data and will not require a database or internet connection.

_A download link will be added as soon as it has been finished._

## Template Variables
The template engine we use is based on [Smarty](http://www.smarty.net/) for ease of use.
Below is a list of variables you can use within the .tpl pages.

##### System Wide
Variables you can use in any template file.
* `{$sysversion}` - _NeManager software version._
* `{$language}` - _An object array with the selected language._
* `{$title}` - _The title of the page you currently are on._
* `{$template}` - _The currently selected template._
* `{$page}` - _A parse-friendly string of the loaded page name._
* `{$licensed}` - _True if NeManager has been licensed._
* `{$token}` - _Returns a CSRF-token for forms._
* `{$superuser}` - _True if the logged in user is the current panel's super user (First user)._
* `{$clientip}` - _Returns the current client IP address._
* `{$isbeta}` - _True if BETA is set to true within the NeManager settings._
* `{$user}` - _An array with the data from the logged in user._
 * `{$user.id}` - _ID of the current signed in user._
 * `{$user.email}` - _Email address of the current signed in user._
 * `{$user.firstname}` - _First name of the current signed in user._
 * `{$user.lastname}` - _Last name of the current signed in user._
 * `{$user.group}` - _Group ID of the current signed in user._
 * `{$user.language}` - _Language of the current signed in user._
 * `{$user.template}` - _Template of the current signed in user._
 * `{$user.notifications}` - _True if the signed in user allows email notifications._
 * `{$user.tfa}` - _True if the signed in user has Two-factor authentication enabled._
* `{$form}` - _An array with the data from a submitted form._
 * `{$form.name}` - _'name' being the input name of a form control._
* `{$message}` - _An array with NeManager messages, either from a form or from the software._
 * `{$message.msg}` - _Returns the message string._
 * `{$message.type}` - _Returns the type of message (Error/Warning/Info/Success)._
 * `{$message.code}` - _Return the message code, if available._

##### File specific
Here's the more specific variables that can only be access from set files.

###### Table of Contents
* [account.tpl](#accounttpl)
* [addgroup.tpl](#addgrouptpl)
* [addserver.tpl](#addservertpl)
* [adduser.tpl](#addusertpl)
* [addwrapper.tpl](#addwrappertpl)
* [addgroup.tpl](#addgrouptpl)
* [backup.tpl](#backuptpl)
* [console.tpl](#consoletpl)
* [dashboard.tpl](#dashboardtpl)
* [delgroup.tpl](#delgrouptpl)
* [delserver.tpl](#delservertpl)
* [deluser.tpl](#delusertpl)
* [delwrapper.tpl](#delwrappertpl)
* [delwrapperforce.tpl](#delwrapperforcetpl)
* [download.tpl](#downloadtpl)
* [editgroup.tpl](#editgrouptpl)
* [editserver.tpl](#editservertpl)
* [edituser.tpl](#editusertpl)
* [editwrapper.tpl](#editwrappertpl)
* [footer.tpl](#footertpl)
* [logs.tpl](#logstpl)
* [purchase.tpl](#purchasetpl)
* [server.tpl](#servertpl)
* [servers.tpl](#serverstpl)
* [system.tpl](#systemtpl)
* [tfa.tpl](#tfatpl)

###### account.tpl
* `{$langs}` - _An array with the currently available languages._
 * `{$langs.name}` - _Returns the language name._
 * `{$langs.code}` - _Returns the language short code (English = en etc.)._
 * `{$langs.author}` - _Returns the language translator._
 * `{$langs.link}` - _Returns the translator website, if available._
 * `{$langs.file}` - _Returns the language filename._
* `{$themes}` - _An array with the currently available themes._
 * `{$themes.name}` - _Returns the theme name._
 * `{$themes.author}` - _Returns the theme creator._
 * `{$themes.link}` - _Returns the theme creator website._
 * `{$themes.folder}` - _Returns the theme folder name._

###### addgroup.tpl
* `{$servers}` - _An array of the available servers on the panel._

###### addserver.tpl
* `{$wrapper.id}` - _Returns the wrapper ID._
* `{$is.online}` - _True if the wrapper is online._
* `{$is.authenticated}` - _True if the wrapper connection was successfully authenticated._
* `{$types}` - _An array with the supported server types._
* `{$jar}` - _An array with .jar files available on the wrapper._
* `{$ips}` - _An array with IP and port data._
 * `{$ips[].host}` - _Returns the IP._
 * `{$ips[].min}` - _Returns the lowest port in the port range._
 * `{$ips[].max}` - _Returns the highest port in the port range._

###### adduser.tpl
* `{$groups}` - _An array of the available permission groups on the panel._

###### addwrapper.tpl
* `{$ips}` - _An array populated on submit to display previous data if form submission failed._

###### addgroup.tpl
* `{$servers}` - _An array of the available servers on the panel._

###### backup.tpl
* `{$size}` - _Size of a backup in megabytes._
* `{$created}` - _Creation date of a backup._
* `{$expires}` - _Expiration date of a backup._

###### console.tpl
* `{$console}` - _Returns the console buffer data._

###### dashboard.tpl
* `{$wrappers}` - _An array of the wrappers available on the panel._
 * `{$wrappers[].id}` - _Returns the ID of a wrapper._
 * `{$wrappers[].name}` - _Returns the name of a wrapper._
* `{$servers}` - _An array of the servers available on the panel._
 * `{$servers[].wrapper}` - _Returns the wrapper id a server is in._
 * `{$servers[].id}` - _Returns the ID of a server._
 * `{$servers[].name}` - _Returns the name of a server._
 * `{$servers[].version}` - _Returns the version of a server._
 * `{$servers[].players}` - _Returns the player amount on a server (current/max (0/20))._
 * `{$servers[].ping}` - _Returns the ping in MS of a server._
 * `{$servers[].online}` - _True if a server is online._

###### delgroup.tpl
* `{$group}` - _An array with the selected group data._
 * `{$group.id}` - _Returns the ID of the group._
 * `{$group.name}` - _Returns the name of the group._

###### delserver.tpl
* `{$server.name}` - _Returns the name of the selected server._

###### deluser.tpl
* `{$user.firstname}` - _Returns the first name of the selected user._
* `{$user.lastname}` - _Returns the last name of the selected user._

###### delwrapper.tpl
* `{$wrapper.name}` - _Returns the name of the selected wrapper._

###### delwrapperforce.tpl
* `{$wrapper.name}` - _Returns the name of the selected wrapper._

###### download.tpl
* `{$version}` - _Returns the current wrapper build version._
* `{$lin}` - _Returns the Linux executable download link._
* `{$win}` - _Returns the Windows executable download link._

###### editgroup.tpl
* `{$servers}` - _An array of servers on the panel._
* `{$group}` - _An array of with the data of the selected group._
 * `{$group.id}` - _Returns the ID of the selected group._
 * `{$group.name}` - _Returns the name of the selected group._
 * `{$group.permissions}` - _An array with the group permission data._
   * `{$group.permissions.login}`
    * `{$group.permissions.dashboard}`
    * `{$group.permissions.dashboard_server_version}`
    * `{$group.permissions.dashboard_server_players}`
    * `{$group.permissions.dashboard_server_ping}`
    * `{$group.permissions.dashboard_server_more}`
    * `{$group.permissions.download}`
    * `{$group.permissions.server}`
    * `{$group.permissions.server_status}`
    * `{$group.permissions.server_status_hostname}`
    * `{$group.permissions.server_status_players}`
    * `{$group.permissions.server_status_version}`
    * `{$group.permissions.server_status_ram}`
    * `{$group.permissions.server_status_cpu}`
    * `{$group.permissions.server_status_start}`
    * `{$group.permissions.server_status_stop}`
    * `{$group.permissions.server_status_restart}`
    * `{$group.permissions.server_status_force}`
    * `{$group.permissions.server_console}`
    * `{$group.permissions.server_console_send}`
    * `{$group.permissions.server_console_clear}`
    * `{$group.permissions.server_player}`
    * `{$group.permissions.server_player_ban}`
    * `{$group.permissions.server_player_kick}`
    * `{$group.permissions.server_player_pardon}`
    * `{$group.permissions.server_plugin}`
    * `{$group.permissions.server_plugin_edit}`
    * `{$group.permissions.server_plugin_install}`
    * `{$group.permissions.server_plugin_disable}`
    * `{$group.permissions.server_plugin_remove}`
    * `{$group.permissions.server_world}`
    * `{$group.permissions.server_world_remove}`
    * `{$group.permissions.server_configuration}`
    * `{$group.permissions.server_configuration_edit}`
    * `{$group.permissions.server_backup}`
    * `{$group.permissions.server_backup_publish}`
    * `{$group.permissions.server_backup_download}`
    * `{$group.permissions.server_backup_restore}`
    * `{$group.permissions.server_backup_remove}`
    * `{$group.permissions.server_schedule}`
    * `{$group.permissions.server_schedule_create}`
    * `{$group.permissions.server_schedule_remove}`
    * `{$group.permissions.servers}`
    * `{$group.permissions.servers_full_access}`
    * `{$group.permissions.servers_restricted}`
    * `{$group.permissions.servers_add_wrapper}`
    * `{$group.permissions.servers_add_server}`
    * `{$group.permissions.servers_edit_wrapper}`
    * `{$group.permissions.servers_edit_server}`
    * `{$group.permissions.servers_remove_wrapper}`
    * `{$group.permissions.servers_remove_server}`
    * `{$group.permissions.system}`
    * `{$group.permissions.system_license}`
    * `{$group.permissions.system_license_edit}`
    * `{$group.permissions.system_license_remove}`
    * `{$group.permissions.system_logs}`
    * `{$group.permissions.system_account}`
    * `{$group.permissions.system_account_add}`
    * `{$group.permissions.system_account_edit}`
    * `{$group.permissions.system_account_remove}`
    * `{$group.permissions.system_group}`
    * `{$group.permissions.system_group_add}`
    * `{$group.permissions.system_group_edit}`
    * `{$group.permissions.system_group_remove}`

###### editserver.tpl
* `{$wrapper.id}` - _Returns the wrapper ID._
* `{$is.online}` - _True if the wrapper is online._
* `{$is.authenticated}` - _True if the wrapper connection was successfully authenticated._
* `{$types}` - _An array with the supported server types._
* `{$jar}` - _An array with .jar files available on the wrapper._
* `{$ips}` - _An array with IP and port data._
 * `{$ips[].host}` - _Returns the IP._
 * `{$ips[].min}` - _Returns the lowest port in the port range._
 * `{$ips[].max}` - _Returns the highest port in the port range._
* `{$server}` - _An array with server data._
 * `{$server.name}` - _Returns the name of the server._
 * `{$server.host}` - _Returns the host of the server._
 * `{$server.port}` - _Returns the port of the server._
 * `{$server.minmem}` - _Returns the minimum amount of ram the server can use._
 * `{$server.maxmem}` - _Returns the maximum amount of ram the server can use._
 * `{$server.type}` - _Returns the type of software the server is using._
 * `{$server.jar}` - _Returns the .jar name of the server._
 * `{$server.args}` - _Returns the startup arguments of the server._
 * `{$server.public}` - _True if the server is set to be public._

###### edituser.tpl
* `{$user.firstname}` - _Returns the first name of the selected user._
* `{$user.lastname}` - _Returns the last name of the selected user._

###### editwrapper.tpl
* `{$ips}` - _An array with the IPs and ports available._
 * `{$ips[].min}` - _Returns the lowest port in the port range._
 * `{$ips[].max}` - _Returns the highest port in the port range._
* `{$wrapper}` - _An array with the wrapper data._
 * `{$wrapper.name}` - _Returns the name of the wrapper._
 * `{$wrapper.host}` - _Returns the host of the wrapper._
 * `{$wrapper.port}` - _Returns the port of the wrapper._
 * `{$wrapper.wkey}` - _Returns the key of the wrapper._
 * `{$wrapper.data}` - _An array of IP and port ranges._
   * `{$wrapper[].host}` - _Returns the IP._
    * `{$wrapper[].min}` - _Returns the lowest port in the port range._
    * `{$wrapper[].max}` - _Returns the highest port in the port range._

###### footer.tpl
* `{$hosted.by}` - _Returns a link with the name of the current host._

###### logs.tpl
* `{$logs}` - _An array with action logs recorded on the panel._
 * `{$logs[].id}` - _Returns the log ID._
 * `{$logs[].email}` - _Returns the email of the user who did the action._
 * `{$logs[].time}` - _Returns the time when the log was added._
 * `{$logs[].host}` - _Returns the IP of the user who did the action._
 * `{$logs[].action}` - _Returns the log action._

###### purchase.tpl
* `{$pro}` - _An array with plan data._
 * `{$pro.price}` - _Returns price of the professional plan._
 * `{$pro.currency}` - _Returns currency of the professional plan._

###### server.tpl
* `{$is.online}` - _True if the wrapper is online._
* `{$is.authenticated}` - _True if the wrapper connection was successfully authenticated._
* `{$is.vanilla}` - _True if the server is running vanilla._
* `{$server}` - _An array with the server data._
 * `{$server.id}` - _Returns the ID of the server._
 * `{$server.status}` - _Returns the status of the server._
 * `{$server.host}` - _Returns the IP of the server._
 * `{$server.port}` - _Returns the port of the server._
 * `{$server.key}` - _Returns the identification key of the server._
 * `{$server.type}` - _Returns the software type the server is using._
 * `{$server.config}` - _An array with the server properties data._
   * `{$server.config.default[]}` - _An array with the default server properties._
    * `{$server.config.custom[]}` - _An array with the custom/unused server properties added by mods/plugins._
 * `{$server.ftp}` - _An array with the server ftp data._
   * `{$server.ftp.user}` - _Returns the ftp username._
   * `{$server.ftp.pass}` - _Returns the ftp password._
   * `{$server.ftp.port}` - _Returns the ftp port._
* `{$wrapper}` - _An array with the wrapper data the server is on._
 * `{$wrapper.id}` - _Returns the ID of the wrapper._
 * `{$wrapper.host}` - _Returns the IP of the wrapper._
 * `{$wrapper.port}` - _Returns the port of the wrapper._
 * `{$wrapper.version}` - _Returns the version of the wrapper this server is on._
 * `{$wrapper.latest}` - _Returns the latest build version of the wrapper._

###### servers.tpl
* `{$can_add.server}` - _True if the user can add a server (False if limit has been reached)._
* `{$can_add.wrapper}` - _True if the user can add a wrapper (False if limit has been reached)._
* `{$wrappers}` - _An array with the wrappers on the panel._
 * `{$wrappers[].id}` - _Returns the ID of the wrapper._
 * `{$wrappers[].name}` - _Returns the name of the wrapper._
* `{$servers}` - _An array with the servers on the panel._
 * `{$servers[].wrapper}` - _Returns the wrapper ID of the server._
 * `{$servers[].id}` - _Returns the ID of the server._
 * `{$servers[].name}` - _Returns the name of the server._
* `{$data}` - _An array with wrapper and server data._
 * `{$data.wrappers.current}` - _Returns the current amount of wrappers the panel have._
 * `{$data.wrappers.max}` - _Returns the maximum amount of wrappers the panel can have._
 * `{$data.wrappers.percent}` - _Returns the percentage of used wrappers (Current divided by max)._
 * `{$data.servers.current}` - _Returns the current amount of servers the panel have._
 * `{$data.servers.max}` - _Returns the maximum amount of servers the panel can have._
 * `{$data.servers.percent}` - _Returns the percentage of used servers (Current divided by max)._

###### system.tpl
* `{$addons.servers}` - _Returns the addon price for servers._
* `{$addons.wrappers}` - _Returns the addon price for wrappers._
* `{$panel.license}` - _An array with the license data for the panel._
 * `{$panel.license.status}` - _Returns the license status._
 * `{$panel.license.type}` - _Returns the license type._
 * `{$panel.license.key}` - _Returns the license key._
 * `{$panel.license.expiry}` - _Returns the license expiry date._
 * `{$panel.license.or}` - _True if license has been overriden._
 * `{$panel.license.orlicense}` - _Returns the custom license used for the override._
 * `{$panel.license.ornote}` - _Returns a note of why the license has been overriden._
 * `{$panel.license.auto}` - _True if automatic renewal is turned on._
 * `{$panel.license.servers}` - _Returns the max amount of servers the panel can have._
 * `{$panel.license.wrappers}` - _Returns the max amount of wrappers the panel can have._
 * `{$panel.license.cancelled}` - _True if subspriction has been cancelled._
* `{$users}` - _An array with the users on the panel._
 * `{$users[].id}` - _Returns the ID of a user._
 * `{$users[].name}` - _Returns the full, combined, name of a user._
 * `{$users[].firstname}` - _Returns the first name of a user._
 * `{$users[].lastname}` - _Returns the last name of a user._
 * `{$users[].email}` - _Returns the email of a user._
 * `{$users[].joined}` - _Returns the join date of a user._
 * `{$users[].secured}` - _True if the user has activated Two-factor authentication._
 * `{$users[].active}` - _True if the user is active._
 * `{$users[].group}` - _An array with user group details._
   * `{$users[].group.id}` - _Returns the ID of the user group._
    * `{$users[].group.name}` - _Returns the name of the user group._
* `{$groups}` - _An array with the groups on the panel._
 * `{$groups[].id}` - _Returns the ID of a group ._
 * `{$groups[].name}` - _Returns the name of a group._

###### tfa.tpl
* `{$secured}` - _True if the user has enabled Two-factor authentication._
* `{$step}` - _Returns the current step of the setup process._
* `{$qr_code}` - _Returns the image data for the generated QR code._