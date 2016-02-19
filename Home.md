# Libusb

libusb is a C library that provides generic access to USB devices

[Libusb](http://libusb.info/)

# Notes on cross-compiling for windows

* [Libusb github repo](https://github.com/libusb/libusb)

## Steps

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

# Compiling a program example

* **Enter into the examples directory**
```
cd examples
```
* **Compile the listdev program**

```
$ i686-w64-mingw32-gcc -o listdevs.exe listdevs.c -I$HOME/.win/include/libusb-1.0/ -L $HOME/.win/lib -static -lusb-1.0
```
The file **listdevs.exe** is generated. Note that it has been compiled **statically**, so that the .exe can be directly executed in windows without having to install the libusb library

# Testing on Windows 7

## Virtual Machine

Copy the listdevs.exe on the Windows 7 virtual machine (or a real one). Open the **command line interface** and execute the file:

![](https://github.com/bqlabs/libusb-cross-builder/raw/master/doc/listdevs-windows-test.png)

When running on the **virtual machine**, the list of usb devices will be very small or even none

## Real windows machine

This is another screenshot of the program executed on a real windows 7 machine:

![](https://github.com/bqlabs/libusb-cross-builder/raw/master/doc/listdevs-windows-test2.png)
