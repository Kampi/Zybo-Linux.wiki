The following guide will help you install Linux on the Zybo from Digilent.

## System prerequisite
This project is built with a **Ubuntu 14.04** system. Before you start, you have to source `Build.sh` to install all required packages and prepare your system.

```
$ sudo chmod +x Build.sh
$ source Build.sh -install
```

## Create system design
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

6. Import the `Bootargs.dts` from the `DeviceTree` folder into the created device tree folder (imported as a link in the example project)

## Build the boot files
Go to the base directory and source the build script with `compile` option
```
$ source Build.sh -compile
```
The script creates
- BOOT.bin
- uImage
- devicetree.dtb