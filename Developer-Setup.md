Setting up Dev Environments and IDEs
====================================

These instructions should be helpful for any reasonable dev environment. Zscript was developed on PCs running Ubuntu 18.04->22.04. Other envs may be supported more directly in future.

The project has components that build using a number of languages and tools, including some embedded compilers. However, to get a simple build working you only need Java, Maven and a reasonable version of GCC. The embedded tools only become necessary if you enable corresponding build switches.

Instructions for Ubuntu
-----------------------

### Git

Git should Just Work. I'm using the default version on Ubuntu 22.04:
```
$ git --version
git version 2.34.1
```
And I cloned this project under `~/ZscriptProject`, so examples below generally reference `~/ZscriptProject/zscript` - adjust to taste. 


### Java

Install a JDK for at least Java 11. I'm using an Ubuntu (22.04) standard JDK (`apt install openjdk-11-jdk`):

```
$ java -version
openjdk version "11.0.23" 2024-04-16
OpenJDK Runtime Environment (build 11.0.23+9-post-Ubuntu-1ubuntu122.04.1)
OpenJDK 64-Bit Server VM (build 11.0.23+9-post-Ubuntu-1ubuntu122.04.1, mixed mode, sharing)
```
I use `update-alternatives` to select the right JDK (eg `update-alternatives --list java`).


### Maven

The project is built using Maven (which pulls in the Maven-NAR plug-in for compiling the C/C++ components), and it's the default one with Ubuntu (`apt install maven`):

```
$ mvn --version
Apache Maven 3.6.3
Maven home: /usr/share/maven
Java version: 11.0.23, vendor: Ubuntu, runtime: /usr/lib/jvm/java-11-openjdk-amd64
Default locale: en_GB, platform encoding: UTF-8
OS name: "linux", version: "6.5.0-41-generic", arch: "amd64", family: "unix"
```

You should be able to run `mvn install` from a command-line, and it should work.

### GCC

Any reasonably up-to-date GCC should be fine. Again, default Ubuntu should work:

```
$ gcc --version
gcc (Ubuntu 12.3.0-1ubuntu1~22.04) 12.3.0

```

This is used for building the native Zscript core libs and running tests on it. The core code is a template header library, so dependent sub-projects pull in the sources. 

All locally compiled Zscript libraries are compiled in 32 bit mode, so an additional install of `gcc-multilib` and `g++-multilib` is necessary. 
These installs must be of the same version as the main GCC install (of course), but if the default Ubuntu version is used, then they can be installed with:
```
apt install gcc-multilib g++-multilib
```

IDE
---
Use whatever IDE you like, but note:
* There are formatter definitions in the [project's misc directory.](https://github.com/susanw1/zscript/tree/master/misc)
* You'll need to find a way to work with Java/Maven and C/C++. The project uses Maven NAR as a Native Archive builder for the C/C++.

Target-Specific Toolchains
--------------------------
   
### ARM GCC

General help about getting ARM dev tools: https://askubuntu.com/questions/1243252/how-to-install-arm-none-eabi-gdb-on-ubuntu-20-04-lts-focal-fossa

Current (2022) ARM tools: https://developer.arm.com/tools-and-software/open-source-software/developer-tools/gnu-toolchain/downloads

I manually unpacked the Linux x86_64 one into `/opt/arm`:

```
$ ls /opt/arm/arm-gnu-toolchain-11.3.rel1-x86_64-arm-none-eabi/
11.3.rel1-x86_64-arm-none-eabi-manifest.txt  arm-none-eabi  bin  include  lib  libexec  share
```

And then created useful sym-links:

```
$ cd /opt/arm
$ sudo ln -s arm-gnu-toolchain-11.3.rel1-x86_64-arm-none-eabi/ gcc-arm-none-eabi-current
$ sudo ln -s /opt/arm/gcc-arm-none-eabi-current/bin/arm-none-eabi-* /usr/bin
```

Enable the ARM bare metal "no-os" build with `mvn -Pbuild-arm ...`

### AVR (Arduino) GCC

TODO

Enable the Arduino build with `mvn -Pbuild-arduino ...`

    