For debugging purposes classical FORTH has words like:
* `.S` dump data stack (in OSTH we have `?` does the same)
```python
def q(): print D
W['?'] = q
```
* `WORDS` show vocabulary content (in OSTH we have `??` does both)
```python
def WORDS(): print W
W['WORDS'] = WORDS

def qq(): WORDS() ; q()
W['??'] = qq
```

In [[editor]] we need some visual tools for comfort work.
In menu we already added `Debug` section with two toggleable elements:

![](https://github.com/ponyatov/orth/blob/master/doc/img/debug.png)
