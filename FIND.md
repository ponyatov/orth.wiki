`FIND ( token -- callable|value )` lookup definition in vocabulary

FIND implements very simple semiatomic vocabulary lookup (in case of single `dict{}`-placed vocabulary)

```python
## `FIND ( token -- callable|value )` lookup definition in vocabulary
def FIND(): return D.append(W[D.pop().value])
W['FIND'] = FIND 
```