Welcome to the ipxeboot.github.io wiki!

The tcLTA (tiny core linux terminal application) requires the following subsystems:


1) IPXE (http://ipxe.org/) to get from Ubuntu (or other distro) web server via http the image of TinyCore.

2) Portable Web Server from yellowsoft (http://www.yellosoft.us/pinky) (Pinky web server written in ruby)

3) TinyCore v3.84 (Xvesa) as thin client telnets to Ubuntu telnet server and forwards the display to thin client (TinyCore)

4) Telnet Server xined telnetd

5) Ubuntu (or other distro) + Telnet (from 4) + WebServer (from 2) (I used Ubuntu for implementation) and for this reason i refer to Ubuntu


The system does not forward all the desktop (even this is possible also) but only the specific programs that the thin client want to run. This is done by forwarding from Ubuntu to thin client only the LXDE panel ( or other panels ). From the panel the thin client can run whatever program wishes and saves to the server.

The whole system is extremely fast for the thin client ( extremely fast because the server allocates memory only for the running program). As a consequence many more thin clients can be served compared to other terminal projects

I tried to keep the simplicity of the system, the application is for education (schools ) labs. So the security is not a priority issue for me.

The system as you can see is modulated, so anyone can change things to it as far as he understands it.




