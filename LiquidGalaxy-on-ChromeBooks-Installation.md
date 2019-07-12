# Table of Content

1. [Crouton Installation](#intallation)
    1. [Previous Steps](#previous)
        1. [Chrome OS Channel](#channel)
        2. [Developer Mode](#developer_mode) 
        3. [Optional Keep Awake](#optional_sleep_mode)
    2. [Install Crouton](#crouton_install)
2. [Usage](#usage)
    1. [Start Crouton](#startup)
    2. [Switch between Chroot and Chrome OS](#toggle) 
    3. [Shutdown Chroot](#shutdown)
3. [Liquid Galaxy Installation](#liquid-installation)
    1. [Installation script](#liquid-installation-script)
    2. [Optional packages](#liquid-installation-optional) 
        1. [API](#liquid-installation-optional-api)
        2. [Full-screen](#liquid-installation-optional-full-screen)
* * *

<a name='intallation'/>

# 1. Installation

<a name='previous'/>

## i. Previous Steps

<a name='channel'/>

### a. Check Chrome OS channel
What Chrome OS channel is running on a Chromebook is not essentail for the Crouton install. However, it can become important later since things may be less stable if the developer channel is running. The Chrome OS channel can be checked and changed as follows: go to settings under Chrome OS (bottom right corner of main screen) -> select menu in the top left corner -> about Chrome OS -> detailed build information -> change channel. The resulting change channel window shows which channel is currently active. For more details see [here](https://www.androidcentral.com/how-switch-your-chromebook-developer-channel).

<a name='developer_mode'/>

### b. Enable developer mode
Note this will erase all local data. So back things up first. Instructions for enabling developer mode are [here](https://lifehacker.com/how-to-install-linux-on-a-chromebook-and-unlock-its-ful-509039343), and the details for specific Chromebooks are given [here](https://www.chromium.org/chromium-os/developer-information-for-chrome-os-devices).

To enable developer mode on modern Chromebooks, hold down <kbd>ESC</kbd> + <kbd>REFRESH</kbd> + <kbd>POWER_BUTTON</kbd> to enter recovery mode. Older Chromebooks have physical developer switches that you’ll need to toggle instead.
At the recovery screen, press <kbd>CTRL</kbd> + <kbd>D</kbd>, agree to the prompt, and you’ll boot into developer mode.
When you switch to developer mode, your Chromebook’s local data will be erased, this process may take about 15 minutes on our system. From now on, whenever you boot your Chromebook, you’ll see a warning screen. You’ll need to press <kbd>CTRL</kbd> + <kbd>D</kbd> or wait 30 seconds to continue booting.

<a name='optional_sleep_mode'/>

### c. Optional Keep Awake

Since Crouton is running in parallel with ChromeOS, we might want to install a plugin into Chrome from [here](https://chrome.google.com/webstore/detail/keep-awake/bijihlabcfdnabacffofojgmehjdielb) in order to make ChromeBooks not able to turn into sleep mode when they are inactive. 

The Add-On adds an icon in the upper-right corner of the browser that can be clicked to switch between modes where the screen is kept on (sun icon), the system is prevented from sleeping (sunset), or power-saving settings are left unchanged (moon).

<a name='crouton_install'/>

## ii. Install Crouton

1. Download latest Crouton release from here [https://goo.gl/fd3zc](https://goo.gl/fd3zc) which comes form developer's repository [here](https://github.com/dnschneid/crouton/blob/master/README.md). For simplicity leave downloaded `crouton` file in Downloads folder. Note, as of April 2019 there may be changes to this approach due to security updates in Chrome. Here are some [updates](https://chromeunboxed.com/chrome-os-security-updates-break-crouton-heres-the-fix/amp/).

2. Open in Chrome browser crosh shell with <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>T</kbd> and then type

    ```sh
    shell
    ```

3. Now install crouton for the proper linux release specified under `-r` argument (xenial is the Ubuntu 16.04) along with proper targets. The latter are selected under the `-t` argument. The names and other details about Ubuntu releases can be looked up [on this Ubuntu site](https://wiki.ubuntu.com/Releases). The chroot name can be specified with the `-n` option (default is name of chosen release, e.g. xenial). If the `-e` argument is added then the chroot will be encrypted. 

    ```sh
    sudo sh ~/Downloads/crouton -r xenial -t gnome
    ```

When they ask you to specify a username for the primary user type: `lg`

Choose the password you want (without whitespaces) and remember it for the following step (installing liquidgalaxy).

<a name='usage'/>

# 2. Usage

<a name='startup'/>

## i. Start Crouton

Run chroot in same Chrome OS session. This requires the Crouton Integraton extension (see above) along with the xiwi target. 

```sh
sudo startgnome
```

<a name='toggle'/>

## ii. Switch between Chroot and Chrome OS

To switch between chroot and ChromeOS use <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>BACK</kbd> and <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>SHIFT</kbd> + <kbd>FORWARD</kbd>; or <kbd>ALT</kbd> + <kbd>TAB</kbd> when in same session.

In some devices, when you switch back to ChromeOS it may cause the display colors to be corrupted. In order to solve it use <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>FORWARD</kbd> and <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>BACK</kbd>. This is a known issue and ChromeOS developers are fixing it: [Crouton Issue](https://github.com/dnschneid/crouton/issues/3791) and [Crouton Reddit](https://www.reddit.com/r/Crouton/comments/9dvh5a/switching_back_to_chromeos_inverted_colors/)


<a name='shutdown'/>

## iii. Shutdown Chroot

To shutdown choot, log out or shut down on the Ubuntu side as usual or issue <kbd>CTRL</kbd> + <kbd>C</kbd> in crosh tab where you started chroot session.

<a name='liquid-installation'/>

# 3. Installation

The installation script (`install.sh`) is intended to be used with Ubuntu GNOME Xenial (16.04). It might not work
with other distributions.

Tested with:

- Crouton (with Ubuntu 16.04 Xenial GNOME version)

<a name='liquid-installation-script'/>

## i. Installation script

You need to install curl before executing the script with the following command:

```bash
sudo apt update && sudo apt install curl
```

Get and execute installation file on the target machine (from any user folder):

```bash
bash <(curl -s https://raw.githubusercontent.com/ivancolomer/lgxedu/master/liquid-galaxy/install.sh)
```

**Master:**

Machine id: the number that identifies your machine (only the number part of the lgX machine name).<br>
Total machines count: the number of machines running your liquid galaxy.<br>
Unique number (octet): Unique number that identifies your installation (to avoid conflict with other liquid galaxy installations in your network).

Example filled in form (with a 3 machines setup):<br>
Machine id: 1<br>
Total machines count: 3<br>
Unique number (octet): 42

During the installation you will be asked for a SSH passphrase and its verification, just press `enter` twice.

**Slaves:**

Slaves are asked for additional information, in order to sync with the master.

<b>Do NOT install master before having completed its installation and is up and working!</b> (slaves will connect to master to retrieve configuration files during the installation)

Master IP: master machine IP address (via ethernet): 
```bash 
ifconfig eth0 | grep "inet addr" | awk '{print $2}'
```
Master IP: master machine IP address (via wifi): 
```bash
ifconfig wlan0 | grep "inet addr" | awk '{print $2}'
```
Master local user password: `login_password`.

Example filled in form (with a 3 machines setup):<br>
&nbsp;&nbsp;&nbsp;&nbsp;Machine id: 2<br>
&nbsp;&nbsp;&nbsp;&nbsp;Master machine IP: 192.168.68.95<br>
&nbsp;&nbsp;&nbsp;&nbsp;Master local user password: 1234<br>
&nbsp;&nbsp;&nbsp;&nbsp;Total machines count: 3<br>
&nbsp;&nbsp;&nbsp;&nbsp;Unique number (octet): 42

Once the slaves installation has completed (including the reboot), you might have to reload master to send them the init signal. <br>`lg-relaunch`

<a name='liquid-installation-optional'/>

## ii. Optional packages

<a name='liquid-installation-optional-api'/>

### a. API

API will enable developers to control the Liquid Galaxy over common protocols, such as AJAX or WebSockets.

For example, it makes it easy to send KML files to display on the Google Earth.

*Although residing in a different repository, it has been built with this Liquid Galaxy installation in mind, and should not require more than a mere installation command.*

See [https://github.com/LiquidGalaxyLAB/liquid-galaxy-api#liquid-galaxy-quickstart](https://github.com/LiquidGalaxyLAB/liquid-galaxy-api#liquid-galaxy-quickstart)

<a name='liquid-installation-optional-full-screen'/>

### b. Full-screen

Liquid Galaxy will by default display Earth's menu bar, which is useful for development but not very good looking for demonstrations.

It is up whether to enable it:

```bash 
~/tools/earth-fullscreen.sh && gnome-session-quit --no-prompt
```
You can disable it anytime:

```bash
~/tools/revert-earth-fullscreen.sh && gnome-session-quit --no-prompt
```

Full screen uses another window manager ([Openbox](http://openbox.org/wiki/Main_Page)), which does not share Gnome's display settings. 

If needed, you can rotate your screens by typing the following:
(Openbox tip: use <kbd>CTRL</kbd> + <kbd>ALT</kbd> + <kbd>-></kbd> to move onto the next Workspace, then right click on desktop -> terminal emulator)

```bash 
xrandr -o left && echo 'xrandr -o left' > ~/.xprofile
```

To turn off screensaver:
```bash 
xset s off;xset -dpms;xset s noblank && echo 'xset s off;xset -dpms;xset s noblank' > ~/.xprofile
```
