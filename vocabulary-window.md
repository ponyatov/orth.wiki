Vocabulary dump window can be toggled from any [[Editor|GUI Editor class]] via menu or `F8` key.
```python
## vocabulary dump window
wnWords = Editor(wnMain,filename = sys.argv[0]+'.words')
```
```python
class Editor(wx.Frame):
    def initMenu(self):
        ## debug/words
        self.words = self.debug.Append(wx.ID_ANY,'&Words\tF8',kind=wx.ITEM_CHECK)
        self.Bind(wx.EVT_MENU,self.onWords,self.words)
```
```python
    ## toggle vocabulary window callback
    def onWords(self,event):
        if wnWords.IsShown():   wnWords.Hide()
        else:                   wnWords.Show()
```

[[Eclipse with ORTH]] screenshot

