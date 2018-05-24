# Interpreter

is a component let us
* pass commands to the system
* define new actions via existing ones

Don't mess interpreter and [[compiler]] as antipodes. By the fact, **all modern interpreter languages included compiler** as part of runtime system (into bytecode or machine code via JIT). And differentiate (script) language interpreter and [[bytecode interpreter]] if you will go to low-level implementation in C++ or via LLVM.

**Interpreter** in common is a component that **executes** some _process description data structure_ **by software** manner. This data structure can be a program written in high-level language down to machine code of real processor (as an example x86 code can be slow interpreted by software). But it can be another process description in form of a directed graph, data flow diagram, or other computation model specification.

### Interpreter loop

The idea of FORTH interpreter is very simple:
* it works in infty **interpreter loop**
  * selects groups of chars from [[source code stream]] delimited by spaces (including tabs and endlines),
  * treat given string as a word name, lookup it in [[vocabulary]] and
  * execute found object

```python
## interpreter
def INTERPRET(PAD=''):
```
[[PAD|INTERPRET]] parameter contains `string` with source code must be processed.

We will use single [[ORTH syntax parser]]. If you prefer more classical [[WORD]] lexer implementation, you can do it using [[DFA]] or handcode it with `string` or [[regexp]] operations.

```python
    lexer.input(PAD)    # feed source to lexer
```

[[Full source|INTERPRET]]

```python
def INTERPRET(PAD=''):
    lexer.input(PAD)        # feed source to lexer
    while True:             # infty interpreter loop
        if not WORD(): break# end of source
        FIND()              # lookup in vocabulary
        EXECUTE()           # execute found object
    wnMain.onUpdate(None)   # update GUI (stack, vocabulary,..)
W['INTERPRET'] = INTERPRET
```

### [[WORD]] `( -- wordname)`
### [[FIND]] `( string:wordname -- callable|value )`
### [[EXECUTE]] `( callable -- ...)`

![](https://github.com/ponyatov/orth/blob/master/doc/img/INTERPRET.png)
