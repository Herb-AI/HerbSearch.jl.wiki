## 1. Install Julia

First of all, we need to install julia before we proceed.
Head over the julia downloads [page](https://julialang.org/downloads/) and follow the instructions.

### Linux & MacOS

Simply paste this into a terminal :)
```sh
curl -fsSL https://install.julialang.org | sh
```

### Windows

Put this command in Powershell.
```sh
winget install julia -s msstore
```

If `winget` is not installed install it by checking this link (https://phoenixnap.com/kb/install-winget)

### Check julia installation
Open a command prompt/terminal and run `julia`.

You should see something similar to this:

![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/f2c31c19-27ab-4426-be8f-457b4ed628e9)


As far as I know, the latest stable release is `1.10` and you will have that too.

### Julia REPL
What you see right now on the screen is called the Julia REPL (Read print evaluat. This is similar to `ghci` from haskell and similar to `node`'s REPLE too.

Let's try some simple things. Only type the part after `julia>` without the comment (the part after `#`)
```julia
julia> x = 2 # creates a variable called x with value 2
2            # prints the results 
julia> print("hello","julia")
hellojulia
julia> for x in 1:10        # for loop in julia
           println(x)     
       end                  # notice how we have to specify end here..
1
2
3
4
5
6
7
8
9
10

```
Now that `julia` hopefully works let's clone the repositories. To exit julia use `Ctrl+D` or simply type `exit()`.

Typing `?` opens a help menu for what can the `REPL` do.
```sh
help?> 
search:  ] [ = $ ; ( @ { " ) ? . } ⊽ ⊼ ⊻ ⊋ ⊊ ⊉ ⊈ ⊇ ⊆ ≥ ≤ ≢ ≡ ≠ ≉ ≈ ∪ ∩ ∜ ∛ √ ∘ ∌ ∋ ∉ ∈ ℯ π ÷ ~ | ^ \ > < : / - + * ' & % ! && if :: as

  Welcome to Julia 1.10.2. The full manual is available at

  https://docs.julialang.org

  as well as many great tutorials and learning resources:

  https://julialang.org/learning/

  For help on a specific function or macro, type ? followed by its name, e.g. ?cos, or ?@time, and press enter. Type ; to enter shell
  mode, ] to enter package mode.

  To exit the interactive session, type CTRL-D (press the control key together with the d key), or type exit(). <- Useful in case you forget how to exit :)
```

### 2. Clone and install projects

Usually, in Julia one would create a script file (something like `file.jl`) and write his code there. However, we will be working on packages that other people can use. Think about `pip` packages or `npm` packages. 

Thus, the setup will be a bit different from what you see in other programming languages.

1. First navigate to the home folder of your operating system. On Linux, this is just `cd ~`. On Windows open `cmd` and type `cd %userprofile%` (This will navigate to `C:/Users/your_username`). Alternatively, if using `PowerShell` simply type `cd ~`.
2. type `cd .julia` to navigate the folder where julia keeps the installation things
3. type `julia` to enter the JULIA REPL. From here we will be able to also install the repositories
4. type `]` to enter the _"Package Mode"_ of julia. From here, we can install packages and tasks related to dependency management. After typing `]` the `REPL` should now look like this

![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/63bfce83-fc93-49a0-a1c6-e00cfe42109f)

Notice that the ${\color{blue}blue}$ color on the left. This indicates that we are in the _"Package Mode"_ shell where we do not write code but run commands to manage dependencies or install packages.

5. To see what can we do from here, `?` is again helpful. Try to read through the output just to get an idea of what options are available.
6. type `dev HerbSearch` Since we want to clone a package for local development we will use the `dev` or `develop` command.
7. After a lot of packages are installed, you can run `st` (short for status) to see that `HerbSearch` was installed.

The output should look similar to this:

![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/100a1984-d462-45e4-a785-2fab58b94842)

