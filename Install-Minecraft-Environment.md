We are going to use the [MineRL](https://minerl.readthedocs.io/en/latest/) library in Julia. 

The installation process will be as follows:
1. Make sure Java 8 SDK is installed on your system, and it is in PATH. This is a requirement from the `minerl` package (probably because Minecraft runs Java :) )
2. Run the provided script in section [Install MineRL](#install-minerl).

## Install and Check Java SDK 8

First of all, let's install Java SDK 8 on `WSL`.

Open `WSL`(Windows Subsystem for Linux) and run 
`sudo apt-get update; sudo apt-get install openjdk-8-jdk` to install Java `8`.

You can check that the install worked by running `java -version` in a `WSL`. It should output `1.8.0` as a version.

One can also reuse an already installed JDK, by simply ordering JDK 8 with highest priority in PATH, and setting JAVA_HOME to that JDK.

### Using Windows directly

One may also set up the environment without WSL. The most important condition for MineRL is that the command `bash` is found.

Given this, one can just set a Windows Bash installation in PATH. The simplest one is to use Git Bash since you most likely have it installed (assuming any user reading this wiki is setting up the environment, and cloning the repo :))

To do this, simply add `C:\Program Files\Git\bin` to PATH.


## Install MineRL

You can install MineRL by running the following script.

```julia
using Pkg

Pkg.add("Conda")
using Conda
Conda.pip_interop(true)
Conda.pip("install", "setuptools==65.5.0")
Conda.pip("install", "pip==21")
Conda.pip("install", "wheel==0.38.0")
Conda.pip("install", "git+https://github.com/eErr0Re/minerl@prog-synth")
Conda.pip("install", "pyglet==1.5")

ENV["PYTHON"] = Conda.PYTHONDIR * "/python3"
Pkg.add("PyCall")
Pkg.build("PyCall")
```

You can test that it worked correctly by running `src/minecraft/getting_started_minerl.jl`.
