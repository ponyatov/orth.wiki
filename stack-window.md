Stack dump window can be toggled from any [[Editor|GUI Editor class]] via menu or `F9` key.
```python
## stack dump window
wnStack = Editor(wnMain,filename = sys.argv[0]+'.stack') ; wnStack.Show()
```
```python
class Editor(wx.Frame):
    def initMenu(self):
        ## debug/stack
        self.stack = self.debug.Append(wx.ID_ANY,'&Stack\tF9',kind=wx.ITEM_CHECK)
        self.Bind(wx.EVT_MENU,self.onStack,self.stack)
```
```python
    ## toggle stack window callback
    def onStack(self,event):
        if wnStack.IsShown():   wnStack.Hide()
        else:                   wnStack.Show()
```

[[Eclipse with ORTH]] sample screenshot
