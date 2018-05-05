The following guide will help you install Linux on the Zybo from Digilent.

## System prerequisite
This project is built with a **Ubuntu 16.04** system. Before you start, you have to source `Build.sh` to install all required packages and prepare your system.

```
$ sudo chmod +x Build.sh
$ source Build.sh -install
```

If you install all packages before simply run

```
$ source Build.sh 
```
to configure the build environment.

## Create system design
### Using the Tcl script
1. Launch Vivado
2. Open the Tcl Console and navigate to the Tcl directory
3. Use `source SimpleLinux.tcl` in Tcl Console
### From scratch
1. Launch Vivado and create a new project. 
2. Choose the `Zybo` or the `xc7z010clg400-1` as part.
3. Create a new block design with a processing system and a system reset. Use `Run Block Automation` for assistance.

![](http://kampis-elektroecke.de/wp-content/uploads/2018/03/ProcessingSystem.png)

4. Use the file `Zybo.xml` inside the `Vivado` directory to configure the Processing System
5. Add additional hardware
6. Create the HDL Wrapper
7. Generate a bitstream
8. Export that bitstream to the SDK

## Build the device tree
1. Open the Xilinx SDK
2. Go to `Xilinx Tools -> Repositories`, add the device tree folder to `Local Repositories` and close it with `OK`

![](http://kampis-elektroecke.de/wp-content/uploads/2018/03/ZyboLinux2.png)

3. Go to `New` and add a new `Board Support Package`
4. Choose `device_tree` in `Board Support Package OS` and click `Finish`
5. Open `device_tree` in the `Board Support Package Settings` Window and choose `2017.1` for `kernel_version`. Finish with `OK`

![](http://kampis-elektroecke.de/wp-content/uploads/2018/03/ZyboLinux3.png)

6. Import the `Bootargs.dts` from the `DeviceTree` folder into the created device tree folder

## Build the boot files
Go to the base directory and source the build script with `compile` option
```
$ source Build.sh -compile
```
The script creates
- BOOT.bin
- uImage
- devicetree.dtb

## Booting up Linux
If the script finished successful and all files got generated, copy them into the `boot` partition of your [prepared](https://github.com/Kampi/Zybo-Linux/wiki/Prepare-SD-Card) SD-Card.  
```
$ cp build/BOOT.bin <SD-Card>/boot/BOOT.bin
$ cp build/devicetree.dtb <SD-Card>/boot/devicetree.dtb
$ cp build/uImage <SD-Card>/boot/uImage
```
Now copy the root filesystem to the SD-Card
```
$ tar -xvzf rootfs/core-image-minimal-dev.tar.gz -C <SD-Card>/root/
```
You also can use the `uEnv.txt` file to configure u-boot
```
$ cp build/uEnv.txt <SD-Card>/boot/uEnv.txt 
```
Place the jumper for the Boot option on the Zybo at the left position to enable the boot from SD-Card and power up your Zybo. Your Linux should boot now!