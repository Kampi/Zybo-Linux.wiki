If you boot the Linux system from the examples, you will have the following interfaces to access the system:
- Serial port (115200 Baud)
- TCP/IP (DHCP enabled)   

I recommend using [PuTTY](https://www.putty.org/) for headless using.

## Compile 'Hello-World' example

The project folder contains all necessary build files for your own Zybo embedded Linux applications. After running the Build-Script with

```
$ source ./Build.sh
```

an environment variable, called `Zynq_gcc`, is added to your `~/.bashrc`. This variable contains the path of the cross-compiler.     
   
1. Open a new shell and change the directory to the `HelloWorld` example
```
$ cd Software/HelloWorld
```
2. Now run the compiler
```
$ $Zynq_gcc HelloWorld.c -o HelloWorld
```
3. Copy the file via `scp` to your Zybo
```
$ scp HelloWorld root@<IP>:/home/root
```
4. Change to your Zybo and run the programm
```
root@Zybo:/# /home/root/HelloWorld
Hello World from Zybo!
```

## Use the compiler in Visual Studio Code

## Compile 'Hello-World' kernel module example

TBD