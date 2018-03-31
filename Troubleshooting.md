Please check the following errors, if you have any problems with your project.

#### Kernel hangs at boot

![](http://kampis-elektroecke.de/wp-content/uploads/2018/03/KernelError1.png)

Please check your `kernel_version` parameter in the `Board Support Package Settings` of the Xilinx SDK and change it to `2017.1`. Create a new device tree with 
```
$ ./Build.sh -devicetree
```
and boot the Zybo again.
