### `EXECUTE ( callable -- ...)` execute [[callable object]] from top of data stack

```python
## `EXECUTE ( callable -- ...)` execute callable object from top of stack
def EXECUTE(): D.pop()()
W['EXECUTE'] = EXECUTE
```