# Table of Content

1. [Installation](#intallation)
    1. [Previous Steps](#previous)
        1. [Chrome OS Channel](#channel)
        2. [Developer Mode](#developer_mode) 
    2. [Install Crouton](#crouton_install)
    5. [Useful Helper Commands](#helper_commands)
2. [Usage](#usage)
    1. [Start Crouton](#startup)
    2. [Switch between Chroot and Chrome OS](#toggle) 
    3. [Shutdown Chroot](#shutdown)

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

To enable developer mode on modern Chromebooks, hold down the Esc and Refresh keys and tap the Power button to enter recovery mode. Older Chromebooks have physical developer switches that you’ll need to toggle instead.
At the recovery screen, press Ctrl+D, agree to the prompt, and you’ll boot into developer mode.
When you switch to developer mode, your Chromebook’s local data will be erased, this process may take about 15 minutes on our system. From now on, whenever you boot your Chromebook, you’ll see a warning screen. You’ll need to press Ctrl+D or wait 30 seconds to continue booting.

<a name='crouton_install'/>

## ii. Install Crouton

1. Download latest Crouton release from here [https://goo.gl/fd3zc](https://goo.gl/fd3zc) which comes form developer's repository [here](https://github.com/dnschneid/crouton/blob/master/README.md). For simplicity leave downloaded `crouton` file in Downloads folder. Note, as of April 2019 there may be changes to this approach due to security updates in Chrome. Here are some [updates](https://chromeunboxed.com/chrome-os-security-updates-break-crouton-heres-the-fix/amp/).

2. Open in Chrome browser crosh shell with `CTRL + ALT + T` and then type

    ```sh
    shell
    ```

3. Now install crouton for the proper linux release specified under `-r` argument (xenial is the Ubuntu 16.04) along with proper targets. The latter are selected under the `-t` argument. The names and other details about Ubuntu releases can be looked up [on this Ubuntu site](https://wiki.ubuntu.com/Releases). The chroot name can be specified with the `-n` option (default is name of chosen release, e.g. xenial). If the `-e` argument is added then the chroot will be encrypted. 

    ```sh
    sudo sh ~/Downloads/crouton -r xenial -t gnome
    ```

<a name='helper_commands'/>

## iii. Useful helper commands

Enter chroot from crosh shell

```sh
sudo enter-chroot
```

List targets installed in a chroot

```sh
sudo edit-chroot -al # Execute in Chrome OS after Ctrl+alt+t and then shell
```

List available linux releases

```sh
sh ~/Downloads/crouton -r list
```

List all available targets

```sh
sh ~/Downloads/crouton -t help
```

Add target to an existing chroot with `-u` option

```sh
sudo sh ~/Downloads/crouton -t xiwi -u -n xenial
```

Location of chroots
```sh
ls -al /usr/local/chroots/
```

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

To switch between chroot and ChromeOS use `Ctrl+Alt+Shift+Back` and `Ctrl+Alt+Shift+Forward`; or `Alt+Tab` when in same session.


<a name='shutdown'/>

## iii. Shutdown Chroot

To shutdown choot, log out or shut down on the Ubuntu side as usual or issue `Ctrl+c` in crosh tab where you started chroot session.
