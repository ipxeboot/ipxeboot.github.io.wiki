
### IPXE Configuration
The IPXE Configuration is used with a floppy disk 1.44 or usb stick. It is also possible to create an iso for CD or DVD.

The benefit using a disk or usb is that you can control easily the ipxe scripts, specificaly the script.ipxe.
Change the IP of the web server you have the distro of tinycore(bzImage, core.gz, additional files).

**Steps using a windowsXP computer**

1) Format a diskette (fat32) and put syslinux on it with the command in windows terminal

> C:\pathto\syslinux.exe a:

You can download syslinux executable from ---

2) Copy the files ipxe.lkrn and script.ipxe to the diskette

3) Insert the diskette to the computer and boot it.

**Steps using a linux computer**

1) Format a diskette (fat32) and put syslinux on it with the command in windows terminal

> /pathto/syslinux a:

You can download syslinux executable from ---

2) Copy the files ipxe.lkrn and script.ipxe to the diskette

3) Insert the diskette to the computer and boot it.


**Now the tinycore client wiill begin to download from**

> http://ipxeboot.github.io/boot.txt

If the previous actions were succesfull  you can jump directly to telnet service configuration of linux server and bypass the wer server configuration

### Tinycore and WebServer Configuraion

### Telnet Configuration

Configuration telnet taken from http://askubuntu.com/questions/439574/telnet-server-not-starting

====================================================
After installing telnetd and xinetd with command

sudo apt-get install xinetd telnetd

Create file telnet and put in /etc/xinetd.d

> `sudo nano /etc/xinetd.d/telnet (or sudo gedit /etc/xinetd.d/telnet)`

The following lines

> `# default: on`

> `# description: The telnet server serves telnet sessions; it uses`

> `# unencrypted username/password pairs for authentication.`

> `service telnet`

> `{`

> `disable = no`

> `flags = REUSE`

> `socket_type = stream`

> `wait = no`

> `user = root`

> `server = /usr/sbin/in.telnetd`

> `log_on_failure += USERID`

> `}`

Restart xinetd service

> `sudo service xinetd restart`

In xinetd.conf you have includedir /etc/xinetd.d and don't need line

> `telnet      stream  tcp nowait  telnetd /usr/sbin/tcpd  /usr/sbin/in.telnetd`

erase it.

In telnet file you can add more option like:

> `only_from = 192.168.120.0/24 #Only users in 192.168.120.0 can access to`
> `only_from = .bob.com #allow access from bob.com`
> `no_access = 192.168.120.{101,105} #not allow access from the two IP.`


Now you can try test from tinycore the telnet service.

Install in linux server the lxpanel

>sudo install lxpanel


From tinycore terminal give the following commands


>telnet 192.168.1.111

if succesfull the linux server will ask for user and password

give the apropriate user and password of an exissting user in linux client

then as you are in telnet session

> export DISPLAY=ip_of_tinycore_client:0

> lxpanel


you can find ip_of_tinycore_client giving in a terminal of tinycore client the command

>ifconfig

If everything is succesfull the lxpanel will appear in tinycore client and you can run any program



