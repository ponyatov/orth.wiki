Any programmers editor must have two minimal functions:
* syntax coloring
* language element completion

We can do syntax coloring 
* using lexer written with [PLY library](http://www.dabeaz.com/ply/ply.html), and 
```python
import ply.lex as lex

## colorizer token types
tokens = ['ANY','COMMENT','NUMBER','COMPILER']

## ignore spaces
t_ignore = ' \t\r\n'

## comment
t_COMMENT = r'[\#\\].*\n|\(.*\)'
## number
t_NUMBER = r'[\+\-]?[0-9]+(\.[0-9]*)?([eE][\+\-]?[0-9]+)?'
## word name or undefined
t_ANY = r'[a-zA-Z0-9_]+'
## compiler words
t_COMPILER = r'[\:\;]{1}'

## lexer error callback
def t_error(t): raise SyntaxError(t)

## FORTH coloring lexer
lexer = lex.lex()
```
* `wx.stc` styling.
