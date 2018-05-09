If you boot the Linux system from the examples, you will have the following interfaces to access the system:
- Serial port (115200 Baud)
- TCP/IP (DHCP enabled)   

I recommend using [PuTTY](https://www.putty.org/) for headless using.

## Generate an SSH-Key for your Zybo
Use the following stepts to install a user-specific ssh key on your Zybo. If you do this you don´t have to use a passphrase anymore when using ssh, scp, etc. when you access the Zybo from your host pc.
1. Open a terminal on your host pc
2. Execute the following command to generate an ssh key for the current user
```
$ ssh-keygen -t rsa
```
3. Type in your passphrase
4. Copy the generated `id_rsa.pub` file to your Zybo
```
$ scp ~/.ssh/id_rsa.pub root@192.168.178.150:/home/root
```
5. Open a terminal on your Zybo
6. Create a new `~/.ssh` folder for the user root
```
$ cd /home/root
$ mkdir ~/.ssh
```
7. Copy the content of the ssh-key to that folder and remove the used key file
```
$ id_rsa.pub >> ~/.ssh/authorized_keys
$ chmod 700 ~/.ssh/authorized_keys
$ rm id_rsa.pub
```
From now on you can use the `scp` command from your host without using a passphrase.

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