In [[Debug]] we see a big problem: we need to reimplement the whole GUI to inherit window design from the main window: menu, syntax highlight, text editor, and key bindings.

The right way to do it to implement special [[Editor|GUI Editor class]] class will act as a simple text editor, which we can inherit to display and edit _any textual information_ also from FORTH code.

```python
## GUI Editor class
class Editor(wx.Frame):
    ## define constructor parameters to default values specific for our app
    def __init__(self,parent=None,filename=sys.argv[0]+'.src'):
        self.filename = filename
        # use window title = file name to visually bind file/window
        wx.Frame.__init__(self,parent,title=self.filename)
        # init...

## main window
wnMain = Editor(filename = sys.argv[0]+'.src') ; wnMain.Show()
```

## menu

```python
    def __init__(self,parent=None,filename=sys.argv[0]+'.src'):
        self.initMenu()
    ## init menu
    def initMenu(self):
        ## window menu
        self.menubar = wx.MenuBar() ; self.SetMenuBar(self.menubar)
        
        ## file submenu
        self.file = wx.Menu() ; self.menubar.Append(self.file,'&File')
        ## file/save
        self.save = self.file.Append(wx.ID_SAVE,'&Save')
        ## file/quit
        self.quit = self.file.Append(wx.ID_EXIT,'&Quit')
        
        ## debug submenu
        self.debug = wx.Menu() ; self.menubar.Append(self.debug,'&Debug')
        ## debug/stack
        self.stack = self.debug.Append(wx.ID_ANY,'&Stack\tF9',kind=wx.ITEM_CHECK)
        ## debug/words
        self.words = self.debug.Append(wx.ID_ANY,'&Words\tF8',kind=wx.ITEM_CHECK)
        
        ## help submenu
        self.help = wx.Menu() ; self.menubar.Append(self.help,'&Help')
        ## help/about
        self.about = self.help.Append(wx.ID_ABOUT,'&About\tF1')
```

### about

```python
    def initMenu(self):
        ## help/about
        self.about = self.help.Append(wx.ID_ABOUT,'&About\tF1')
        self.Bind(wx.EVT_MENU,self.onAbout,self.about)
    ## about event callback
    def onAbout(event):
        AboutFile = open('README.md')
        # we need only first 8 lines
        info = AboutFile.readlines()[:8]
        # functional hint to convert list to string
        info = reduce(lambda a,b:a+b,info)
        AboutFile.close()
        # display (modal) message box
        wx.MessageBox(info,'About',wx.OK|wx.ICON_INFORMATION)
```
### statusbar
```python
    def __init__(self,parent=None,filename=sys.argv[0]+'.src'):
        self.initStatusBar()
    ## init statusbar
    def initStatusBar(self):
        self.statusbar = wx.StatusBar(self)
        self.SetStatusBar(self.statusbar)
```
## editor
```python
    def __init__(self,parent=None,filename=sys.argv[0]+'.src'):
        self.initEditor()
    def initEditor(self):
        ## script editor widget
        self.editor = wx.stc.StyledTextCtrl(self)
```
### save
```python
    def initMenu(self):
        ## file/save
        self.save = self.file.Append(wx.ID_SAVE,'&Save')
        self.Bind(wx.EVT_MENU,self.onSave,self.save)
    ## file/save callback
    def onSave(event):
        # use window title = file name to visually bind file/window
        FileName = main.GetTitle()
        F = open(FileName,'w') ; F.write(editor.GetValue()) ; F.close()
```
### colorizer
```python
    def initEditor(self):
        self.initColorizer()
    ## init colorizer styles & lexer
    def initColorizer(self):
        ## get monospace font from system
        self.font = wx.Font(14, wx.FONTFAMILY_MODERN,
            wx.FONTSTYLE_NORMAL, wx.FONTWEIGHT_BOLD)
        ## load default editor style
        self.editor.StyleSetSpec(wx.stc.STC_STYLE_DEFAULT,
            "face:%s,size:%d" % (
                self.font.GetFaceName(), self.font.GetPointSize()))

        # configure styles
        ## default style
        self.style_DEFAULT = wx.stc.STC_STYLE_DEFAULT
        self.editor.StyleSetSpec(self.style_DEFAULT,'fore:#000000')
        ## comment
        self.style_COMMENT = 1
        self.editor.StyleSetSpec(self.style_COMMENT,'fore:#0000FF,normal')
        ## number
        self.style_NUMBER = 2
        self.editor.StyleSetSpec(self.style_NUMBER,'fore:#008800')
        ## colon definition
        self.style_COMPILER = 3
        self.editor.StyleSetSpec(self.style_COMPILER,'fore:#FF0000,bold')
```
