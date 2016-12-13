## Download Contour
On the [Contour home page](https://github.com/annawoorim/Contour), simply click the green 'Clone or download' button and 
click 'Download ZIP'. Once it downloads, unzip the folder! 

If you **don't** have Java 8 and sbt, proceed to the instructions below.  

## Mac Instructions
For Macs, the easiest way to install Java 8 and sbt is through [Homebrew](http://brew.sh/).

### Install Homebrew
In order to get Homebrew, you'll need to open Terminal. 

In Terminal, paste in the following command:  
```
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"
```

Wait patiently until Terminal tells you the installation has completed :)

_If you've never heard of Terminal before, it's basically a built-in app on Macs 
which lets you type instructions to your operating system! Simply type 'Terminal' 
in your computer's search bar, and it should come up!_

### Install Java 8 and sbt
In Terminal, paste in the following command to download Java:
```
brew cask install java
```

After that installation is complete, paste in the following command to download sbt:
```
brew install sbt
```

## Windows Instructions

### Install Java 8
Download the Java SE Development Kit [here](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html). 
For most Windows computers, you'll select Windows x64 under Java SE Development Kit 8u111.
However, you can make sure which version of Windows your computer is running by following this [guide](https://support.microsoft.com/en-us/kb/827218).

### Install sbt
Instructions on how to install sbt can be found [here](http://www.scala-sbt.org/0.13/docs/Installing-sbt-on-Windows.html). The easiest way to get sbt is through downloading the msi installer. 