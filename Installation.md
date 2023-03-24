# Windows

You don't need any prerequisites to install on Windows. All the required files are packaged inside the .ZIP that you install.

You will need to extract the .ZIP somewhere on your PC. (Desktop, Downloads, Documents, etc...)

Then you can run the .EXE file. This .EXE must stay inside this folder because of the required files in the JRE folder. This is the Java Runtime Environment required files that the program needs to run.

After you run the program for the first time, it will make a folder inside your Documents folder. This is the default path for the program. By default, this is where your generated barcodes are placed, and you may change this folder at anytime inside the program and going to ***Settings > Change Code Directory***.

After that the installation is complete. Please proceed to the Usage page.

# MacOS

You don't need any prerequisites to install on MacOS. All of the required files are packaged inside of the .PKG file.

When you install this file, your Mac might flag this as unknown and it might not let you install. To bypass this, right click on the file then go to 'Open With' and choose 'Installer'. If you don't experience this issue then don't worry.

You will then find yourself inside of an installer. Follow the prompts and you might need to enter your password or use TouchID. The program should install with no issues.

Then navigate to your 'Applications' folder, this could be straight from Finder or from Launchpad. The program should be in that folder and you can run it normally.

After the installation is complete. Please proceed to the Usage page.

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
If everything installed correctly, then the program should launch.