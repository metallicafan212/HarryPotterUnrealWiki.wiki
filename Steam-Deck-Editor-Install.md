### INPROGRESS PAGE SCREENSHOTS COMMING

## So, you want to play HP2 on the steam deck, eh?
The new Editor/Engine has partial support for the steam deck, but you have to install the game and engine in desktop mode

## Requirements
* Protontricks
* Desktop mode on the deck
* A copy of HP2 (downloadable from Archive.org through the resources links here)
* Engine setup file (download from the google docs page)
* **(OPTIONAL)** A steam deck dock, a mouse, and a keyboard (this guide can be done just with the trackbar, I did it. KB/Mouse is just easier)

## Setting Proton Tricks up
To do this, you will need to be in desktop mode. From the normal steam deck page, hold the physical power button down
You will get a dialog box like this: (PUT IN POWER DISPLAY SCREENSHOT)

Hit "Enter Desktop Mode"

The deck will now close steam and give you a desktop view

Now, go to the start menu, search for application discovery (SCREENSHOT)

Once in that window, search for protontricks (one word) (SCREENSHOT).
Install proton tricks.

Now, download the editor installer. (SCREENSHOT).

Go to your desktop, double click the steam shortcut, it will open the normal desktop steam view.

Hit "Add non-steam game".

Browse.

Find where you downloaded the editor installer (/home/steamuser/Downloads)
Set the window search to *.*
Add the editor installer.

Now, right click and hit properties on the listing (SCREENSHOT).

Go to compatibility, set it to proton experimental.

Now, minimize steam.

## Installing HP2
TODO! Need to write how to mount a bin/cue (using FuseISO?)

## Installing the engine upgrade
Now that HP2 is installed, you can now install the new engine on top.
Right click the engine installer, and launch using protontricks.
Use the steam profile that we setup before.

Eventually, you'll get a window like this. **IMPORTANT!** Proton will be EMULATING this path. If you followed my instructions earlier, you will have installed HP2 to your desktop. The linux partition is mounted as drive Z. (SCREENSHOT).

Navigate to Z:\home\steamuser\Desktop\HP2

Now hit next and keep all the default options.

After a bit, the installer will be done.

## Enabling HP2 to run on the deck
Now, you will add HP2 as a shortcut to steam.
(SAME PROCESS AS ABOVE).

Launch it through steam once to make sure you get this window (SCREENSHOT).

Now, double click the "Gaming Mode" shortcut on the desktop. Your deck will reboot back into the normal mode.

## Playing HP2
Now that HP2 is added, you're going to have to setup the controls. By default, the deck is going to use layouts meant for emulating the keyboard and mouse, you don't want that. Instead, you want the layout that will emulate a real controller, as the new engine has XInput support.

Once set, hit play, use the touchscreen to hit new game and a slot, and the game should boot up with controller support!