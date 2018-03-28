Welcome to the Zybo-Linux wiki!  

This page contains information related to running Linux on the Zynq 7000 series platform.

## Run example project
Please use [https://github.com/Kampi/Zybo-Linux/wiki/Prepare-SD-Card](these) instructions to create an SD-Card for running Linux on the zybo.

Navigate to the `Zybo-Linux` directory and run
```
$ sudo chmod +x Build.sh
$ ./Build.sh -example
```
Please check if you have write permissions for the `root` and `boot` partition of your SD-Card.  
The default login is `root` without a password.
