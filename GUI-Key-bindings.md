* `Ctrl+Enter` send **selected** text to interpreter

```python
class Editor(wx.Frame):
    def initEditor(self):
        ## bind keys
        self.editor.Bind(wx.EVT_CHAR,self.onKey)
    ## key press callback
    def onKey(self,event):
        char = event.GetKeyCode()   # char code
        ctrl = event.CmdDown()      # Ctrl key
        shift = event.ShiftDown()   # Shift key
        if char == 13 and ( ctrl or shift ):    # Ctrl-Enter
            Q.put(self.editor.GetSelectedText())# push FORTH request
        else: event.Skip()
```
