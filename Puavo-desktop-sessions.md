Normal Puavo desktop session is the default Gnome shell based desktop on Puavo-os. Puavo-os includes following 
special desktop sessions:
* puavo-desktop - default desktop
* puavo-desktop-bigtouch - desktop for big touch screens
* puavo-infotv.desktop - digital signage session
* puavo-webkiosk.desktop - webkiosk desktop with guest login and auto logout

## Bigtouch session

Big touch session is designed to be used on large classroom touchscreens. It is mean to be simple and touch input 
friendly environment for classroom use. Bigtouch session is basically a standard Gnome 3 session with some custom 
default settings. Most of the UI modifications are made with Bigtouch user experience Gnome-shell extension.  

### Activation

Bigtouch session is currently activated on a single device using `puavo.xsessions.default` puavo-conf. To activate 
big touch session edit the device at Puavo web and set `puavo.xsessions.default=puavo-desktop-bigtouch` to kernel parameters.

### Maximised window mode

To make the windows/applications always open maximised mode you can set `puavo.desktop.devilspie.scripts=maximize_windows` 
to device kernel parameters.

