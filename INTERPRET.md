# `INTERPRET`

### Full internals description See [[Interpreter]].

[[FVM]] command implemented as function with one string parameter : `PAD=`[[source code stream]]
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
