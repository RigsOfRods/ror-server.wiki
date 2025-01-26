# Introduction

This tutorial will guide you through the process of building a Rigs of Rods multiplayer server from source.

**Please read thoroughly and do not skip any steps.**

If you just want to run a server without any hassle, you can use a [pre-built package](/gameplay/multiplayer-server-setup/#downloads).

# Windows

### Required programs

The programs listed below are required to build the server, restart your computer after installing all the below tools!

- [Visual Studio 2022 Community](https://visualstudio.microsoft.com/downloads/) (In the "Workloads" tab enable **Desktop development with C++** and in "Individual components" enable "Windows Universal CRT SDK")

- [CMake](https://cmake.org/download/)

- [Conan](https://conan.io/downloads)

- [Git](https://git-scm.com/) (Leave all options to their defaults)


#### Adding the conan remote

Open up a terminal and run the following command:
`conan remote add ror-conan https://git.anotherfoxguy.com/api/packages/rorbot/conan`

### Getting the source

Create a folder where you want the source to be (I will be using `C:\Users\%username%\Documents\GitHub\ror-server`)

While in the folder, press `SHIFT + Right click -> Open command prompt window here`. 
If you are running Windows 10, click `Open PowerShell window here`.

Then run this command to download the source:

`git clone https://github.com/RigsOfRods/ror-server.git .`

![gitclone](https://docs.rigsofrods.org/images/windows-rorserver-git-clone.png)

The directory should now be populated with the source:

![serversource](https://docs.rigsofrods.org/images/server-source.png)


### Running CMake
Open CMake, input the source and build paths:

![cmake1](https://docs.rigsofrods.org/images/cmake-1-server.png)

Click the *Add Entry* and add the following values:  
Name: `CMAKE_PROJECT_TOP_LEVEL_INCLUDES`  
Type: `filepath`  
Value: `cmake/conan_provider.cmake`  

![cmake2.5](https://docs.rigsofrods.org/images/cmake-2.5-server.png)

Click `Configure` and set the generator to Visual Studio 2022:

![cmake2](https://docs.rigsofrods.org/images/cmake-2-server.png)

Click `Finish` and let it generate. Once it's done, it should display some build options highlighted in red:

![cmake3](https://docs.rigsofrods.org/images/cmake-3-server.png)

**(Optional)** Enable Angelscript support if you plan on using scripts.

Now click `Configure` again until all options turn white:

![cmake4](https://docs.rigsofrods.org/images/cmake-4-server.png)

And finally, click `Generate` to create the Visual Studio project.

### Compiling

Click `Open Project` to open Visual Studio.

Once open, set the build to `Release`

![vs2](https://docs.rigsofrods.org/images/VS-server-release.png)

Click `Build` then `Build Solution`

![vs3](https://docs.rigsofrods.org/images/VS-server-build.png)

Wait for it to compile. Your build should be successful:

![vs4](https://docs.rigsofrods.org/images/VS-server-finish.png)

Congratulations! You should now have a `rorserver.exe` inside the `bin` directory:

![compiled-bin](https://docs.rigsofrods.org/images/server-compiled-bin.png)

You can now follow these steps on [running the server](https://docs.rigsofrods.org/gameplay/multiplayer-server-setup/).

# Linux
(requires a terminal and `sudo` access)

#### Required tools

- [Conan](https://conan.io/downloads)

(Debian/Ubuntu)

- `sudo apt-get install build-essential nano cmake git`

(Fedora/CentOS/RPM)

- `sudo dnf group install "Development Tools"`
- `sudo dnf install nano cmake git`

#### Adding the conan remote

Open up a terminal and run the following command:
`conan remote add ror-conan https://git.anotherfoxguy.com/api/packages/rorbot/conan`

### Getting the source

Create rorserver user with no login rights:

`useradd rorserver -s /bin/false`

Make a directory where you want your source to be:

`mkdir ror-server`

Change into the created directory:

`cd ror-server`

Download the source:

`git clone https://github.com/RigsOfRods/ror-server.git .`


The folder should now be populated with the source.

### Running CMake

```
cmake . -Bbuild \
  -DCMAKE_INSTALL_PREFIX:STRING=/usr \
  -DCMAKE_BUILD_TYPE=Release \
  -DCMAKE_PROJECT_TOP_LEVEL_INCLUDES=cmake/conan_provider.cmake \
  -DRORSERVER_WITH_ANGELSCRIPT:BOOL=ON \
  -DRORSERVER_WITH_CURL:BOOL=ON
```

### Compiling

```
$ cd build
$ make -j$(nproc)
```

Your build should be successful:

![linux1](https://docs.rigsofrods.org/images/server-linux-finish.png)

Congratulations! You should now have a `rorserver` binary inside the `/bin` directory.

You can now follow these steps on [running the server](https://docs.rigsofrods.org/gameplay/multiplayer-server-setup/).
