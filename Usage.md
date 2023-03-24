# Applications
If you're a business, you can easily use our utility to generate codes and print them out for your products.
* Inventory
* Product assignments
* Social Redirects

Even if you're a normal person, this utility is fun to mess around with and send funny codes to your friends.

# GUI
This program is GUI based, which is to say you can see the User Interface rather than a Terminal window.

On the main screen, there are two sections:
* The Body
* The Menu Bar

On the Menu Bar there are various different Menus and Sub Menus, each are outlined in this document.

As a default configuration, there are 3 sections to the Body. There is a dropdown box for the different codes you can generate and print, and the UI will change dynamically depending on what you select.

# Menu Bar
As of the latest version, the menu bar has two sections:
* About
* Settings

## About
There are two portions of the About section.
There is the About portion inside the About section. (I know) this will tell you some information about the program, like which version you have installed.

There is also the Printer Resources portion. This will open a webpage on https://github.com/BlueberryTechnologies/Blueberry-Tech-Barcode-Editor/wiki and will show you this guide.

## Settings
This is arguably the more important menu because it has a lot of things you can change, such as:
* Changing the Code Directory
  * This is where you can specify where to generate the codes and where it will store them.
* Code Options > Preview Generated Code
  * This is where you can preview the code you've just generated before you print it.
* Select Printer
  * This is where you can select a printer to print the generated codes to. If you have other printers configured on your computer, you can pick from a list and choose the right printer you want.

# Body
In the body of the GUI, there are multiple options. To start generating and printing, you will need to select what you would like to generate. At the time of making this document, you can print:
* QR Codes
* CODE 128 Codes
* Aztec Codes
* Plain Text
* Images

You must generate a code before you print, and the name of the code must be a valid string. You can also print links.
The accepted list of characters you can print are:
* A-Z, a-z
* /
* :
* .
* _
* 0-9

After the code is generated, you can preview it before you print to a printer. This window is defaulted at 200x200 pixels, but coming in a future update you will be able to select the size of the image and the preview will scale accordingly.