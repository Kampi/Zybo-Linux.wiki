The following guide will help you install Linux on the Zybo from Digilent.

## System prerequisite
This project is built with a **Ubuntu 14.04** system. Before you start, you have to source `PrepareSystem.sh` to install all required packages and prepare your system.

```
$ sudo chmod +x Build.sh
$ source Build.sh -install
```

## Create system design
1. Launch Vivado and create a new project. 
2. Choose the `Zybo` or the `xc7z010clg400-1` as the part.
3. Create a new block design with a processing system and a system reset. Use `Run Block Automation` for assistance.
![](http://kampis-elektroecke.de/wp-content/uploads/2018/03/ProcessingSystem.png)
4. Use the file `Zybo.xml` inside the `Vivado` directory to configure the Processing System
5. Add additional hardware
6. Create the HDL Wrapper
7. Generate a bitstream
8. Export that bitstream to the SDK

## Build the device tree

## Prepare the SD-Card