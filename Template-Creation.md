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

##### Template specific
Here's the more specific variables that can only be access from set files.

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

_More to be added soon_