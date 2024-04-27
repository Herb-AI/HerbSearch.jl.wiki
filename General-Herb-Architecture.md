## Introduction
Herb is a _program synthesis_ framework that gives users a great amount of flexibility. 

At its core, program synthesis is trying to search over a _space_ of programs in the attempt to find a program that satisfies a given specification. The specification is most often done as pairs of input/output examples. 

Here is a nice picture showing the synthesis process.
![image](https://github.com/Herb-AI/HerbSearch.jl/assets/35890341/bd2dcbaa-2596-4251-bb3a-098f51c81935)

As you can see from the picture above, there are a few parts that needed in the synthesis process. Namely:
1. Grammar
2. Examples
3. Iterator
4. Interpreter

Each part will be discussed in detail how it is implemented in Herb, and small code examples will be provided. After reading through this tutorial you should have a basic general understanding of how _Herb_ works and have an overview of important Herb modules (e.g `HerbSearch`, `HerbCore`, `HerbSpecification`, `HerbBenchmarks`, `HerbCore`, etc.)

# 1. Grammar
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


Looking at the code above, you might wonder what is the `RuleNode` thing actually doing and why does it print weird stuff in the terminal 
E.g.
```sh
Rulenode program: 1{3,10{7{2{3}8{2{4}2{5}}}6}} # <- what is this?
Program: begin
    x = 1
    customfunction(1 + 2 * 3, x)
```
The short answer to what a rulenode is that is provides the derivation tree (AST tree) of a program in the grammar. Each number represents the ruleindex used. But we are going to dive deeper into the topic of `RuleNode`s in the next section

## RuleNode
todo..


