In [[Debug]] we see a big problem: we need to reimplement the whole GUI to inherit window design from main window: menu, syntax highlight, text editor, and key bindings.

The right way to do it is implement special [[Editor|GUI Editor class]] class will act as a simple text editor, which we can inherit to display and edit _any textual information_ also from FORTH code.

```python
## GUI Editor class
class Editor(wx.Frame):
    ## define constructor paraameters to default values specific for out app
    def __init__(self,parent=None,title=sys.argv[0]):
        wx.Frame.__init__(self,parent,title=title)
        self.menu()
        self.editor()
        self.statusbar()

## main window
wnMain = Editor(title = sys.argv[0]+'.src') ; wnMain.Show()
```