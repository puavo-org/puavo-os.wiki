## Puavo-os - Admins cheat sheet

This page gathers some typical situations faced by system admins and commands needed to solve them.

## Examinig system log files

Puavo-os is based on Debian Strech and therefore system log files are handled by journalctl. Still the old syslog file is also available.

### Using journalctl

View basic logs

`# journalctl`

View logs from the current boot

`# journalctl -b

View log within a certain time window

`# journalctl --since "08:00:00" --until "09:00:00"`
`# journalctl --since "YYYY-MM-DD" --until "YYYY-MM-DD"`

To follow logs in realtime

`# journalctl -f`


## Givin remote assistance via VNC remote desktop

Using remote desktop connection is useful when you need to do desktop testing or problem solving from distant location. To start vnc connection, a server process needs to be started first. This can be launched in two different ways.

### Allowing VNC connections with a desktop applet (using users rights)

A user logged on to a desktop session can allow remote VNC connections using desktop applet. Remote access applet is located at the desktop panel. 


## Allow VNC connections using x11vnc

To start a x11vnc server root privileges are needed. The server can be started using a dedicated script from the terminal using ´´adm-x11vnc´´.

The script asks you to select the DISPLAY you want to access remotely.

´´root@toimisto-videoedit-flyer:~$ adm-x11vnc 
The following user sessions are available:

    1) Debian-gdm (117) on tty1 DISPLAY=:0
    2) asokero (12044) on tty2 DISPLAY=:1

> Your choice: [2]´´


### Connecting with VNC client

To connect to the the VNC server you can you the VNC client of your preference (vinagre, remmina etc.). 

In order to connect to a fat client running behind a boot server through a VPN tunnel you might have to use port forwarding:
´ssh -A adm-username@bootX.organization.domain.fi -L 1234:client-running-vnv-server.ltsp.organization.domain.fi:5900´



