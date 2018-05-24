We will use single FORTH syntax parser shared between [[GUI]] and [[FORTH]] core:
* minimize code
* allow complex syntax extensions like infix math expressions with (parens) and operator priority
* learn powerful [[PLY library]] you can use widely for text data formats processing

[[PLY|PLY library]] allows to use only single lexer (for simple linear tasks) or pair of lex/yacc for parsing more complex syntax.

```python
import ply.lex  as lex
import ply.yacc as yacc
```

## lexer

Lexer is part of syntax parser processes [[source code stream]] char by char grouping them into [[token]]s.

As we use lexer also for [[editor colorizer|syntax colorizer]], we need to detect _and distinct_ this type of tokens:
* comment
* number
* compiler word
* operator
* any chars group to treat them as free word names
```python
## colorizer token types
tokens = ['COMMENT','NUMBER','COMPILER','OPERATOR','WORD']
```

`ply.lex` as original `[f]lex` uses [[regular expressions|regexp]] to define **lexer rules** for every type of token. With PLY every rule can be defined in two forms:
* string
* function (ordered rules with optional actions)

They differ with such property: _string-defined rules will be applied with an unpredictable order_. In many cases it is important: you will get strange lexer behavior like detecting number in comment body. We'll use here string rules only for code compactness: avoid this in real projects.

Another goodness of **function-defined lexer rules**: they **can do any actions on rule activation**. If you need some light command language (without function definitions), you can implement it right in lexer rules only. In this case you limited with FORTH-like syntax and must use stack for data transfer. Or you can expand parser with `yacc` and do actions in grammar rules in the same way.

### line counter (for error reporting and cursor jump in editor)

As an example of function-defined rule we must implement line counting:
```python
def t_newline(t):
    r'\n+'
    t.lexer.lineno += len(t.value)
```
* `def t_<token>(t):` function signature
* `t` parameter will be filled with PLY **token** object with a few usable fields see later
* [[regexp]] rule must be defined in _function docstring_
* `t.lexer` holds pointer to the whole lexer. _You can dynamically add user variables to lexer_ if you need to transfer data or hold some state between lexer rules (we'll use it for [[string parsing]]).
* `t.lexer.lineno` predefined field contains current line number. PLY does not count lines automatically, so we need to do it ourselves in this rule.
* `t.value` contains string was matched by the rule. In this case we'll get a `1+` number of end-of-lines, so in action we just need to increment line counter by a `value` length

### drop spaces

Many language syntaxes allow using any space and tab sequences to format source code (Python is not the case). FORTH also treat any space chars including CR and LF just as a delimiter. We can define the special rule to drop them out:
```python
t_ignore = ' \t\r'
```

### comments

Comments are an important thing not only for source code documenting, but also used to disable parts of source code. If you write some custom parser (for a batch run, without IDE support), you can drop comments the way you used for spaces, define special _ignore rule_:
```python
t_ignore_COMMENT = ...
```
But we can't do this because we must colorize comments in editor, so we need a rule that returns a token object with `token.lexpos` and `token.value` values we can use directly in Scintilla Styled Text widget to [[style begin and end of the comment|syntax colorizer]]. So we declare rule as function:
* **comment rule must be the first rule in lexer**
* it must do `return t`oken to [[syntax colorizer]] to mark non-ignoring rule
```python
## comment
def t_COMMENT(t):
    r'[\#\\].*\n|\(.*\)'
    return t
```
* `[\#\\]` part of line starts with `#` or `\` char (`\` backslash is comment mark in classical FORTH)
* `.\n` with any 0+ chars ended by LF end of line (Unix)
* `|` or
* `\(.*\)` 0+ chars in round braces

### `token.value` type and numbers

Before we continue with number hell, let's think about an implicit question. _What type should be `token.value` for numbers?_

For an IDE colorizer we need a length of the number in written form as it was entered in an editor.

For programming language it is more complex. Lexer by design implements _type detection for lexemes_. Number creation from its string representation requires a special method of conversion for every variant of number writing. If user input number char by char, you must analize given `string` and select conversion method depending on input format. And you must check correctness of number writing before converting. Both already done by lexer for us by the most convinient way with regexp usage.

The next step: conversion from string to number. It seems natural to do this directly in lexer rules, and return ready to use object in `token.value`.

To notify [[syntax colorizer]] we'll use **user variable in token** to return matched string length.
```python
def t_COMMENT(t):
    r'[\#\\].*\n|\(.*\)'
    t.length = len(t.value) ; return t
```

### numbers

[[OSTH language does not support numbers|no numbers]], but for demo we implement classical set of number types available in Python:
* integer (with hex and bin variants)
* floating point (dotted and exponential forms)

Expand lexer types replacing `NUMBER` by required type set:
```python
tokens = ['COMMENT',
          'NUMBER','INT','HEX','BIN',
          'COMPILER','OPERATOR','WORD']
```
First check for floating point number as it has most complex form:
```python
## floating point number
def t_NUMBER(t):
    r'[\+\-]?[0-9]*\.[0-9]+([eE][\+\-]?[0-9]+)?'
    t.length = len(t.value)
    t.value = float(t.value) ; return t
```
1. save matched text length in `token.length` for colorizer
1. convert to floating point `token.value`
1. return ready token

Hex/Bin integers frequently used in embedded:
```python
## hex number
def t_HEX(t):
    r'0x[0-9A-Fa-f]+'
    t.length = len(t.value)
    t.value = int(t.value[2:],0x10) ; return t
```
```python
## bin number
def t_BIN(t):
    r'0b[01]+'
    t.length = len(t.value)
    t.value = int(t.value[2:],0x02) ; return t
```
And finally glorious integer:
```python
def t_INT(t):
    r'[\+\-]?[0-9]+'
    t.length = len(t.value)
    t.value = int(t.value) ; return t
```

### compiler words

```python
def t_COMPILER(t):
    r'[\:\;]{1}'
    return t
```

### operator
```python
def t_OPERATOR(t):
    r'[\<\>\?\=]'
    return t
```

### all other variants will be treated as a word name

```python
def t_WORD(t):
    r'[a-zA-Z0-9_]+'
    return t
```

### error callback

Lexer will not built without error processing callback:
```python
def t_error(t): raise SyntaxError(t)
```

### finally build a single system-wide FORTH lexer
```python
## FORTH lexer
lexer = lex.lex()
```
