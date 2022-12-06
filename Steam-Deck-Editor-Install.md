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
You will get a dialog box like this: ![image](https://user-images.githubusercontent.com/5996243/205790939-3d321ab3-0e54-4edb-9b53-22fb8fa0dd0d.png)

Hit "Switch to Desktop Mode"

The deck will now close steam and give you a desktop view

Now, go to the start menu, search for discover. 
![image](https://user-images.githubusercontent.com/5996243/205791087-69eabf71-cb24-4b44-b5f0-35de66945d9b.png)


Once in that window, search for protontricks (one word).
![image](https://user-images.githubusercontent.com/5996243/205791707-253a1c3d-7b0a-4566-b1e8-8a76d269ddcd.png)



Install proton tricks.

Now, download the editor installer. 
![image](https://user-images.githubusercontent.com/5996243/205791382-716d3406-9c9e-4a2b-8093-2bc3032efce9.png)


Go to your desktop, double click the steam shortcut, it will open the normal desktop steam view.
![image](https://user-images.githubusercontent.com/5996243/205791494-841cbd9c-c0e1-446f-9bfa-08e04b2e2762.png)

![image](https://user-images.githubusercontent.com/5996243/205791521-abdadd9e-72c9-47bf-89ee-a5909b6a253d.png)

Hit "Add non-steam game".

Browse.

![image](https://user-images.githubusercontent.com/5996243/205791875-063645c0-b8af-427e-a78a-2e2cf60f6bf9.png)

Find where you downloaded the editor installer (/home/deck/Downloads)
Set the window search to *.*
Add the editor installer.

![image](https://user-images.githubusercontent.com/5996243/205792042-215ea5c2-89a3-4354-9fe2-510001d84d52.png)
![image](https://user-images.githubusercontent.com/5996243/205792081-0b702d83-4785-45a2-874c-d205ab1cb4cd.png)


Now navigate back to the steam library and click the new non steam game.
![image](https://user-images.githubusercontent.com/5996243/205792259-fb3884d2-2ab6-4f81-bdaa-5b7d001dcb8a.png)


Now, right click and hit properties on the listing.

![image](https://user-images.githubusercontent.com/5996243/205792286-69695eb6-31e3-4064-a98d-1ff3802270f7.png)


Go to compatibility, set it to proton experimental.

![image](https://user-images.githubusercontent.com/5996243/205792324-5322fc83-767c-43f1-830e-28f881f1ed43.png)


Now, minimize steam and restart the steam deck, and put it back into desktop mode.

## Installing HP2
TODO! Need to write how to mount a bin/cue, maybe copying them from a pc???

## Installing the engine upgrade
Now that HP2 is installed, you can now install the new engine on top.
Right click the engine installer, and launch using protontricks.

![image](https://user-images.githubusercontent.com/5996243/205792984-2e990412-e556-4c75-93f6-83911be661e9.png)


If you get a warning message saying you need to run a command in the terminal, copy that command and close the protontricks launcher.

Open "konsole" in the start menu, paste that command, and then hit enter. Now, launch the engine installer again.

Use the steam profile that we setup before.

![image](https://user-images.githubusercontent.com/5996243/205793832-1b73bc3f-4fc6-4b3f-b218-bf6458676537.png)


Eventually, you'll get a window like this. **IMPORTANT!** Proton will be EMULATING this path. If you followed my instructions earlier, you will have installed HP2 to your desktop. The linux partition is mounted as drive Z.


![image](https://user-images.githubusercontent.com/5996243/205793900-6d7bff07-0df8-4230-b9e4-fa2f767a2e4f.png)

Navigate to Z:\home\deck\Desktop\HP2

![image](https://user-images.githubusercontent.com/5996243/205793999-e1581a9b-3759-4e27-bf56-e05b4023f6d3.png)
![image](https://user-images.githubusercontent.com/5996243/205794028-4171559a-42e8-43e5-a552-c1d4247db0b2.png)


Now hit next and keep all the default options.

![image](https://user-images.githubusercontent.com/5996243/205794067-c18c2768-6324-40e7-a4bf-1257ed2bc5da.png)


After a bit, the installer will be done.

## Enabling HP2 to run on the deck
Now, you will add HP2 as a shortcut to steam.

Browse to the game's system folder and add game.exe.

(SAME PROCESS AS ABOVE).

![image](https://user-images.githubusercontent.com/5996243/205794199-2fa16047-d56f-43a3-900f-07c7073d6fd1.png)

![image](https://user-images.githubusercontent.com/5996243/205794308-f2d6dbd2-26fc-4cc6-be2a-ac59286b0ca2.png)


Launch it through steam once to make sure you get this window.

![image](https://user-images.githubusercontent.com/5996243/205794375-a0ce8eed-fedb-47e5-99d4-777dfac110a0.png)


Now, close that window, close steam, and double click the "Return to Gaming Mode" shortcut on the desktop. Your deck will reboot back into the normal mode.

## Playing HP2

![image](https://user-images.githubusercontent.com/5996243/205794527-6252aa51-7563-45d4-b08a-3e0d85da6078.png)


Now that HP2 is added, you're going to have to setup the controls. By default, the deck is going to use layouts meant for emulating the keyboard and mouse, you don't want that. Instead, you want the layout that will emulate a real controller, as the new engine has XInput support.

Go to the game section, hit the controller icon on the right.
![image](https://user-images.githubusercontent.com/5996243/205794597-b27b73a6-1498-405c-86e2-1365ae6d094b.png)

Make sure it's set to "Gamepad"

![image](https://user-images.githubusercontent.com/5996243/205794736-cc4d54c9-0e8b-43a1-9796-66234cf1443c.png)


Once set, hit play, use the touchscreen to hit new game and a slot, and the game should boot up with controller support!
![image](https://user-images.githubusercontent.com/5996243/205794865-c40fe7d0-6107-404e-8960-d5c4acd70955.png)
![image](https://user-images.githubusercontent.com/5996243/205794896-652fa554-8019-4968-a32a-72db45dddfe6.png)

# Forcing the game to run in a specific resolution while docked
You must do this BEFORE starting the game for the first time (the front end app doesn't count as a game start). Otherwise, the game will default to the steam decks resolution and you will have to set it to the correct resolution in game or in the console using setres 1920x1080.

Hit properties on the game listing.
![image](https://user-images.githubusercontent.com/5996243/205796864-054c8ed7-795a-4c77-a7d0-a83b92a42cf7.png)
![image](https://user-images.githubusercontent.com/5996243/205796907-df607e79-69e2-49ad-8a12-67e12548c648.png)

Scroll down and set your resolution here.
![image](https://user-images.githubusercontent.com/5996243/205796962-8b69daec-a21d-42eb-867f-317073a91199.png)


# Uncapping the FPS for better input
Press the ... button on the right of the deck.

A menu like this will pop up.

![image](https://user-images.githubusercontent.com/5996243/205795086-bdaad2a4-c394-4fc1-928d-bcada8bfc1c9.png)

Click the battery icon.

![image](https://user-images.githubusercontent.com/5996243/205795141-318655fb-a080-4d82-bce6-3172d6498394.png)

Set the Framerate Limit to "off"
![image](https://user-images.githubusercontent.com/5996243/205795192-10157b19-5df6-4d81-9993-a75e5e5ef1aa.png)


# Gameplay
https://www.youtube.com/watch?v=c97ygDOeFcQ
