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

This will install the `minerl` in a new `Conda` environment that will be created under `C:\Users\<your_username>\.julia\conda\3\x86_64`.

Create a new `minecraft_test.jl` code and put the following code.
```jl
using PyCall
pyimport("minerl")
gym = pyimport("gym")
env = gym.make("MineRLBasaltFindCave-v0")

function start_env()
  env.reset()
  printstyled("Environment created\n",color=:green)
end

function run()
  done = false
  while !done
    # Take a random action
    action = env.action_space.sample()
    action["ESC"] = 0
    action["inventory"] = 0
    obs, reward, done, _ = env.step(action)
    println("reward: $reward")
    sleep(0.2)
    env.render()
  end
  env.close()
end
```
After running it in the `REPL` you can call the `start_env()` function in the `REPL`.

This will however, crash with some error about `subprocess_call("...\julia.exe","-m", ...)`. The reason for this is that `Julia` is spawning a python process that is using the `sys.executable` function to access the python path. However, when Python is spawned by `Julia`, `sys.executable` points to `julia.exe` instead of `python.exe`.

To fix this, we have to change the code in the `process_watcher.py` to use the `python.exe` from the conda environment.
Open `C:\Users\<your_username>\.julia\conda\3\x86_64\lib\site-packages\minerl\utils\process_watcher.py` in VsCode.

On line `52` and replace `sys.executable` with `C:\\Users\\<your_username>\\.julia\\conda\\3\\x86_64\\python.exe`

as shown below: 
## Before change
![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/56ac03ea-a006-46f0-9d1c-085828f885f8)

## After change
![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/df310773-f26a-4fe4-86ac-b232b5029c1f)

After this change, save the `process_watcher.jl` file, restart the Julia REPL and kill the `Java` process that was spawned that is running in background (you might hear some nice minecraft music).

After running, it again, the `start_env()` function should work. If that works, you can call `run()` which will show you random minecraft moves :) Enjoy!





</details>

<details open>
<summary>Linux</summary>
<br>
Well, you asked for it!
</details>
