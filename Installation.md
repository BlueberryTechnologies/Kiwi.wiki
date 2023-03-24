# Windows

As a prerequisite, you must have a JRE installed on your machine. I've tried packaging it with the installation, but GitHub doesn't allow files above 100mb.

## JRE
I've outlined some ways to install it on Windows:
* OpenJDK
  * This is the open source version of the JDK and can be installed from [here](https://jdk.java.net/20/). The latest version of writing is 20. You'd find the 'Windows/x64' and download the .zip to the right. This downloads the main folder for the JDK and you will need to place it into your JAVA_HOME folder. This is normally: ```C:\\Program Files\Java```
* Oracle
  * You can install it from Oracle themselves, I find this easier because you don't have to fish around inside of File Explorer and you can just install it with a few clicks [here](https://www.oracle.com/java/technologies/downloads/#java20). This version is also JDK 20, but you can also install JDK 17 because of the longer support. Make sure you click on Windows to install the Windows version, and you can choose an installer.

If you've installed Java correctly, you may need to assign the %JAVA_HOME% variable. If you have an error stating "A Java Runtime Environment" is required after you've installed Java. [Here](https://confluence.atlassian.com/doc/setting-the-java_home-variable-in-windows-8895.html) is a webpage stating how to do that.

Once you've installed the JRE everything should work correctly.

## Program Installation
You will need to extract the .ZIP somewhere on your PC. (Desktop, Downloads, Documents, etc...)

Then you can run the .EXE file. This .EXE should work anywhere on your PC as long as the JRE is detected. The default path is your JAVA_HOME folder, and it's where this program looks for it.

After you run the program for the first time, it will make a folder inside your Documents folder. This is the default path for the program. By default, this is where your generated barcodes are placed, and you may change this folder at anytime inside the program and going to ***Settings > Change Code Directory***.

After that the installation is complete. Please proceed to the [usage](https://github.com/BlueberryTechnologies/Blueberry-Tech-Barcode-Editor/wiki/Usage) page.

# MacOS

You don't need any prerequisites to install on MacOS. All the required files are packaged inside the .PKG file.

When you install this file, your Mac might flag this as unknown and it might not let you install. To bypass this, right-click on the file, then go to 'Open With' and choose 'Installer'. If you don't experience this issue then don't worry.

You will then find yourself inside an installer. Follow the prompts and you might need to enter your password or use TouchID. The program should install with no issues.

Then navigate to your 'Applications' folder, this could be straight from Finder or from Launchpad. The program should be in that folder and you can run it normally.

After the installation is complete. Please proceed to the [usage](https://github.com/BlueberryTechnologies/Blueberry-Tech-Barcode-Editor/wiki/Usage) page.

# Linux

For this installation you will need a JRE which can be installed via a JDK. This is required to run this software.

There are various ways to obtain a Java JDK but I will list some here.

To install on a Debian Based Distribution, please follow these steps:

```
apt-get install default-jdk
```
or
```
apt-get install openjdk-17-jdk
```

To install on an Arch Based Distribution, please follow these steps:
```
pacman -S jre17-openjdk
```

After the Java Runtime Environment is installed, navigate to where you installed the .JAR file and launch terminal in that folder, or navigate to that folder in terminal.

To launch the program, enter:
```
java -jar {name}.jar
```
If everything installed correctly, then the program should launch. Proceed to the [usage](https://github.com/BlueberryTechnologies/Blueberry-Tech-Barcode-Editor/wiki/Usage) page.