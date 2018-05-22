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

```python
## stack dump window
wnstack = wx.Frame(main,title=sys.argv[0]+'.stack')
## toggle stack window callback
def onStack(event):
    if wnstack.IsShown():   wnstack.Hide()
    else:                   wnstack.Show()
## bind to debug/stack menu
main.Bind(wx.EVT_MENU,onStack,stack)
```
```python
## vocabulary dump window
wnwords = wx.Frame(main,title=sys.argv[0]+'.words')
## toggle vocabulary window callback
def onWords(event):
    if wnwords.IsShown():   wnwords.Hide()
    else:                   wnwords.Show()
## bind to debug/words menu
main.Bind(wx.EVT_MENU,onWords,words)
```

No we able to **toggle** debug windows via `F8`/`F9` but here we see big problem: we need to reimplement the whole GUI to inherit window design from main window: menu, syntax highlight, text editor, and key bindings. We'll do it in the
## [[GUI editor class]]
