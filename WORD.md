## `WORD ( -- token )` get next token from [[source code stream]]

WORD uses [[ORTH syntax parser]] returns fully qualified token/lexeme object, but not string as in classical FORTH.

```python
## get next token from source code stream
## @returns token or None on EOF
def WORD():
    D.append(lexer.token())
    return D[-1]
```
Function returns copy of lexed token or None to detect end of source code in [[INTERPRET]]