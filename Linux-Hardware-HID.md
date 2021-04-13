# H A R D W A R E _ H I D


**TABLE OF CONTENT** 
    Mouse
    Wacom
    Keyboard
    Steam controller
    Razor

- - -


## M O U S E 

**LXINPUT**
Can be used to configure mouse and keyboard, allows mouse speed and acceleration to be adjusted.

    lxinput-qt

- - -


## WACOM

🔗 [ GitHub / Wacom ](https://github.com/linuxwacom/input-wacom/wiki/Device-IDs)
🔗 [ Arch / Wacom ](https://wiki.archlinux.org/index.php/Wacom_tablet)

The Arch Linux kernels include the input-wacom driver. 
Ensure your kernel recognizes your tablet. Connect your tablet via USB or Bluetooth. It should show up in 

    $ dmesg | grep -i wacom 

and be listed in */proc/bus/input/devices*


**KDE GUI**
The kcm-wacomtablet package 
provides a KDE graphical user interface for tablet configuration and supports tablet-specific profiles and hotplugging. 

🔗 [ Git / Wacom ](https://invent.kde.org/system/wacomtablet)

    $ sudo pacman -S kcm-wacomtablet

- - -


## K E Y B O A R D 

* Informaiton
* Custom key-bindings
    * What key is pressed
    * Switch keys with xmodmap
* Backlight
* Openbox

--- 


### INFORMATION

🔗 [ Man / Keyboard ](https://jlk.fjfi.cvut.cz/arch/manpages/man/xkeyboard-config.7)

**InputDevice and Setup**

Hardware: Deltaco 430
Keys: 60%
Layout: Generic | Generic 105-key PC - Default Keyboard Model, Swedish (No dead keys)

---


### IDENTIFYING KEYS 

Run `$ xev` directly or paste the script and run it from the terminal to get a cleaner output.  You can also save 
it is a bash script. 

``
Bash script:
- - - - - - - - - 

xev | awk -F'[ )]+' '/^KeyPress/ { a[NR+2] } NR in a { printf "%-3s %s\n", $5, $8 }'

``
Now if you tap the keys you get output like this:

	66  Caps_Lock
	9   Escape


    **Find keycode on a key that's not on the keyboard**
    - - - - - - - - - - - - - - - - - - - - - -
    *keycode*
    The key code is the numeric representation received by the kernel when a key or a mouse button is pressed.
    
    *keysym*
    The keysym is the value assigned to the keycode. For example, pressing a generates the keycode 38, which is mapped to the keysym 0×61, which matches an in the ASCII table.
    The keysyms are managed by Xorg in a table of keycodes defining the keycode-keysym relations, which is called the keymap table. This can be shown by running xmodmap.
    
    For example, the following xev output indicates, on the third line, that the Menu key was pressed.
    
    The keysym to trigger the context menu is called Menu. It can be bound to an arbitrary keycode like this:
    
	$ xmodmap -e 'keycode 68 = Menu'

    Can be manually triggered from the command line like:

	$ xdotool key Menu

    And to find out the keycode it is currently bound to one can do:

	$ xmodmap -pke | grep Menu
    - - - - - - - - - - - - - - - - - - - - - -

Now we know the codes for the key we want to modify 

---


### CUSTOM KEY-BINDINGS

	$ xmodmap -> See current bindings. 
⚠️	$ setxkbmap -> Reset to Default Settings. 

**Temporary keybindings**

1. Bind the keycode of Caps_Lock to Escape

	$ xmodmap -e 'keycode 66 = Escape'

    And the keycode of Escape to Caps_Lock

	$ xmodmap -e 'keycode 66 = Escape'

The Escape key will now acumulate both functions.
Let's remove the current lock-key. 

🤔 	$ xmodmap -> See current bindings.

	$ xmodmap -e 'clear lock'


2. MODIFICATION TABLE

Each keysym column in the table corresponds to a 
particular combination of modifier keys:

    1. Key
    2. Shift+Key
    3. Mode_switch+Key
    4. Mode_switch+Shift+Key
AltGr
    5. ISO_Level3_Shift+Key
    6. ISO_Level3_Shift+Shift+Key

Not all keysyms have to be set, but to assign only a latter 
keysym, use the _NoSymbol_ value. 


3. MEDIAKEYS (XF86)

With the modification table we can also generate media 
keys. There are predefined descriptive keysyms for 
multimedia keys, e.g. XF86AudioMute or XF86Mail. These 
keysyms can be found in 

	/usr/include/X11/XF86keysym.h 
	/usr/share/X11/XKeysymDB


You know the number ( the keycode), just the key names are in the dark. One could use "F13", "F14" and so forth for the extra keys, but there are several names which describe the function of your keys perfectly: "XF86AudioMute", "XF86Mail", ... . There is a list of this names in 



XF86XK_MonBrightnessUp    Monitor/panel brightness
XF86XK_MonBrightnessDown  Monitor/panel brightness

XF86XK_Bluetooth         Enable/disable Bluetooth
XF86XK_WLAN              Enable/disable WLAN

XF86XK_KbdBrightnessUp    Keyboards may be lit
XF86XK_KbdBrightnessDown  Keyboards may be lit
 
XF86XK_AudioMute         Mute sound from the system
XF86XK_AudioLowerVolume  Volume control down
XF86XK_AudioRaiseVolume  Volume control up
 
XF86XK_AudioRecord       Record audio application
XF86XK_AudioMicMute      Mute the Mic from the system
XF86XK_AudioPreset       Select equalizer preset, e.g. theatre-mode

! Scroll Up and Down with Mod + Q/E

XF86XK_ScrollUp          Scroll window/contents up
XF86XK_ScrollDown        Scrool window/contentd down

keycode 160 = XF86AudioMute
keycode 174 = XF86AudioLowerVolume
keycode 176 = XF86AudioRaiseVolume
keycode 162 = XF86AudioPlay
keycode 144 = XF86AudioPrev
keycode 145 = XF86AudioNext
keycode 164 = XF86AudioStop
keycode 237 = XF86HomePage


F1 - Brightness 
F2 - Brightness 
F3 - 
F4 - 
F5 - Sound - Off
F6 - Sound - Down
F7 - Sound - Up
F8 - 
F9 - 

9
0
+

---


**Save bindings**

`$ xmodmap -pke` Will print the current keymap table formatted into expressions.

Pipe your current table to a file: 

	$ xmodmap -pke > ~/.Xmodmap

And test the changes: 

	$ xmodmap ~/.Xmodmap

---


**Activating the custom table**

In `.xinitrc` check if your _.Xmodmap_ file is there and "&&" if it is run the file with xmodmap, like so: 

``
~/.xinitrc
- - - - - - - - - - 

[[ -f ~/.Xmodmap ]] && xmodmap ~/.Xmodmap

``


---

### CUSTOM TABLES (~/.Xmodmap)

**Nordic to US layout modifications**

Caps_Lock is set to Mode_switch. 

``
keycode 66 = Mode_switch
``

On the two keys next to P (aring and diaerisis) we add 
access to brackets and braces. 

``
Aring (Å) table
- - - - - - - - - - - 
keycode 34 = aring Aring bracketleft braceleft NoSymbol NoSymbol

Now functions like this: 
	 å 	 = aring
	 Å 	 = Aring
	 [ 	 = bracketleft
	 { 	 = braceleft


Diaeresis (¨) table
- - - - - - - - - - - 
keycode 35 = diaeresis asciicircum bracketright braceright asciitilde

Now functions like this: 
	 ¨ 	 = diaeresis
	 ^ 	 = asciicircum
	 [ 	 = bracketright
	 { 	 = braceright
	 ~ 	 = asciitilde

``

Make a forward slash with Mode_switch + Minus

``
Minus (-) table
- - - - - - - - - - - 
keycode 61 = minus underscore slash NoSymbol dead_belowdot NoSymbol

Now functions like this: 
	 - 	 = minus
	 _	 = underscore
̣	 / 	 = slash
	 ạ 	 = dead_belowdot

``

---


**ARROW KEYS - WASD**

``
Caps_Lock + WASD
- - - - - - - - - - 
keycode 66 = Mode_switch
keysym w = w W Up Up
keysym a = a A Left Left
keysym s = s S Down Down
keysym d = d D Right Right

``

---


**ARROW KEYS - VIM**

``
Caps_Lock + Vim 
- - - - - - - - - - - 
keycode 66 = Mode_switch

keysym h = h H Left
keysym l = l L Right
keysym k = k K Up
keysym j = j J Down

keysym u = u U Prior
keysym i = i I Home
keysym o = o O End
keysym p = p P Next
``

---


**TOGGLE CAPSLOCK**
The following example modifies CapsLock to Control, and Shift+CapsLock to CapsLock: 

``
~/.Xmodmap
- - - - - - - - - - 
keycode 66 = Control_L Caps_Lock NoSymbol NoSymbol

clear lock
clear control

add control = Caps_Lock Control_L Control_R

``

---


**MODIFICATION KEY TABLE**

``
clear      lock 
clear   control
clear      mod1
clear      mod2
clear      mod3
clear      mod4
clear      mod5
keycode      37 = Hyper_L
keycode      66 = Control_L
add     control = Control_L Control_R
add        mod1 = Alt_L Alt_R Meta_L
add        mod2 = Num_Lock
add        mod3 = Hyper_L
add        mod4 = Super_L Super_R
add        mod5 = Mode_switch ISO_Level3_Shift
``

---


**Swapping Caps Lock with Left Control**
🔗 https://wiki.archlinux.org/index.php/Xorg/Keyboard_configuration#Swapping_Caps_Lock_with_Left_Control

To swap Caps Lock with Left Control key, 

add `ctrl:swapcaps` to `XkbOptions` 	. 

Run the following command to see similar options along 
with their descriptions:

    $ grep -E "(ctrl|caps):" /usr/share/X11/xkb/rules/base.lst

**Modification**


KeyRelease event, serial 36, synthetic NO, window 0x1e00001,
    root 0x7e, subw 0x0, time 29920856, (168,-7), root:(900,313),
    state 0x0, keycode 135 (keysym 0xff67, Menu), same_screen YES,
    XLookupString gives 0 bytes: 
    XFilterEvent returns: False


```
$ xev -> Identifying keycodes in Xorg OR -> 
$ xev | awk -F'[ )]+' '/^KeyPress/ { a[NR+2] } NR in a { printf "%-3s %s\n", $5, $8 }'
$ showkey --keycodes -> Identifying keycodes in console
```


- - - 

### BACKLIGHT

🔗 https://wiki.archlinux.org/index.php/Keyboard_backlight

* Brightnessctl
🔗 https://github.com/Hummer12007/brightnessctl

* Light 
🔗 https://github.com/haikarainen/light

- - - 


### OPENBOX

This key can then be used as in the following example.

``
<keyboard>
  ...
  <keybind key="C-Menu S-F10">
    <action name="ShowMenu">
      <menu>root-menu</menu>
    </action>
  </keybind>
  ...
</keyboard>
``

Keys can also be specified by their numeric codes. This can be done by specifying the keycode in hex. To take the above example, the keycode for the Menu key is 135, which is 0x87 in hexadecimal. This can then be used:

``
<keyboard>
  ...
  <keybind key="C-0x87">
    <action name="ShowMenu">
      <menu>root-menu</menu>
    </action>
  </keybind>
  ...
</keyboard>
``

---

## STEAM CONTROLLER
support when using Steam link


---

## RAZOR
🔗 https://wiki.archlinux.org/index.php/Razer_peripherals


### NAGA_KEYPADMAPPER

[ GitHub / Naga Key Mapper ](https://github.com/RaulPPelaez/Naga_KeypadMapper)

1. BUILD

``
$ git clone https://aur.archlinux.org/razer-naga-2014-key-remap-bin.git
$ cd _ _ _ 
$ makepkg
$ sudo pacman -U raz....

``

2. INSTALL

    $ bash install.sh

``
(!) Some window managers do not support ~/.config/autostart. 
Please add nagastart.sh to be executed when your 
window manager starts if this is your case.

>>Creating udev rule...
>>Adding user monu to group razer
>>Starting daemon...

``

If the $HOME/.naga/mapping_01.txt file is missing the 
daemon won't start
(the program will NOT autocreate this file, the install.sh 
script will copy example files though).

**Install with bash install.sh**
This will copy the necessary files and start the daemon. 
After running this you should have mapping_01.txt working.

**In depth**
The installation process automatically executes the 
daemon in the background and set it to start at boot 
for you. But you can still run it manually as follows:

nagastart.sh does the below process automatically:

1. Inits the mapper by calling: $./naga

2. In order to get rid of the original bindings it disables the keypad using xinput as follows:

    `$ xinput set-int-prop [id] "Device Enabled" 8 0`
      
      where [id] is the id number of the keypad returned by $ xinput.

3. You may have to also run

    `$ xinput set-button-map [id2] 1 2 3 4 5 6 7 11 10 8 9 13 14 15`
      
      where [id2] is the id number of the pointer device returned 
      by xinput - in case of naga 2014 you also have to check 
      which of those two has more than 7 numbers by typing 
      xinput get-button-map [id2]. Although this seems to be 
      unnecesary in some systems (i.e CentOS 7)

This lasts until the x server is restarted (nagastart.sh is aware of this), 
but you can enable it back to completely restore the changes by changing 
the last 0 to a 1 in 2).

- - - 

### RAZERCFG 

**INSTALLATION**
Download and install razercfg or razercfg-gitAUR for bleeding edge git releases from the AUR. 

1. Edit: 
```
/etc/X11/xorg.conf
---
Section "InputDevice"
        Identifier  "Mouse"
        Driver  "mouse"
        Option  "Device" "/dev/input/mice"
EndSection
```

/dev/input/mouse0

X must _not_ be configured to a specific mouse device like `/dev/input/mouse0`. On
configuration events, razerd may have to temporarily unregister the mouse from
the system. This will confuse X, if it's configured to a specific device.
Configure it to the generic `/dev/input/mice` device instead.

Restart rules

    £ udevadm control --reload-rules    

Then start the razerd daemon and possibly enable it. 

An example config

    $ sudo cp /mnt/data/pc/my.doc/razer.conf /etc/razer.conf

```
/etc/razer.conf
---
# Configure LEDs
led=1:GlowingLogo:on
led=1:Scrollwheel:on
mode=1:Scrollwheel:static
color=1:Scrollwheel:0000FF
mode=1:GlowingLogo:static
color=1:GlowingLogo:FFFFFF
```


---
### OPENRAZER
🔗 https://github.com/openrazer/openrazer/wiki/Troubleshooting

**OPENRAZER :: SETUP**
    
SETUP :: KERNEL MODULES (BUILDING)    
You can check if the kernel modules build properly with the following command (replace $version with the version of OpenRazer you have installed, e.g. 2.8.0)

	$ sudo dkms install openrazer-driver/$version
    
If the output is e.g.
    
  `Module openrazer-driver/2.5.0 already installed on kernel 5.2.0-arch2-1-ARCH/x86_64`
    
then the kernel modules are built properly.
    
If the output is e.g.

```
  Creating symlink /var/lib/dkms/openrazer-driver/2.8.0/source ->
  /usr/src/openrazer-driver-2.8.0
  
  DKMS: add completed.
  Error! echo
  
  Your kernel headers for kernel 5.7.12-arch1-1 cannot be found at
  /usr/lib/modules/5.7.12-arch1-1/build or /usr/lib/modules/5.7.12-arch1-1/source.
  You can use the --kernelsourcedir option to tell DKMS where it's located.
```

Then you don't have the kernel headers for your current kernel installed. On Arch Linux (+derivatives), the kernel headers aren't a hard dependency of the dkms package because you can install different kernel flavors that have separate header packages. On Arch Linux you will probably have to install linux-headers, on Manjaro e.g. for the 4.19 kernel the package linux419-headers. 


    Dynamic Kernel Module Support
    🔗 https://wiki.archlinux.org/index.php/Dynamic_Kernel_Module_Support
    
    Headers 
    🔗 https://www.archlinux.org/packages/testing/x86_64/linux-headers/
    
        $ sudo pacman -S linux-headers
    
        (!) Check if the kernel modules again: 
        $ sudo dkms install openrazer-driver/$version
    
    -  -  -  -  -  -  -  -  -  -  -  -  -  -  -  - 
    SETUP :: KERNEL MODULES (LOADING)
    You can try loading the kernel module built by DKMS with
    
        $ sudo modprobe razerkbd
    
    
    -  -  -  -  -  -  -  -  -  -  -  -  -  -  -  - 
    OPENRAZER :: INSTALLATION
    Install the openrazer-metaAUR package. Don't forget to add your current user to the group plugdev with the command sudo gpasswd -a $USER plugdev and logging out and back in. 
    
        $ makepgk
        $ sudo pacman -U openrazer-driver-dkms-2.8.0-1-any.pkg.tar.zst
        $ sudo gpasswd -a $USER plugdev -> Adding user monu to group plugdev
    
        $ reboot
    
    Start the daemon in the terminal with
    
        $ openrazer-daemon -Fv 
    
    If you get the message Unable to lock on the pidfile. it means, that the daemon is already running.
    
    Dependency
    
        →    Python-notify2 (AUR)
            $ git clone https://aur.archlinux.org/python-notify2.git
            $ makepkg 
            $ sudo pacman -U python-notify2-0.3.1-2-any.pkg.tar.zst 
    
        →    Daemon
            $ sudo pacman -U openrazer-daemon-2.8.0-1-any.pkg.tar.zst 
            $ sudo pacman -U python-openrazer-2.8.0-1-any.pkg.tar.zst 

### HOW TO USE 
The recommended way is to use a graphical front-end for interfacing with the drivers.

**POLYCHROMATIC**
polychromaticAUR -> A WebKit-based front-end featuring profiles. Configure lights profiles from tray icon and the application. 

🔗 https://github.com/polychromatic/polychromatic

```
    INSTALL
    
        $ git clone https://aur.archlinux.org/polychromatic.git
    
            →    Python-distro
                $ sudo pacman -S python-distro
    
            →     Libappindicator-gtk3
                $ sudo pacman -S libappindicator-gtk3
    
            →    nodejs-less
                $ sudo pacman -S nodejs-less
    
        $ makepkg
        $ sudo pacman -U polychromatic-0.3.12-3-any.pkg.tar.zst
    
    -  -  -  -  -  -  -  -  -  -  -  -  -  -  -  - 
    razergenieAUR -> A Qt-based front-end
    >> https://github.com/z3ntu/RazerGenie
        $ git clone https://aur.archlinux.org/razergenie.git
    
    
    -  -  -  -  -  -  -  -  -  -  -  -  -  -  -  - 
    razercommanderAUR -> A GTK-based front-end
    >> https://aur.archlinux.org/packages/razercommander/
    
        $ git clone https://aur.archlinux.org/razercommander.git

```

TROUBLESHOOTING 
🔗 https://github.com/openrazer/openrazer/wiki/Troubleshooting

Razer keyboard led support
🔗 https://openrazer.github.io/
🔗 https://wiki.archlinux.org/index.php/Razer_peripherals
