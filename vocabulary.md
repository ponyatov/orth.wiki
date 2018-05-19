# Vocabulary 

works as an associative array: binds a `string:name` to piece of code or variable value
```python
# In Python it can be natively represented as a dictionary with string keys.
W = {}
```
To display vocabulary we define function can be considered as VM command, and bind name to this function into vocabulary:
```python
def WORDS(): print W
W['WORDS'] = WORDS
```
