We are going to use the [MineRL](https://minerl.readthedocs.io/en/latest/) library in Julia. 

The installation process will be as follows:
1. Make sure Java 8 SDK is installed on your laptop and it is in PATH. This is a requirement from the `minerl` package (probably because Minecraft runs Java :) )
2. Install julia [PyCall](https://github.com/JuliaPy/PyCall.jl) library to enable calling `python` functions from julia
3. Install `minerl`
4. Watch and enjoy how simple AI plays Minecraft 😄 

<details open>
<summary>Windows</summary>
<br>


## Install and Check Java SDK 8

### Install 

First of all, let's install Java SDK 8 (a very old version of java).
For some reason, Oracle forces you to create an account before downloading the SDK, thus I found some guys on github that have posted the final download link. You can see the full post [here](https://gist.github.com/wavezhang/ba8425f24a968ec9b2a8619d7c2d86a6?permalink_comment_id=4245139#gistcomment-4245139)

If you are running a 64bit version of Windows (which I think everyone does nowadays) you can download from here https://javadl.oracle.com/webapps/download/GetFile/1.8.0_341-b10/424b9da4b48848379167015dcc250d8d/windows-i586/jdk-8u341-windows-x64.exe. I downloaded the same .exe and it worked.

### Check install

You can check that the install worked by running `java -version` in a terminal. It should output `1.8.0` as a version.
![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/b328a355-d3aa-4f30-b378-02df5cc26720)

If it does output `1.8` then that is good. We are done for this step 🚀.
If it does show `1.8` it means that you already have java installed on your system with a newer version. We have to change the environmental variables such that 
If the output 
Most likely you already have java installed on your system with a newer version. You can check the installed java version by running `java -version` in cmd. 

## Install Julia

### Install
Visual Studio Code has a built in extension that downloads Julia. This can be found by clikcing on View -> Extensions -> typing "Julia" in the search field

Otherwise follow the instructions on https://julialang.org/downloads/
</details>

### Pycall
After Julia is installed, in the Julia REPL (in Powershell run: "julia") run: "] add PyCall" (CASE SENSITIVE) or alternatively run ' Pkg.add("PyCall") '
Note: ' ] ' in Julia enters you into package manager mode
Note: Make sure you are in " ...\.julia\dev" <- Dont know if this is required 


<details open>
<summary>Linux</summary>
<br>
Well, you asked for it!
</details>
