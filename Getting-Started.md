This page will be formatted asap. This is just a place for me to take notes.

Login to panel
Go to download page
Select your OS

Linux
Either connect to server via ftp or download with wget
wget https://panel.nemanager.com/download/lin NeMa
chmod 711

if you get the following error "/lib/ld-linux.so.2: bad ELF interpreter: No such file or directory"

If you get the following error "Error while loading shared libraries: libz.so.1: cannot open shared object file: No such file or directory" run this command
Centos | yum install zlib.i686
zlip is usually pre-installed, but is skipped if you've installed the minimum installation of the OS you're running.
