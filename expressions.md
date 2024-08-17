expressions in `kwed` represent mathematical objects. there are several basic kinds of expressions which can be composed to make more complicated ones.

# the type of types

`Type` is the *type of types*. in this version of `kwed`, `Type: Type`, which leads to [Girard's paradox](https://ncatlab.org/nlab/show/Burali-Forti's+paradox#GirardParadox). in future versions, `Type` will be stratified by indices.

# paths and variables

a single path constitutes an expression. if this path refers to an item accessible in the current module, it is called a *path expression*, and if it refers to a variable introduced in the current scope it is called a *variable expression*.

# function abstractions

the most basic form of functions in `kwed` is the *function abstraction*, which takes the form `[x: A] y`. syntactic sugar allows function abstractions to take multiple parameters, using the syntax `[x y: A, z: B] w`.

# function types

the type of a function is a *function type*, which takes the form `(x: A) → B x`. syntactic sugar allows function types to take multiple parameters, using the syntax `(x y: A, z: B) → C x y z`. non-dependent function types may be abbreviated to the forms `A → B` and `(A, A, B) → C`.

# function applications

function application is denoted by juxtaposition, as in most functional languages. that is, to apply `f` to `x` and `y`, write `f x y`.