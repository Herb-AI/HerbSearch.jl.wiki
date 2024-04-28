## Introduction
Herb is a _program synthesis_ framework that gives users a great amount of flexibility. 

At its core, program synthesis is trying to search over a _space_ of programs in the attempt to find a program that satisfies a given specification. The specification is most often done as pairs of input/output examples. 

Here is a nice picture showing the synthesis process.
![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/bd2dcbaa-2596-4251-bb3a-098f51c81935)

As you can see from the picture above, there are a few parts that needed in the synthesis process. Namely:
1. Grammar
2. Interpreter
3. Iterator
4. Examples



Each part will be discussed in detail how it is implemented in Herb, and small code examples will be provided. After reading through this tutorial you should have a basic general understanding of how _Herb_ works and have an overview of important Herb modules (e.g `HerbSearch`, `HerbCore`, `HerbSpecification`, `HerbBenchmarks`, `HerbCore`, etc.)

Feel free to not read the entire text and just read the code if you do not have enough time.

# 1. HerbGrammar
First of, let's start with how do we define grammars in Herb. Grammars provide a set of rules that are used when creating programs. One could have an arithmetic expression grammar that allows addition, subtraction, multiplication, etc. Another example could be a grammar that allows bit manipulation operations (e.g., shift left, shift right, etc.), string operations (e.g. concat, replace, findindex, etc.).

Ideally, it should be possible to define _any_ grammar in Herb.

One possible approach could be to let users write the grammar definition in a file `mygrammar` in a grammar format (e.g. BNF). For instance, for arithmetic expressions, a user would create a grammar as shown below. 
```
<expr> ::= <term> "+" <expr>
        |  <term>

<term> ::= <factor> "*" <term>
        |  <factor>

<factor> ::= "(" <expr> ")"
          |  <const>

<const> ::= integer
```
Of course, just having a static grammar in file is not too interesting. The user would like to create expressions from that grammar and evaluate them.
But wait a minute…, how can we know how the users want the program to be evaluated from the grammar? Well, in this case, we can _infer_ that he probably means to evaluate arithmetic expressions in the mathematical sense. 

Unfortunately, we can do this for any user defined grammar. 
In general, grammars only provide the rules to create valid programs, but they _do not_ say _how_ to evaluate those programs. What to do then :shrug: ?

Well, one option is to let the users define _both_ the grammar and the specification on how to _evaluate_ programs. The users will have a great amount of flexibility with this solution. However, they would have to do that for every new grammar that define. That will definitely be a tedious task. If you think a bit about it, this is just defining your own _programming language_. You would have both _the syntax_ of the language and the how to evaluate/interpret the syntax. Can't we do better :question:  

Well, it turns out that we are already programming in Julia. Can't we use the `Julia`'s parser and interpreter to _parse_ the grammar and _evaluate_ programs? If this were possible, we would definitely cut down the work of users since the parser and interpreter will be already be implemented by someone else (Julia's developers). 
This is essentially _piggybacking_ on the work of other people :) Programmers are known to be lazy, thus this solution seems to be a good fit.

## Defining grammars in Herb - intro
Julia supports _meta-programming,_ which allows us to invoke the Julia parser and Julia interpreter for our own needs. In our case, we want to use the `Julia`'s parser to _parse_ the grammar definition and use `Julia`'s interpreter to interpret the programs. The advantage of using this approach is that users can write the grammar definition inside the code. 

Let's look at a simple example.
```julia
using HerbGrammar # import @csgrammar

grammar_arithmetic = @csgrammar begin
    Number = Constant
    Constant = 1 | 2 | 3 # constant can be 1 or 2 or 3
    Number = x
    Number = Number + Number
    Number = Number - Number
    Number = Number * Number
end
```
Here, we define a grammar with 6 rules. 

However, if you type this the code above in the `Julia`'s REPL, you will notice something interesting. The given output has more rules :)
```jl
1: Number = Constant
2: Constant = 1
3: Constant = 2
4: Constant = 3
5: Number = x
6: Number = Number + Number
7: Number = Number - Number
8: Number = Number * Number
```
This is because the syntax `1 | 2 | 3` is a syntactic sugar for creating 3 independent rules. Thus, in fact, there are `8` rules created.
Each item on the left hand of the grammar side is `Symbol` and the items on the right-hand side are Julia expressions.

The grammar data structure uses rule indices to access rules. In Julia, array indices start from `1`!

Run the following examples and check that you can follow what the indices do.
```sh
julia> grammar_arithmetic.rules[1] # gives the RHS(expression) of the 1st rule
:Constant
julia> grammar_arithmetic.rules[6] # gives the RHS(expression) of the 6th rule
:(Number + Number)
julia> grammar_arithmetic.types[6] # gives the LHS (symbol) of the 6th rule 
:Number 
```

Of course, I am just scratching the surface here... To see all the fields that the Grammar provides from the REPL you can type `?` to enter _docs mode_ and type `ContextSensitiveGrammar` (there is no context free grammar because a context-sensitive grammar can also be context free)
```sh
help?> ContextSensitiveGrammar
... useful docs taken from the comments
```

Dealing with rule indices is sometimes a _low-level_ task and that is why there are a lot of helper functions made to make it easier to interact with the grammar. For a more comprehensive overview, check [this](https://herb-ai.github.io/Herb.jl/dev/tutorials/defining_grammars/) documentation page.

As you might have guessed, all the things related to grammars are in the [HerbGrammar](https://github.com/Herb-AI/HerbGrammar.jl) package.

## Defining complex grammars
All of this `Julia` metaprogramming things should allow for arbitrary complex grammars. Let's look at an example where we define while loops, conditionals and use user-defined functions in our programs.

The whole code is below
```jl
using HerbGrammar 
using HerbSearch # only used to sample random prorgams from the grammar

# define a custom function 
function customfunction(x,y)
    return x * x + y * y
end

complex_grammar = @csgrammar begin
    # the starting symbol (does not necessary have be at the top of the grammar)
    StartExpression = begin 
        x = Constant # intialize x to a constant
        Expression   # run expression with x
    end
    # Numeber definition
    Number = Constant
    Constant = 1 | 2 | 3
    Number = x
    Number = Number + Number
    Number = Number * Number

    # Expression definition
    Expression = Number 
    Expression = customfunction(Number, Number)
    Expression = println(Number) # use Julia's print function
    Condition = BoolExpression | (BoolExpression && Condition) | (BoolExpression || Condition)
    BoolExpression = (Number < Number) | (Number > Number) | (Number == Number)

    # if condition
    Expression = 
        if Condition 
            Expression
        end 
    # if then else
    Expression = 
        if Condition 
            Expression
        else 
            Expression
        end

    Expression = WhileLoop
    WhileLoop = while Condition 
                    Expression 
                end

end


# generate some random programs to see if they look good
using Random
Random.seed!(42)
for _ in 1:10
    rulenode_program = rand(RuleNode, complex_grammar, :StartExpression)
    # print program tree
    println("Rulenode program: ", rulenode_program)
    # convert prorgam tree to an expression
    expression_program = rulenode2expr(rulenode_program, complex_grammar)
    println("Program: ",  expression_program)
    # WARNING: some programs will loop forever and you may need to stop julia
    # println("Eval program: ", eval(expression)) 
end
```

The code is quite long and complex, but it shows that this way of defining grammars can be powerful. It is very **important** to note that everything on the right-hand side of the rule **must** be a valid Julia expression that can be parsed. This is the limitation that we are imposed when defining grammars like this. 

One example where one might encounter this limitation, is when trying to define boolean expressions as below.
```jl
g = @csgrammar begin 
    number = 1  
    boolexpr = number operator number 
    operator = < | > | ==
end
```
This might be a valid approach in a BNF grammar for instance, but it will not work in Julia. Why?

Julia can't parse the expression `number operator number`. Since we are using the Julia's parser to implement our grammars, we have to comply to the parsing rules Julia has. Usually there is always a work around that will allow you to do what you want.

For instance, this will work

```jl
g = @csgrammar begin 
    number = 1  
    boolexpr = number < number | number > number | number == number
end
```

You should also always check that the operator precedence that Julia uses matches your intent. You do not want to debug a grammar that does not work because Julia parses the expression on the right-hand side the way you do not want it to do. That's why it is good practice to add parenthesis `()` around your expressions when not sure about operator precedence.

What I usually do is to _sample_ from the grammar many expressions and check by looking at them to see if they are parsed properly.





<details>
<summary> Bonus question about grammars</summary>
<br>

Are you up for a challenge? Well, since you opened the dropdown I assume you are :wink: 

Below is an incorrect grammar defintion taken from some code written in Herb some time ago (it is stlightly simplified).

Try to find the spot the bug :lady_beetle:. Good luck :+1: 

You can check the hints below if you get stuck.
```jl
grammar_string = @cfgrammar begin
    Start = (state = Init; Sequence; Return)
    Init = initState(_arg_1)
    Return = getString(state)

    Sequence = Operation 
    Sequence = Operation; Sequence
    Operation = Transformation 
    Operation = ControlStatement

    Transformation = moveRight(state) | moveLeft(state) | makeUppercase(state) | makeLowercase(state) | drop(state)
    ControlStatement = (Condition ? Sequence : Sequence) | (while Condition; Sequence; end)

    Condition = atEnd(state) | notAtEnd(state) 
end
```

<details>
<summary>Hint 1</summary>
<br>
Try to paste the grammar definition in a Julia REPL. Do you notice anything unusual?
</details>


<details>
<summary>Hint 2</summary>
<br>
Look at this grammar rule `Sequence = Operation; Sequence` and try to find it in the outptut.
</details>


<details>
<summary>Solution</summary>
<br>
The expression `Operation; Sequence` is not parsed as we want by Julia. Checking the output we can see that there are two idential rules.

```jl
1: Start = begin
    state = Init
    Sequence
    Return
end
2: Init = initState(_arg_1)
3: Return = getString(state)
4: Sequence = Operation
5: Sequence = Operation  # is the same as the one on top
6: Operation = Transformation
// other rules
13: ControlStatement = if Condition
    Sequence
else
    Sequence
end
```

Adding paranthesis around `Operation; Sequence` fixes the issue. Thus,  `Sequence = (Operation; Sequence)` this is the correct way of writing the grammar. You can check by changing the grammar and looking at the output of the REPL.

Also if you ask julia to parse `Sequence; Operation` vs `(Sequence; Operation)` you will notice different results:
```sh
julia> Meta.parse("Operation; Sequence")
:($(Expr(:toplevel, :Operation, :Sequence))) # <- I have no idea what :toplevel means but it is not what we want most probably

julia> Meta.parse("(Operation; Sequence)")
quote                    # this output looks good. It has one operation followed by another operation.
    Operation
    #= none:1 =# 
    Sequence
end
```
`Meta.parse` is a function is Julia that allows you to see how a raw string is parsed as an expression. 

Meta-programming is hard in general. Hopefully you will be able to easily debug this kindof issues that you might encounter from now on.

</details>



</details>

## Summmary

We have seen how to define grammars in Herb by use of the `@csgrammar` macro. The general syntax for a rule is `RuleName -> some_julia_expr`.
The `RuleName` does not neccesarily need to start with a capital case, it can be any identifier like expression (e.g. `rule1`, `rule_with_underscore`, etc). However, it is nice to keep the convention that non-terminal rules start with capital rule (e.g. `Number`, `Start`) and terminal rules start with a lower case letter (e.g. `x`).

The `HerbGrammar` package also allows for the creation of _constraints_ that can be enforced in the grammar. I am not knowledgable enough to talk about them. I will leave to other contributors to better explain this concepts. 

# 2. HerbCore

Looking at the following code (taken from above where we sampled grammar rules) you might wonder what is the `RuleNode` thing actually doing?

```julia
for _ in 1:10
    rulenode_program = rand(RuleNode, complex_grammar, :StartExpression)
    # print program tree
    println("Rulenode program: ", rulenode_program)
    # convert prorgam tree to an expression
    expression_program = rulenode2expr(rulenode_program, complex_grammar)
    println("Program: ",  expression_program)
    # WARNING: some programs will loop forever and you may need to stop julia
    # println("Eval program: ", eval(expression)) 
end
```

> The short answer to what a rulenode is that is provides the derivation tree (AST tree) of a program in the grammar. The value at each node of the tree is given by the rule index that corresponds to the grammar.

This definition might be difficult to visualize,  that is why we are going to look at some simple examples of how this work.

## Arithmetic grammar example

We are going to return to our simple `arithmetic_grammar` that we have already seen before.

```jl
grammar_arithmetic = @csgrammar begin
    Number =  1 | 2 | 3 # constant can be 1 or 2 or 3
    Number = x
    Number = Number + Number
    Number = Number - Number
    Number = Number * Number
end
```

How would we represent the expression `1 + 2 * 3` that is taken from this grammar? 
We can visualize this expression as an AST Tree like so:
```
    +
  /  \ 
 1    *
     / \
    2   3
```
We can relate this tree to the derivation rules that the grammar has as shown below:
![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/b2331286-576f-426d-ae6d-d8ab9d7279c5)

On the left hand side you can see that grammar rules and their corresponding indices. On the right hand side you can see the corresponding expression tree where next to each node the rule index is shown.

Thus, a `RulNode` is just the derivation tree of a program from the grammar. We can now check the defintion of the `RuleNode` in Herb.
Again, using typing `?` in the REPL and then `RuleNode` will show us useful information.
```sh
help?> RuleNode
  RuleNode <: AbstractRuleNode

  A RuleNode represents a node in an expression tree. Each node corresponds to a certain rule in the AbstractGrammar. A RuleNode consists of:

    •  ind: The index of the rule in the AbstractGrammar which this node is representing.

    •  _val: Field for storing immediately evaluated values  <- you can diregard this field, it is not used that often

    •  children: The children of this node in the expression tree
// other text
```

The `RuleNode` is defined in `HerbCore` in the `rulenode.jl` [file](https://github.com/Herb-AI/HerbCore.jl/blob/master/src/rulenode.jl)
The definition is as follows:
```jl
mutable struct RuleNode <: AbstractRuleNode
    ind::Int # index in grammar
    _val::Any  #value of _() evals
    children::Vector{AbstractRuleNode}
end
``` 
Ignoring the `_val` field, this definition should make sense and be inline with what we have seen above.

## Manipulating rulenodes directly

One can convert a rulenode to a nice expression using the `rulenode2expr` function.
Let's create the rulenode for the expression `1 + 2 * 3` and print it.

```julia
julia> grammar_arithmetic = @csgrammar begin
           Number =  1 | 2 | 3 # constant can be 1 or 2 or 3
           Number = x
           Number = Number + Number
           Number = Number - Number
           Number = Number * Number
       end
1: Number = 1
2: Number = 2
3: Number = 3
4: Number = x
5: Number = Number + Number
6: Number = Number - Number
7: Number = Number * Number
julia> rulenode = RuleNode(5,
           [   RuleNode(1),
               RuleNode(7, [RuleNode(2), RuleNode(3)])
           ])  # create the rulenode with indices as shown in the image above
5{1,7{2,3}}
julia> rulenode2expr(rulenode,  grammar_arithmetic) # show the expression corresponding to the rulenode
:(1 + 2 * 3)  # nice it works
```

Since rulenodes are just trees, one can manipulate them as any other tree like datastructure. One can modify the the children or grammar index directly since the struct definition is _mutable_. However, it is important to keep in mind that rulenodes are very tightly defined to a grammar. A `RuleNode` without a grammar does not do much on it's own.

Let's try to directly change a rulenode
```julia
julia> rulenode.ind = 9 # set the root value to use the rule index 9 (But there is no rule index 9 in the grammar)
9
julia> rulenode2expr(rulenode,  grammar_arithmetic) # let's try to print the new rulenode 
ERROR: BoundsError: attempt to access 7-element Vector{Any} at index [9] # <- Ups error..
Stacktrace:
 [1] getindex
   @ ./essentials.jl:13 [inlined]
 [2] rulenode2expr(rulenode::RuleNode, grammar::ContextSensitiveGrammar)
   @ HerbGrammar ~/.julia/dev/HerbGrammar/src/rulenode_operators.jl:181
```
 As you can see, there is a _hidden dependency_ between rulenodes and grammars. The indices of the rulenode should correspond to valid grammar indices and the number of children for a rule should correspond to the number of children that rule has in the grammar.

## Useful rulenode functions
I will not cover all the available functions in HerbCore. You can check the full documentation [here](https://herb-ai.github.io/Herb.jl/dev/HerbCore/).
 - `depth(rulenode)`                                 - gets the depth of the tree of the rulenode
 - `Base.length(rulenode`) or just `length(rulenode) - gets the number of nodes in the rulenode
 - `rulenode2expr(rulenode,grammar`)                 - converts a rulenode to a grammar


# 3. Iterators 
Almost any programming language supports iterators. Julia supports the iterator pattern but in a bit of a different way because it `Julia` does have OOP. In `Java` there is an _interface_ `Iterator` that each class (e.g. Vector, List, Map, etc.) implements.

In Julia an iterator is a type that implements two methods:
- `Base.iterator(iterator::MyIterator)`
- `Base.iteartor(iteartor::MyIterator,state::MyIteratorState`)
Each of these functions might return `nothing` if the iterator is done iterating or it might return a tuple of the actual value that is being iterated (e.g. a number) and the state of the iterator. 
This definition might not make sense at first but I promise it will make sense when we look at how for loops are _actually_ implemented in Julia.

Consider a simple julia for loop:
```jl
for value in iterator
   println(value)
end
```

This is translated to:
```jl
# iterator is any type that can be iterated (list,dict,etc)
it = iterate(iterator) # same as Base.iterate(itearator)
while it !== nothing   # as long as the iterator is not done
    value, state = it      # get the value and the state
    # do something with the value of the iterator
    println(value) 
    it = iterate(iterator, state)  # runs the iterator with the new state
end 
```

What Julia is doing here is that it passes the iterator _state_ to subsequent `Base.iterate` calls after each for loop iteration. This pattern turns out to be very powerful because the search algorithms can be implemented using iterators. This is also memory efficient because we do not generate all programs at one but generate them one by one. 

Thus, the search algorithms (e.g BFS,DFS, etc.) just provide an order in which they _enumerate_ the search space. 

## Build own search algorithm
Let's try to create a new search algorithm in Herb from scratch. We will need three ingredients:
1. A new iterator type. Let's call it `NiceCustomIterator` for now.
2. A state that the iterator has for each iteration
3. Implement `Base.iterate(iter::NiceCustomIterator)` and implement `Base.iterate(iter::NiceCustomIterator, state)`

We are going to implement an iterator that is quite funny. It will be generate random programs for a given amount of time (e.g. 2 seconds) and then just enumerate programs using the BFS iterator for some other given time (e.g. 3 seconds). After that it will start generating random programs and the process will repeat. When using BFS the enumeration will _resume_ from the previous saved state of the BFS iterator. 

This is a dummy iterator with no real life applications and it is probably not usefull at all in general. But we will still try go implement it as an exercise

We will tackle each point one by one.

But before we start coding, let's creaste a new folder in `HerbSearch` and call it `ouriterator`. Inside that folder let's create a julia file `nicecustom_iterator.jl` where we are going to put our code. 

1. First, we need to think about what to store in the iterator. We need to store a grammar in order to sample random programs and we also need the two confugurable timeouts : one for running the random search and one for running the bfs iterator.
Our definition looks like this for now.

```jl
struct NiceCustomIterator
    grammar::AbstractGrammar
    timer_run_random::Float64
    timer_run_bfs::Float64
end
```

2. Secondly, we need to know the state of the iterator. We need to keep track of the both running timers to ensure that we switch from random to bfs and viceversa at the right time. A simple way to do this would be to store the `start_time_random` of the random iterator and then in the `iterate` function check if the current_time is bigger than the `starting time + timer_run_random`. We can do the same for bfs using a field `start_time_bfs`. It would also be helfpful to know which timer should we check (random or bfs). For that a boolean `is_running_random` can be used.

The definition we have so far looks like this:
```jl
struct NiceCustomIteratorState
    start_time_random::Float64
    start_time_bfs::Float64
    is_running_random::Bool # true if we are currently running random search. false if we run BFS
end
```

3. Now we need to implement `Base.iterate(iterator)`. This function does not take the state as a parameter because is only ran once. We need to return the new program and also new state.

To simplify things, we will make our algorithm always start randomly.
```jl
function Base.iterate(iterator::NiceCustomIterator) 
    random_program = rand(RuleNode, iterator.grammar)
    return random_program, nothing
end
```