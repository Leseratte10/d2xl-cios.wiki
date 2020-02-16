Compiling the d2xl-cIOS is a pretty complicated task. It requires devkitARM r32, which (as far as I know) can only be compiled and run on Debian Squeeze or older (which is pretty old). 

Thus, I'd recommend to use a Docker container with Debian Squeeze to compile the cIOS, instead of trying to compile on your host machine. 

If you are interested in compiling devkitARM yourself, you can take a look at my [compile-devkitARM-r32](https://github.com/Leseratte10/compile-devkitARM-r32) repository, which contains the Dockerfile and code to compile devkitARM r32. 

If you are just interested in compiling the d2xl-cIOS, there is a Dockerfile in this repository that can do exactly that (while downloading a precompiled version of devkitARM from my server). 

## Compiling on Linux

1. If you haven't already, install Docker (for example, using `apt install docker`)
1. Checkout the repo and open a terminal in the repository folder
1. Create the docker container using `sudo docker image build -t cios .` (`cios` can be any container name you want)<br/>After that is finished, you have a container named "cios" which is capable of compiling the d2xl-cIOS.
1. Compile the cIOS using `sudo docker run -v $(pwd):/docker-mountpoint -it cios`
1. The resulting cIOS binaries should be in the folder `build` (ciosmaps.xml and a d2xl-* subfolder)
1. To recompile again after making changes to the source code, repeat steps 3. and 4. - repeating only step 4 will result in compiling the old version again.

## Compiling on Windows 7 / 8 / 8.1

1. Make sure that Virtualization is enabled in your BIOS (if you ever used a Virtual Machine, it probably is)
1. Download and install Docker Toolbox (pick the newest version [from here](https://github.com/docker/toolbox/releases))<br/>During the installation, select all the additional components and setup tasks.
1. Open the "Docker Quickstart Terminal" icon on your Desktop. It will configure some stuff, then you should see a mingw64 prompt (like `yourname@computername MINGW64 /c/Program Files/Docker Toolbox`)
1. TODO (this tutorial is still incomplete)

You can now copy the contents of the build folder to the d2x-cios-installer folder and install the cIOS. 
cIOS created using this method will always have a version number of v999, with the description containing the git commit ID. 
