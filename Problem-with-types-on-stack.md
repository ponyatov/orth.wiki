![](https://github.com/ponyatov/orth/blob/master/doc/img/INTERPRET.png)

As you can see here, we have PLY library tokens on stack, with **real objects wrapped in**. 
If we try to push only `token.value`, we will lose `token.type` information, and can't distinguish `"WORD"` [[String]] and `WORD` [[Symbol]]:
* [[String]] is a [[Primitive]] must be interepreted and compiled as itself
* [[Symbol]] _names something_, and must be searched in vocabulary to dereference it into another object

In case of [[editor|GUI Editor class]] we need
* unified type detection
* in source position information
* lexeme length in chars (for colorizing) or lexeme itself as it was written in source code (for precision error report)

Looking on code of [[INTERPRET]] and [[syntax colorizer]] we see that both need of [[Runtime Type Identification]].

Speaking about porting ORTH to C++ (with RTTI enabled) we have another problem with STL `std::stack` or `std::vector` containers: Python has heterogenous lists can hold any object types in a mix, _C++ has hardtyped containers_.
