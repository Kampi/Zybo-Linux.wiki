The following guide will help you install Linux on the Zybo from Digilent.

## System prerequisite
This project is built with a **Ubuntu 14.04** system. Before you start, you have to source `PrepareSystem.sh` to install all required packages and prepare your system.

```
$ sudo chmod +x Build.sh
$ source Build.sh -install
```

## Create system design
Launch Vivado and create a new project. Choose the `Zybo` or the `xc7z010clg400-1` as the part.