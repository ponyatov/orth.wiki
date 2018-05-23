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
### [[syntax colorizer]]

### [[stack window]]
### [[vocabulary window]]

### Quit
```python
class Editor(wx.Frame):
    def initMenu(self):
        self.quit = self.file.Append(wx.ID_EXIT,'&Quit')
        self.Bind(wx.EVT_MENU,self.onQuit,self.quit)
    def onQuit(self,event):
        wnStack.Close() ; wnWords.Close() ; wnMain.Close()
```

### manual GUI (debug windows) update

To allow debug window refresh we add special F12 `Update` command which will update GUI by hotkey.
In the full-functional system, this [[Update]] will be bound to object network refresh and [[Garbage collection]].
```python
class Editor(wx.Frame):
    def __init__(self,parent=None,filename=sys.argv[0]+'.src'):
        # ... 
        self.onUpdate(None) # must be last call
    def initMenu(self):
        ## debug/update
        self.update = self.debug.Append(wx.ID_REFRESH,'&Update\tF12')
        self.Bind(wx.EVT_MENU,self.onUpdate,self.update)
    ## run update process (debug windows only)
    def onUpdate(self,event):
        if (wnStack.editor.IsShown()):
            S = ''
            for i in D: S += '%s\n'%i
            wnStack.editor.SetValue(S)
        if (wnWords.editor.IsShown()):
            S = ''
            for j in W: S += '%s = %s\n'%(j,W[j])
            wnWords.editor.SetValue(S)
    ## toggle stack window callback
    def onStack(self,event):
        if wnStack.IsShown():   wnStack.Hide()
        else:                   wnStack.Show() ; self.onUpdate(event)
    ## toggle vocabulary window callback
    def onWords(self,event):
        if wnWords.IsShown():   wnWords.Hide()
        else:                   wnWords.Show() ; self.onUpdate(event)
```

### [[Eclipse with ORTH]] sample screenshot

### [[GUI Key bindings]]
