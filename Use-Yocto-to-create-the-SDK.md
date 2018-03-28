Follow this guide to compile a new SDK (including cross compiler) for the Zybo.

## System prerequisite
This project is built with a **Ubuntu 14.04** system. Before you start, you have to source `Build.sh` to install all required packages and prepare your system.
```
$ sudo chmod +x Build.sh
$ source Build.sh -install
```
Next step is to setup Yocto:
```
$ source Build.sh -yocto
```
The script starts to download Yocto and the Xilinx-Meta package. After that, the script configures your environment for the Zybo.