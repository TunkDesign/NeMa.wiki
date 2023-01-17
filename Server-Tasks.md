Server tasks allows you to automate actions that usually require human interaction. This makes managing a server really easy. You can do anything from the most basic thing to very advanced server tasks.

# Scheduler

### Cron Syntax
We use the Cron syntax in our server scheduler. This makes it easy for sysadmins to create tasks. Anyone familiar with an Unix system will know what Cron is. Cron is a time-based job scheduler found in Unix-like operating systems. It's a very powerful, yet easy to use system to automate tasks.

### Overview
![Example](http://i.imgur.com/U1Y9E3W.png)

The syntax of each line expects a cron expression made of five fields, followed by an action to execute.

While normally the task is executed when the time/date specification fields all match the current time and date, there is one exception: if both "day of month" (field 3) and "day of week" (field 5) are restricted (not "*"), then one or both must match the current day.

For example, the following restarts the server, if empty, at one minute past midnight (00:01) every day:

`1 0 * * * action restartempty`

This example forces a restart of the server at 23:45 (11:45 PM) every Saturday.

`45 23 * * 6 action restart`

### The Wizard
To make it easy for beginners we've included a wizard to help create the tasks you need for your server. 

Below is an example command to save the server worlds at a specific time.

![Example Wizard](http://i.imgur.com/8LLmxNf.png)

### The Regular Way
As we do have experienced users, we still allow you to input raw cron syntax.

Below is the same command as above, without the wizard to help!

![Example Raw](http://i.imgur.com/E2PxkHQ.png)

# Examples
### Automatic Start
If you want a server to automatically start when you start the wrapper, use this:

![Example Raw](http://i.imgur.com/OwrWU6U.png)

In code form:

`* * * * * action start`

This will not only make your server start when you start up the wrapper, it will also start your server if you experience a crash!