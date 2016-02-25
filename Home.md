![](https://github.com/bqlabs/libusb-cross-builder/raw/master/doc/logo-libusb.png)

# Libusb Cross-builder

[Libusb](http://libusb.info/) is a C library that provides **generic access** to USB devices. It is multiplatform (Linux, OS X, Windows, Android, OpenBSD...)

The source code is located in [this github repo](https://github.com/libusb/libusb)

We will compiled it for Windows machines, from a Linux computer. The package **libusb-windows-1.tar.gz** will be generated (as well as a program example for testing)

# Cross-compiling the libusb library

It has been tested on a **Ubuntu 15.10** machine

Follow these steps:

* **Install the git client** (if you already do not have it):
```
$ sudo apt-get install git
```

* **Clone the libusb-cross-builder repo**:

```
$ git clone https://github.com/bqlabs/libusb-cross-builder.git
```

* **Enter into the libusb-cross-builder directory**:

```
$ cd libusb-cross-builder
```

* **Execute the crossbuild.sh script**:

```
$ bash crossbuild.sh
```
After some time, the packages **libusb-windows-x.tar.gz**, **libusb-windows-x.zip** and ""listdevs-example-windows-3.zip** will be generated in the working directory

## Manual method

This method is mainly for debugging. All the steps performed by the packaging script are described bellow:

* Install the [mingw](http://www.mingw.org/) GNU cross compiling tools
```
sudo apt-get install mingw-w64
```

* **Create a temporal directory** for cross-compiling:
```
mkdir cross
cd cross
```

* **Clone the libusb github repo**:
```
git clone https://github.com/libusb/libusb.git
```

* **Enter into the libusb** directory:
```
cd libusb
```

* **Prepare for building**:
```
./autogen.sh
```

* **Configure for cross-compilation**:
```
./configure --build=x86-unknown-linux-gnu --host=i686-w64-mingw32 --target=i686-w64-mingw32 --prefix=$HOME/.win
```
* **Let's cross compile!**
```
make
```
* **Install the library for cross-linking:**
```
make install
```
The library and the .h files will be copied to **$HOME/.win**  
The **directory structure** created is:
```
~/.win  
    /bin  
        libusb-1.0.dll  
    /lib
        libusb-1.0.a
        libusb-1.0.dll.a
        libusb-1.0.la
        /pkgconfig
            libusb-1.0.pc
    /include
       /libusb-1.0
           libusb.h
```

## Compiling a program example

Once the **libusb is cross compiled**, either using the crossbuild.sh script or doing it manually, we will compile an example that uses this library to show all the USB devices

* **Enter into the examples directory**
```
cd examples
```
* **Compile the listdev program**

```
$ x86_64-w64-mingw32-gcc -o listdevs.exe listdevs.c -I $HOME/.win/libusb/include/libusb-1.0 -L $HOME/.win/libusb/lib -static -lusb-1.0
```
The file **listdevs.exe** is generated. Note that it has been compiled **statically**, so that the .exe can be directly executed in windows without having to install the libusb library

# Testing on Windows 7

## Virtual Machine

Copy the listdevs.exe on the Windows 7 virtual machine (or a real one). Open the **command line interface** and execute the file:

![](https://github.com/bqlabs/libusb-cross-builder/raw/master/doc/listdevs-windows-test.png)

When running on the **virtual machine**, the list of usb devices will be very small or even none

## Real windows machine

This is another screenshot of the program executed on a real windows 7 machine (thanks to Pablo Clemente):

![](https://github.com/bqlabs/libusb-cross-builder/raw/master/doc/listdevs-windows-test2.png)

* [**2016/Feb/22**] Reported by **Carlos Díaz**. It works in Windows 10. Thanks for testing!

![](https://github.com/bqlabs/libusb-cross-builder/raw/master/doc/Listdevs-windows-10-test-carlos-diaz.png)

## Author

* Juan González-Gómez (Obijuan)

## Credits
* **Pablo Clemente** (Paclema). Testing. Thanks! 
* **Carlos Díaz**. Testing. Thanks!
* **Sebastián Gallardo**. Testing. Thanks!

## License

![](https://github.com/bqlabs/libusb-cross-builder/raw/master/doc/bq-logo-cc-sa-small-150px.png)

Licensed under [Creative Commons Attribution-ShareAlike 4.0 International License](http://creativecommons.org/licenses/by-sa/4.0/)
