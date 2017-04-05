# Using a Wii Remote on a Windows PC
If you do not have access to a Wii console, it is possible to connect a Wii Remote to a Windows PC using Dolphin and Julian Loehr's Wii remote drivers. A sensor bar is not needed to do this.

## Installing the custom Wii remote drivers
[Download the gamepad drivers](https://www.julianloehr.de/educational-work/hid-wiimote/#download) for your Windows version. Before installing the drivers, you will need to [disable Driver Signature Verification](https://www.julianloehr.de/educational-work/hid-wiimote/#driversignatureveri) if you have a 64-bit version of Windows. Once this is done and the drivers are installed, turn on your computer's Bluetooth receiver and sync the Wii remote to the computer using the sync button on the remote. With Bluetooth on, the Wii remote will show up as a device that's ready to pair. If the drivers are successfully installed, after pairing (without a passcode) the Wii remote will be recognised as a game controller (Windows 7) or as being successfully connected as a Bluetooth device (Windows 8.1+) and the LEDs on the front of the Wii remote will stop flashing.

## Using the Wii remote in Dolphin

Dolphin is a fully-featured open-source Wii and Gamecube emulator that allows you to run Wii games on your Windows, Apple, or Linux computer. It requires CPUs with high Instructions Per Cycle to run well, but it otherwise does not have demanding requirements. [Download the latest stable version](https://dolphin-emu.org/download/) for your computer and install it.

Once Dolphin is installed, launch it and open the controller menu. Within the menu, you have the option to set the different controllers that you can use with Dolphin. Change the first Wii remote option to an emulated Wii remote and click configure, and in the resulting window you can assign the different Wii remote functions to the actual buttons on the Wii remote (assuming that it is connected to your PC) by selecting the remote in the drop down menu and then pressing buttons. You do not need to assign the IR or shake functions to anything, but you will want to configure the Nunchuk (or any other peripherals) to make sure that its buttons are assigned. Once done, it is recommended that you save your new profile for re-use later.

## Playing Wii games in Dolphin

Dolphin can play Wii game ISO files (among others), which can be obtained using a Wii with the homebrew channel installed to dump games into this format. Certain DVD drives can also burn Wii discs into ISOs. Once you have your ISO, it is easy to open it using Dolphin.