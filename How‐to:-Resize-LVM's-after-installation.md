#### This guide is based on my own (badly written) documentation from over a year ago, and a re-enactment on my test laptop on 12th of March, 2025.
This was done via a puavo-os USB-installation media made with "puavo-make-install-disk".
Boot from the USB, select "Normal mode" which will take you to puavo-os console. Once there, type "shell" and hit enter, which will give you a root terminal.


#### Make sure all PVs and LVs are recognized.
```
pvs && \
lvs
```
#### Disable swap
```
swapoff -a
```
#### Run e2fsck on all partitions to be involved
```
e2fsck -f /dev/mapper/puavo-home && \
e2fsck -f /dev/mapper/puavo-imageoverlays && \
e2fsck -f /dev/mapper/puavo-images
```
#### Deactivate all "puavo" LVs.
```
lvchange -an puavo
```
#### Take away 20G from `puavo-home`
```
lvreduce --size -20G --resizefs /dev/mapper/puavo-home
```
#### Want to increase the size of multiple LVs?
Give 4G to `puavo-imageoverlays`
```
lvresize --size +4G --resizefs /dev/mapper/puavo-imageoverlays
```
Give *all* the rest (16G) to `puavo-images`
```
lvresize --extents +100%FREE --resizefs /dev/mapper/puavo-images
```
#### Or if you simply want to give it all to `puavo-imageoverlays`
```
lvresize --extents +100%FREE --resizefs /dev/mapper/puavo-imageoverlays
```
When all is finished, you can simply reboot.  
> NOTES  
> Why give "lvresize" the flag "--resizefs"?  
> Because it then automatically runs "resize2fs" for you with the correct parameters, reducing the possibility to have a FUBAR-situation.

> It's also probably a good practice to use "--extents +100%FREE" when assigning the last remainders of the free space.  
> For example, if you have 4G and some pocket change left free, do you really want to use the extra time to figure the exact number of 4.xxxxxG to assign?  
> Me neither. Just let the program handle that for you with that. ;)