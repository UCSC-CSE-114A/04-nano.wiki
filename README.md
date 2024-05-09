# Assignment 4: A Nano Interpreter (180 points)

On the previous couple of assignments, you became comfortable with the concepts of *abstract syntax trees* and *environments*.  On this assignment, you will make heavy use of those concepts by implementing an interpreter for a small functional programming language called *Nano*.

The Nano language supports data types like integers, Booleans, and lists (and operations on all of them); `if`-expressions, and `let`-expressions. Most importantly, it supports *functions*, including recursive functions.  By implementing the Nano interpreter, you will become comfortable with the concpets of *scoping*, *binding*, and *closures*.

When you complete this assignment, you will be able to interpret Nano programs, such as the following:

```
let foldr f b xs = if xs == [] 
                       then b 
                       else let h = head xs in 
                            let t = tail xs in 
                              f h (foldr f b t) 
  in
    let add x y = x + y 
      in
        let l = [1, 2, 3, 4] in
          foldr add 0 l
```

This program defines a recursive `foldr` function in Nano (using an `if`-expression and various operations on lists), defines an `add` function in Nano, defines a list, and then calls `foldr` with `add`, `0`, and the list as arguments.  Your job will be to implement all the pieces that make the interpreter handle programs like this and produce a value (in this case, `10`).

Let's dive in!

## Environment and Setup

To complete this assignment, you will need the following tools installed. You can either install these on your own system, or use the [CSE 114A Dev Container](https://github.com/UCSC-CSE-114A/cs114a-devcontainer), which has everything you need preinstalled.

* Haskell's [Stack](https://docs.haskellstack.org/en/stable/) toolchain
    - The Stack website has specific instructions for each operating system (e.g. Windows, MacOS).
* The UCSC [autograder](https://github.com/edulinq/autograder-py) command-line interface
    - This can be installed using `python3 -m pip install autograder-py`.
    - You will need to have Python installed on your system to use the autograder client.

## Submission Instructions

**This assignment may be done either individually, or as a team of two.** When you accept the assignment on GitHub Classroom, you'll be asked to create a team or join an existing team.  If you want to work individually, just create a new team for yourself (and name your team however you like).  If you want to work together with another student, then decide which person will create the team, and then have the other person join the newly created team.  Both of you will need to accept the assignment on GitHub Classroom, but the first person will create the team and the second person will join the team.  The team will then work together in a single repository. **Do not join someone's team without getting their permission first!**

When you are ready to submit your solutions to the autograder, follow these instructions step-by-step:

1. You **must** create a file `INTEGRITY.md` at the top level of your assignment repository in which you give credit to all sources you used while working on the assignment. Thorough citation is the way to avoid running afoul of accusations of misconduct.
    - So that you have an idea of the level of detail that is expected, there is an [example `INTEGRITY.md` file](https://ucsc-cse-114a.github.io/spring24/static_files/INTEGRITY.example.md) that you can reference.
    - If you didn't reference any external sources, just say so in `INTEGRITY.md`.
    - **If you work as a team, then your team's `INTEGRITY.md` file should include the names of both teammates, and should explain how you collaborated on all the assignment problems.**
2. Commit your changes and push your Git repository. (You should be doing this regularly anyway!)
3. Submit your solutions using the autograder client:
    ```shell
    python3 -m autograder.cli.submission.submit \
        --user "YOUR UCSC EMAIL HERE" \
        --pass "YOUR AUTOGRADER PASSWORD HERE" \
        INTEGRITY.md \
        src/Language/Nano/Eval.hs
    ```
    This command will submit your code for evaluation and print out the autograding results.
    - **WARNING:** The "autograder password" is not the same as your UCSC Blue or Gold password! You should have received an email from the autograder system near the start of the academic term; that's the password you should be using.

If you worked on a team, then **each teammate still needs to individually submit the assignment to the autograder** and will individually receive a grade.

**Important:** If you choose to work as a team of two, **both teammates will still be expected to understand and explain all of the team's submitted code during code walks**. So you need to **work on all the problems collaboratively (e.g., Alice and Bob pair program on all problems), rather than splitting it up** (e.g., Alice does problem 1 alone, Bob does problem 2 alone, ...). As a result, working on a team may actually be *harder* than working alone (e.g., if your teammate isn't great at communication and collaboration). We recommend working alone *unless* you have already identified a teammate who you know well and are confident that you can communicate and collaborate well with.

You can submit as many times as you like before the deadline, and only the last submission will be counted.

The autograder client has several other commands that you might find useful.
* To see the results of your last submission, use `python3 -m autograder.cli.submission.peek` with the same `--user` and `--pass` parameters as above.
* To see the results of all of your previous submissions, use `python3 -m autograder.cli.submission.history` with the same `--user` and `--pass` parameters as above.

The [autograder client documentation](https://github.com/edulinq/autograder-py/blob/main/README.md#commands-for-students) has a fuller list of commands and their uses.

If you cannot get your implementation of a function to compile by the time you submit your solutions, leave the broken function defined as `error ...`, with your partial solution enclosed below as a comment. Since all of your solutions are are compiled together, a compile-time error with one solution would prevent **all** of them from being graded!


## Solving the Problems

In this assignment, you will edit the [src/Language/Nano/Eval.hs](../blob/main/src/Language/Nano/Eval.hs) file. This file contains a set of functions with bodies that simply throw an error (`error "TBD: "`); your mission is to complete those functions according to the problem descriptions below. You should only need to modify the parts of the files that say `error "TBD: ..."` with suitable Haskell implementations. However, you may define your own helper functions if it helps you; and if you're asked to fill in a function definition, such as:

```haskell
f xs = error "TBD: ..."
```

you are also allowed to split this definition into multiple equations, like so:

```haskell
f []     = ...
f (x:xs) = ...
```

All the problems require relatively little code ranging from 2 to 10 lines. If any function requires more than that, you can be sure that you need to rethink your solution.


## Checking your Solutions

As you complete each problem, you should run `stack test` to check for various possible issues with your solution. If any tests fail, you will not get full credit. Conversely, you should assume that the autograder may run some additional tests that are not included with the assignment; so having a clean `stack test` does not necessarily mean that your assignment will get full points. You should only trust the numbers reported by the autograder when you [submit your assignment](https://github.com/UCSC-CSE-114A/03-env/wiki/README/_edit#submission-instructions).

When you run `stack test`, the end of the output should include the lines

```
All N tests passed (...)
OVERALL SCORE = ... / ...
```

**or**

```
K out of N tests failed
OVERALL SCORE = ... / ...
```

**If your output does not have one of the above, your code will receive a zero.**

The other lines will give you a readout for each test. You are encouraged to try to understand the testing code, but you will not be graded on this.

You may also find it useful to use the Haskell interpreter, GHCi, to test your code by hand. To do this, run the `stack ghci` command, which should wait for further input on a `ghci> ` prompt. You can enter Haskell expressions at this prompt to evaluate them, including expressions that use functions defined in the assignment. The [`ghci` documentation](https://downloads.haskell.org/ghc/latest/docs/users_guide/ghci.html) has a fuller introduction to GHCi.


# Problem Descriptions

## Data Structures and Overview

In this assignment, you will build an interpreter
for a subset of Haskell called *Nano*. The following
data types (in `Types.hs`) are used to represent the
different elements of the language.

### Binary Operators

Nano uses the following **binary** operators encoded
within the interpreter as values of type `Binop`.

```haskell
data Binop
  = Plus
  | Minus
  | Mul
  | Div
  | Eq
  | Ne
  | Lt
  | Le
  | And
  | Or
  | Cons
```

### Expressions

All Nano programs correspond to **expressions**,
each of which will be represented within your
interpreter by Haskell values of type `Expr`:

```haskell
data Expr
  = EInt  Int
  | EBool Bool
  | ENil
  | EVar Id
  | EBin Binop Expr Expr
  | EIf  Expr Expr  Expr
  | ELet Id   Expr  Expr
  | EApp Expr Expr
  | ELam Id   Expr
  deriving (Eq)
```

where `Id` is just a type alias for `String` used to represent
variable names:

```haskell
type Id = String
```

The following lists some example Nano expressions,
and the corresponding values of type `Expr` used to represent
the expression inside your interpreter.

#### 1. `Let`-expressions

The `let`-expression

```haskell
let x = 3 in x + x    
```

is represented by

```haskell
ELet "x" (EInt 3)
  (EBin Plus (EVar "x") (EVar "x"))
```

#### 2. Anonymous function definitions

The function

```haskell
\x -> x + 1
```

is represented by

```haskell
ELam "x" (EBin Plus (EVar "x") (EInt 1))
```

#### 3. Function applications (also known as "function calls")

The function application

```haskell
f x                 
```

is represented by

```haskell
EApp (EVar "f") (EVar "x")
```

#### 4. (Recursive) named function definitions

The expression

```haskell
let f = \x -> f x in
  f 5     
```

is represented by

```haskell
ELet "f" (ELam "x" (EApp (EVar "f") (EVar "x")))
  (EApp (Var "f") (EInt 5))
```

### Values

We will represent Nano **values**, i.e., the results
of evaluation, using the following datatype:

```haskell
data Value
  = VInt  Int
  | VBool Bool
  | VClos Env Id Expr
  | VNil
  | VPair Value Value
  | VPrim (Value -> Value)
```

where an `Env` is simply a *dictionary* -- a list of pairs
of variable names and the values they are bound to:

```haskell
type Env = [(Id, Value)]
```

Intuitively, the Nano integer value `4` and Boolean value
`True` are represented respectively as `VInt 4` and `VBool True`.

- `VClos env "x" e` represents a function with argument `"x"`
   and body expression `e` that was defined in an environment
   `env`.

## Part 1: Nano Interpreter (Eval.hs)

In this part, you will implement an interpreter for Nano.

### Problem 1(a): 25 points

First consider the (restricted subsets of) types described below:

```haskell
data Binop = Plus | Minus | Mul

data Expr  = EInt Int     
           | EVar Id
           | EBin Binop Expr Expr

data Value = VInt Int
```

That is,

- An *expression* is either an `Int` constant,
  a variable, or a binary operator applied
  to two sub-expressions.

- A *value* is an integer, and an *environment*
  is a list of pairs of variable names and values.

Write a Haskell function

```haskell
lookupId :: Id -> Env -> Value
```

where `lookupId x env` returns the most recent
binding for the variable `x` (i.e. the first from the left)
in the list representing the environment.
If no such value is found, you should throw an error:

```haskell
throw (Error ("unbound variable: " ++ x))
```

When you are done you should get the following behavior:

```haskell
>>> lookupId "z1" env0
0

>>> lookupId "x" env0
1

>>> lookupId "y" env0
2

>>> lookupId "mickey" env0
*** Exception: Error {errMsg = "unbound variable: mickey"}
```

Next, use `lookupId` to write a function

```haskell
eval :: Env -> Expr -> Value
```

such that `eval env e` evaluates the Nano
expression `e` in the environment `env`
(i.e. uses `env` for the values of the
**free variables** in `e`), and throws
an `Error "unbound variable"` if the
expression contains a free variable
that is **not bound** in `env`.

Once you have implemented this functionality and
recompiled, you should get the following behavior:

```haskell
>>> eval env0 (EBin Minus (EBin Plus "x" "y") (EBin Plus "z" "z1"))
0

>>> eval env0 "p"
*** Exception: Error {errMsg = "unbound variable: p"}
```

### Problem 1(b): 25 points

Next, add support for the binary operators

```haskell
data Binop = ...
           | Eq | Ne | Lt | Le | And | Or
```

This will require using the new value type `Bool`

```haskell
data Value = ...
           | VBool Bool
```

* The operators `Eq` and `Ne` should work if both operands
  are `VInt` values, or if both operands are `VBool` values.  

* The operators `Lt` and `Le` are only defined for `VInt`
  values, and `&&` and `||` are only defined for `VBool`
  values.

* Other pairs of arguments are **invalid** and you should
  throw a suitable error.

```haskell
throw (Error "type error")
```

When you are done, you should see the following behavior:

```haskell
>>> eval []  (EBin Le (EInt 2) (EInt 3))
True

>>> eval []  (EBin Eq (EInt 2) (EInt 3))
False

>>> eval []  (EBin Lt (EInt 2) (EBool True))
*** Exception: Error {errMsg = "type error: binop"}
```

Also note that, so long as your error message is appropriate, you will receive
points. We will not be checking for an exact error message. However,
it should contain the substring 'type error:'.

Next, implement the evaluation of `EIf p t f` expressions.  

1. First, evaluate the `p`; if `p` does not evaluate to a
   `VBool` value, then your evaluator should
   `throw (Error "type error")`,

2. If `p` evaluates to the true value then the expression
   `t` should be evaluated and returned as the value of
   the entire `If` expression,

3. Instead, if `p` evaluates to the false value, then `f`
   should be evaluated and that result should be returned.

Once you have implemented this functionality,
you should get the following behavior:

```haskell
>>> let e1 = EIf (EBin Lt "z1" "x") (EBin Ne "y" "z") (EBool False)
>>> eval env0 e1
True

>>> let e2 = EIf (EBin Eq "z1" "x") (EBin Le "y" "z") (EBin Le "z" "y")
>>> eval env0 e2
False
```

### Problem 1(c): 25 points

Now consider the extended types as shown below, which include `let`-expressions which introduce local bindings.

```haskell
data Expr
  = ...
  | ELet Id   Expr  Expr
```

The expression `ELet x e1 e2` should be evaluated
as the Haskell expression `let x = e1 in e2`.

Once you have implemented this functionality and
recompiled, you should get the following behavior:

```haskell
>>> let e1 = EBin Plus "x" "y"
>>> let e2 = ELet "x" (EInt 1) (ELet "y" (EInt 2) e1)
>>> eval [] e2
3
```

### Problem 1(d): 25 points

Next, extend the evaluator so it includes the expressions
corresponding to function definitions and applications.

```haskell
data Expr
  = ...
  | ELam Id   Expr
  | EApp Expr Expr
```

In the above,

* `ELam x e` corresponds to the function defined `\x -> e`, and

* `EApp e1 e2` corresponds to the Haskell expression `e1 e2`
   (i.e. applying the argument `e2` to the function `e1`).

To evaluate functions, you will need to extend the set of
values yielded by your evaluator to include closures.

```haskell
data Value
  = ...
  | VClos Env Id Expr
```

For now, assume the functions *are not recursive*.

However, functions do have values represented by
the `VClos env x e` where

* `env` is the environment at the point where
   that function was declared,
* `x` is the formal parameter, and
* `e` the body expression of the function.  

Extend your implementation of `eval` by adding the
appropriate cases for the new type constructors.
Once you have implemented this functionality and
recompiled, you should get the following behavior:

```haskell
>>> eval [] (EApp (ELam "x" (EBin Plus "x" "x")) (EInt 3))
6

>>> let e3 = ELet "h" (ELam "y" (EBin Plus "x" "y")) (EApp "f" "h")
>>> let e2 = ELet "x" (EInt 100) e3
>>> let e1 = ELet "f" (ELam "g" (ELet "x" (EInt 0) (EApp "g" (EInt 2)))) e2
>>> eval [] e1
102
```

### Problem 1(e): 35 points

Make the above work for recursively defined functions.
Once you have implemented this functionality, you should
get the following behavior:

```haskell
-- >>> :{
-- eval [] (ELet "fac" (ELam "n" (EIf (EBin Eq "n" (EInt 0))
--                                  (EInt 1)
--                                  (EBin Mul "n" (EApp "fac" (EBin Minus "n" (EInt 1))))))
--             (EApp "fac" (EInt 10)))
-- :}
-- 3628800
```


### Problem 1(f) 45 points

Finally, extend your program to support operations on lists.

```haskell
data Binop = ...
           | Cons

data Expr = ...
          | ENil

data Value = ...
           | VNil
           | VPair Value Value
```

In addition to the changes to the data types, add support
for two functions `head` and `tail` which do what the
corresponding Haskell functions do. Once you have implemented
this functionality and recompiled, you should get the
following behavior

```haskell
>>> let el = EBin Cons (EInt 1) (EBin Cons (EInt 2) ENil)

>>> execExpr el
(1 : (2 : []))

>>> execExpr (EApp "head" el)
1

>>> execExpr (EApp "tail" el)
(2 : [])
```
The constructor `VPrim` will come in handy here.  
