# FORTH
## was selected as command language
### due to its simplicity in syntax and implementation

FORTH has a long history in this role from 1968, and it is indomitable as tiny CLI command shell:
* extra simple internals
* no syntax in fact (dumb lexer can be written in a few machine commands)
* require very small resources, can work in a few Kb of RAM and the same quantities of runtime code in ROM
* portability: you can rewrite working system from scratch in a weekend

To get the first feel, look into [Starting FORTH](http://www.forth.com/starting-forth/) by Leo Brodie. This is good intro book available online for free. Don't dive too deep, we'll use some non-standard dialect based on objects (it can resemble [Factor](https://en.wikipedia.org/wiki/Factor_(programming_language)) language). Just become friendly with [[concatenative programming]] using a stack and making simple definitions.

### appalling nonstandardity

ANS'Forth diy. Really, did you anytime see (not hear) about some software system written in Forth and still in use today? Standardization is good for efforts reuse, but it did not help Forth survive. And inside-outed IF was not engraved on stone tablets given as by the Godly Chuck. _The root idea of FORTH was simplicity+flexibility._ Chuck Moore itself jumped out into something alien-given like Color Forth...colorblinds were bewildered.

Dialects are bad for developers teams, it exfoliates community. Oops, are they exist, these teams?! Keep free if you can control it.

## [[FVM]]: oFORTH Virtual Machine

### [[interpreter]] and [[compiler]]
