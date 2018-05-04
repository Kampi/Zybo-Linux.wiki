Welcome to the **Zybo-Linux** wiki!  

This page contains information related to running Linux on the Zynq 7000 series platform.

## Run example project
Please use [these](https://github.com/Kampi/Zybo-Linux/wiki/Prepare-SD-Card) instructions to create an SD-Card for running Linux on the Zybo.

Navigate to the `Zybo-Linux` directory and run
```
$ sudo chmod +x Build.sh
$ ./Build.sh -example
```
or
```
$ sudo chmod +x Build.sh
$ ./Build.sh -ramdisk
```

Please check if you have write permissions for the `root` and `boot` partition of your SD-Card.  
The default login is `root` without a password.
