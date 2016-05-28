The tcLTS(tiny core linux terminal server) requires the following subsystems:


1) IPXE to get from Ubuntu web server via http the image of TinyCore 

2) TinyCore (Xvesa) as thin client telnets to Ubuntu telnet server and forwards the display to thin client (TinyCore)

3) Ubuntu (or other distro) + Telnet + WebServer

The system does not forward all the desktop (even this is possible also) but only the specific programs that the thin client want to run. This is done by forwarding from Ubuntu to thin client only the LXDE panel ( or other panels ). From the panel the thin client can run whatever program wishes.

The whole system is extremely fast for the thin client

I tried to keep the simplicity of the system, the application is for education (schools ) labs. So the security is not a priority issue for me.



