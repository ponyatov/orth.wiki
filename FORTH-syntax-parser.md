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
* function (ordered rules)

They differ with such property: _string-defined rules will be applied with an unpredictable order_. In many cases it is important: you will get strange lexer behavior like detecting number in comment body. We'll use here string rules only for code compactness: avoid this in real projects.

