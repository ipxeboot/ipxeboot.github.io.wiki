Welcome to the ipxeboot.github.io wiki!

The tcLTA (tiny core linux terminal application) requires the following subsystems:


1) IPXE (http://ipxe.org/) in order to get from Linux web server via http the image of TinyCore. If not such server is present with IP=192.168.1.111 in the local network, the image will be downloaded from the http://ipxeboot.github.io/boot.txt

2) Portable Web Server from yellowsoft (http://www.yellosoft.us/pinky) (Pinky web server written in ruby) in order to the Linux Server send the Tinycore image to the client, If not such server is present with IP=192.168.1.111 in the local network, the image will be downloaded from the http://ipxeboot.github.io/boot.txt

3) TinyCore v3.84 (Xvesa) as thin client telnets to Ubuntu telnet server and forwards the display to thin client (TinyCore)

4) Telnet Server "sudo install xined telnetd"

5) LxPanel "sudo instal lxpanel"

6) MInt or Ubuntu (or other distro) + Telnet (from 4) + WebServer (from 2) (I used Mint 17.3 for implementation) and for this reason i refer to Mint


The system does not forward all the desktop (even this is possible also) but only the specific programs that the thin client want to run. This is done by forwarding from Mint to thin client only the LXDE panel ( or other panels ). From the panel the thin client can run whatever program wishes and saves to the server.

The whole system is extremely fast for the thin client ( extremely fast because the server allocates memory only for the running program). As a consequence many more thin clients can be served compared to other terminal projects

I tried to keep the simplicity of the system, the application is for education (schools ) labs. So the security is not a priority issue for me.

The system as you can see is modulated, so anyone can change things to it as far as he understands it.




