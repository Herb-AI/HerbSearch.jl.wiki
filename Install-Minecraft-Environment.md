We are going to use the [MineRL](https://minerl.readthedocs.io/en/latest/) library in Julia. 

The installation process will be as follows:
1. Make sure Java 8 SDK is installed on your laptop and it is in PATH. This is a requirement from the `minerl` package (probably because Minecraft runs Java :) )
2. Install julia [PyCall](https://github.com/JuliaPy/PyCall.jl) library to enable calling `python` functions from julia
3. Install `minerl`
4. Watch and enjoy how simple AI plays Minecraft 😄 

<details open>
<summary>Windows</summary>
<br>

## Install Julia

Visual Studio Code has a built in extension that downloads Julia. This can be found by clikcing on View -> Extensions -> typing "Julia" in the search field

Otherwise follow the instructions on https://julialang.org/downloads/


## Install and Check Java SDK 8

### Install 

First of all, let's install Java SDK 8 on `WSL`.

Open `WSL`(Windows Subsystem for Linux) and run 
`sudo apt-get update; sudo apt-get install openjdk-8-jdk` to install Java `8`.

You can check that the install worked by running `java -version` in a `WSL`. It should output `1.8.0` as a version.

### Pycall
After Julia is installed, open the REPL by running `julia` from cmd or _PowerShell_
1. type `]` to enter the package manager mode. 
2. `add PyCall` (Case sensitive) to install the _PyCall_ julia package that will enable interopability between Julia and Python.
Alternatively, you can use `using Pkg; Pkg.add("PyCall")` in the normal REPL.
3. Hopefully the installation worked :)

### MineRL
Open a new file and save the following code to install `minerl`
```jl
using Pkg 
using PyCall

if Sys.iswindows()
  Pkg.add("Conda")
  using Conda 

  # setting conda + pip interopability
  Conda.pip_interop(true)
  Conda.pip("install","git+https://github.com/minerllabs/minerl")

  pyimport("minerl")
end
```
Alternatively, just paste the code into the REPL.

This will install the `minerl` in a new `Conda` environment that will be created under `C:\Users\Timur\.julia\conda\3\x86_64`

</details>

<details open>
<summary>Linux</summary>
<br>
Well, you asked for it!
</details>
