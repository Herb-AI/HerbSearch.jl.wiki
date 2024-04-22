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
Open a command prompt/terminal and run `julia`
You should see something similar to this
```sh
$ julia
               _
   _       _ _(_)_     |  Documentation: https://docs.julialang.org
  (_)     | (_) (_)    |
   _ _   _| |_  __ _   |  Type "?" for help, "]?" for Pkg help.
  | | | | | | |/ _` |  |
  | | |_| | | | (_| |  |  Version 1.10.2 (2024-03-01)
 _/ |\__'_|_|_|\__'_|  |  Official https://julialang.org/ release
|__/                   |

julia> 
```

As far as I know the latest stable release is `1.10`.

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
4. type `]` to enter the _"Package Mode"_ of julia. From here  we can install packages and things related to that. Your `REPL` should now change to show
```sh
(@v1.10) pkg> 
``` 
5. To see what can we do from here `?` is again helpful. Try to read through the output just to get an idea of what options are available.
6. type `dev HerbSearch` Since we want to clone a package for local development we will use the `dev` or `develop` command.
