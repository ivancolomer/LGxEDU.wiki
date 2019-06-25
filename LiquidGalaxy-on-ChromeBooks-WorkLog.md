# OPTION 1: CROSTINI

Developer Mode is not needed to install Linux Beta (Crostini) on Chromebook. To enable it you must go to settings and scroll-down until you see the option.

There are some problems when installing LiquidGalaxy into Crostini because it's a Debian OS. Some configurations have to be set in order to make it work (modified install.sh).

Before executing the script, a password must be assigned to the user where LiquidGalaxy is gonna be installed.
Execute Crosh by pressing Ctrl + T and type: 

`vsh start termina`

`lxc exec penguin -- bash`

`passwd <username>`

Network Manager is not installed, and must be restarted after the script has completed. 
(Added at the end of install.sh script)

Profile settings (the settings that are executed when OS has been initialized) shows some warnings (it must be checked).

It seems that there’s no error when installing Google Earth. The font size is small, but it can be changed by installing some settings on Qt.
To solve it:

`sudo apt-get install qt4-qtconfig`

`qtconfig`
A window will appear and there you will be able to increase font size and save the current configuration.

The username is not lg, so it must be changed by doing this:
CTR-ALT-T

`vmc start termina`

`lxc exec penguin -- bash`


`USER_BEFORE=$(ls /home)`


`killall -u $USER_BEFORE`

`groupmod -n lg $USER_BEFORE`

`usermod -md /home/lg -l lg $USER_BEFORE`

`usermod -aG users lg`

`loginctl enable-linger lg`

`passwd lg`

`lgxedu`

`shutdown -h now`

There are problems when restarting Termina, it is a known bug, so it will be fixed soon.

We got some problems with the new virtual interface in order to assign an static ip in the internal net because it is a container inside a virtual machine so those interfaces are not shared. I’m trying to create a bridge between the host computer and the container. There are some solutions that will be tested next:

## SOLUTION 1:
The mac (hwaddr) has to be unique: [https://www.hellion.org.uk/cgi-bin/randmac.pl](https://www.hellion.org.uk/cgi-bin/randmac.pl)


`lxc config set penguin lxc.network.type macvlan`

`4e:ee:d7:31:71:5e`

`lxc config set penguin lxc.network.type macvlan `

`lxc config set penguin lxc.network.macvlan.mode bridge `

`lxc config set penguin lxc.network.flags up `

`lxc config set penguin lxc.network.link mvlan0 `

`lxc config set penguin lxc.network.hwaddr 4e:ee:d7:31:71:5e`

`lxc config set penguin lxc.network.name eth0`

DOESN'T WORK

## SOLUTION 2: https://blog.simos.info/how-to-make-your-lxd-container-get-ip-addresses-from-your-lan/

`lxc profile copy default lanprofile`

`lxc profile list`

`lxc profile show lanprofile`

`ip route show default 0.0.0.0/0`

`lxc profile device set lanprofile eth0 nictype macvlan`

`lxc profile device set lanprofile eth0 parent eth0`

I couldn’t make it work due to the security ChromeOS offers. 

I’ll try this new option explained here: [https://blog.simos.info/a-closer-look-at-chrome-os-using-lxd-to-run-linux-gui-apps-project-crostini/](https://blog.simos.info/a-closer-look-at-chrome-os-using-lxd-to-run-linux-gui-apps-project-crostini/) in order to create a macvlan (bridge) in corsitini to be able to set an static ip to router directly.

[https://www.reddit.com/r/Crostini/comments/8l9c2a/full_containervm_documentation_available/](https://www.reddit.com/r/Crostini/comments/8l9c2a/full_containervm_documentation_available/)
From this url we can read the following statement: 

Can I access layer 2 networking?
Currently, no, networking access is only at layer 3 (i.e. IP). So you won't be able to do any bridging or lower level fun stuff. It's not clear if/when this will change. Bridging with the outside world is difficult with WiFi, and not many devices have Ethernet connections. We could support layer 2 between containers, but it's not clear how many people want this in order to justify the effort involved.

So I understand that we can’t make LiquidGalaxys from different containers in different hosts communicate between them.

We should move back to Crouton or Dual Boot.

# OPTION 2: DUAL BOOT

It's still in development...
