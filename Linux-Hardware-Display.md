# H A R D W A R E 

**TABLE OF CONTENT**

* Display
* nVidia
* Video
* Camera

---


## D I S P L A Y  &  V I D E O 

	$ xorg-xbacklight -> Brightness, might not work with nvidia 

smartdimmer - Change LCD brightness on Geforce cards
ddccontrol - a program to control monitor parameters
gddccontrol - a program to control monitor parameters
xvattr - Utility to change Xv attributes

---


## N V I D I A 

https://wiki.archlinux.org/index.php/NVIDIA


**NVIDIA: AUTOMATIC CONFIGURATION**

_/etc/X11/xorg.conf_

Configuration tool to create an Xorg server configuration. This will greate a backup of the original xorg.conf 

	`# nvidia-xconfig` 


**NVIDIA: CONFIGURE XORG**
Prefer _/etc/X11/xorg.conf.d/20-nvidia.conf_ over _/etc/X11/xorg.conf_ in order to adjust various settings

**NVIDIA: XORG RESET**

Generate a skeleton for `xorg.conf`. This should create a _xorg.conf.new_ file in _/root/__ that you can copy over to _/etc/X11/xorg.conf_

	`# Xorg :0 -configure`


**NVIDIA: EDIT THE 20-NVIDIA.CONF**
Below is the most basic setup extended with a few options from Arch wiki. 

```
/etc/X11/xorg.conf.d/20-nvidia.conf
---
  Section "Device"
    Identifier "Nvidia Card"
    Driver "nvidia"
    VendorName "NVIDIA Corporation"
    BoardName "GeForce GTX 1060"
    Option "ConnectedMonitor" "DFP"
      # Bypass monitor check up on startup 
    Option "RegistryDwords" "EnableBrightnessControl=1" 
      # Enabling brightness control
  EndSection
```

Will list all the attributes and the targets to which the apply.

	`$ nvidia-settings --query all`

**NVIDIA: GUI TOOL**
Per user we can extend it ourselves or with a little help from nvidia GUI tool. 
Configure in GUI and save _~/.nvidia-settings-rc_

**NVIDIA: XINITRC - AUTOSTART ON LOGIN**
Fetch the settings made with gui on login with .xinitrc which controls what X applications. Started when you log into X (or startx). Might look something like this:

	`nvidia-settings --load-config-only & xterm & evilwm`

To use it, but also have nvidia-settings upload your settings, you could create an ~/.xinitrc with the contents:

	`nvidia-settings --load-config-only & . /etc/X11/xinit/xinitrc`

Does _.nvidia-settings-rc_ contain the changes you did in Nvidia x server settings?
Because changes to the Display Configuration are not included. If you only changed some settings maybe just set them via `$ nvidia-settings --assign` in a simple autostart script or in _.xinitrc_
`$ nvidia-settings --help` will show some info on how to use the _--assign_ option.

**NVIDIA: INSTALL**

```
	$ lspci -k | grep -A 2 -E "(VGA|3D)" <- What gpu are you useing 
	$ mhwd-kernel -li -> What kernel are you useing nvidia (for use with the linux kernel), nvidia-lts (for use with the linux-lts kernel)
	$ pacman -S nvidia -> NVIDIA drivers for linux, https://www.archlinux.org/packages/extra/x86_64/nvidia/
	$ pacman -S lib32-nvidia-utils ->! For 32-bit application support. ! Enable 32-bit in pacman 
	$ pacman -S nvidia-settings -> Tool for configuring the NVIDIA graphics driver, https://www.archlinux.org/packages/extra/x86_64/nvidia-settings/
	$ pacman -S nvidia-utils -> NVIDIA drivers utilities, https://www.archlinux.org/packages/extra/x86_64/nvidia-utils/
	$ pacman -S cuda -> NVIDIA's GPU (cuda-sdk) programming toolkit, https://www.archlinux.org/packages/community/x86_64/cuda/
```

Reboot. The nvidia package contains a file which blacklists the nouveau module, so rebooting is necessary

---


**Manjaro notes:**
https://wiki.manjaro.org/index.php/Configure_Graphics_Cards

	`$ sudo mhwd -a pci nonfree 0300`

5. Installing Codecs and plugins
Of course, you are going to use your personal system for recreational works like watching videos and listening to your favorite song. But before that, you will have to install codecs for these audio and video files.

Type the below command in the terminal:
	$sudo pacman -S a52dec faac faad2 flac jasper lame libdca libdv libmad libmpeg2 libtheora libvorbis libxv wavpack x264 xvidcore gstreamer0.10-plugins

However, installing a media player like VLC imports all the necessary codecs and installs it.
	
	$ sudo pacman -S vlc

You may add a music player too:
	
	$ sudo pacman -S amarok

---


## R E D S H I F T 

**DisplayLight**
Adjusts the color temperature of your screen according to your surroundings 

	$ redshift 

| Place 		| Lon 		| Lat 			|
|:--- 			| :--- 			| :--- 			|
| Sweden, 		| N 62°00′00″ 	| E 15°00′00″  	|


**Backup**

	~/.config/redshift/redshift.conf
	~/.config/redshift/redshift.conf

redshift-gtk will give you a tray icon too.

---


## C A M E R A

### VIA A VIRTUAL WEBCAM VIDEO FEED
You can use v4l2loopback to achieve cross-program video transfer

> [ Arch Wiki / v4l2loopback-dkms ](https://www.archlinux.org/packages/community/any/v4l2loopback-dkms/)
> [ YouTube / tuxfoo ](https://www.youtube.com/watch?v=Eca509IDLdM)

* v4l2loopback
* Obs

**Install**

	$ sudo pacman -S v4l2loopback-dkms

You will also need the right kernel headers. 

      $ sudo pacman -S linux-headers 
      
!! Be sure to check what kernel you run. Get the right ones !!

Next take a look at dkms this. More on this can be found in the pacman/aur section.

      $ sudo pacman -S dkms


**Load the v4l2loopback module** 
This will create an additional _video-device_, e.g: `/dev/video0`

	$ sudo modprobe v4l2loopback

Verify that a new virtual video device WfRecorder has been created:

	$ v4l2-ctl --list-devices

```
WfRecorder (platform:v4l2loopback-000):
	/dev/video2   
```

(the number depends on whether you already had video devices on your system), which can be fed by various programs. 

__Note:__ Kernel headers might not work with Manjaro. The dkms package might help. Install: `$ sudo pacman -S dkms` and the kernel headers eg: _linux414-headers_. You might want to run `$ sudo dkms autoinstall` afterwards. Then load the _v4l2 module_ again. 

---


**Tested feeders**

GStreamer-1.0: using the "v4l2sink" element
_Gem(>=0.93)_ using the _"recordV4L2"_ plugin in theory most programs capable of writing to a v4l2 device should work. The data sent to the _v4l2loopback_ device can then be read by any v4l2-capable application.

**OPTIONS**
if you need several independent loopback devices, you can pass the "devices" option, when loading the module; e.g.

	# modprobe v4l2loopback devices=4

will give you 4 loopback devices (e.g. /dev/video1 ... /dev/video5)
you can also specify the device IDs manually; e.g.

	# modprobe v4l2loopback video_nr=3,4,7

will create 3 devices (/dev/video3, /dev/video4 & /dev/video7)

	# modprobe v4l2loopback video_nr=3,4,7 card_label="device number 3"

_"the number four"_, _"the last one"_ will create 3 devices with the card names passed as the second parameter:

```
    /dev/video3 -> device number 3
    /dev/video4 -> the number four
    /dev/video7 -> the last one
```

if you encounter problems detecting your device with Chrome/WebRTC you can try 'exclusive_caps' mode:

	`# modprobe v4l2loopback exclusive_caps=1`

will enable 'exclusive_caps' mode that only reports CAPTURE/OUTPUT capabilities exclusively. the newly created device will announce OUTPUT capabilities only (so ordinary webcam applications (including Chrome) won't see it). as soon as you have attached a producer to the device, it will start announcing CAPTURE capabilities only (so applications that refuse to open devices that have other capabilities apart from capturing can open it too.)


**FROM OBS**

__USAGE WITH V4L2LOOPBACK__ Make sure to load the _v4l2loopback module_ and check the Device Path.
If using Chrome or Chromium you must use the option _exclusive_caps=1_.

* Open OBS and select the menu entry 
	`Tools > V4L2 Video Output`
* Fill in the Device Path and select the appropriate video format.
* Click the Start button.

**TO SKYPE**

	`# modprobe v4l2loopback devices=1 video_nr=10 card_label="OBS Cam" exclusive_caps=1`

**Install obs-v4l2sink (AUR)**

```
	$ git clone https://aur.archlinux.org/obs-v4l2sink.git
	$ makepkg
	$ sudo packman -U obs....
```
