We'll use wxPython to do simple GUI: editor and few windows let us view system state.
```python
import wx           # wxPython
import wx.stc       # editor extension
```
Also, we need a separate thread for the interpreter
```python
import threading
```
and the queue will be used by GUI to send commands to an interpreter
```python
import Queue
```
### wxPython application
Construct wxPython application
```python
app = wx.App()
```
and start GUI event processing loop
```python
app.MainLoop()
```
### main window
Run,.. and nothing happens: to run GUI we need at least one active window (wxFrame):
```python
main = wx.Frame(None,title=str(sys.argv))
main.Show()
```
`wxFrame` constructor parameters:
* parent window `= None`
* window `title` set to list of command parameters which was used to run system

![](https://github.com/ponyatov/orth/blob/master/doc/img/frame00.png)

### menu

Not so impressive, we need some more.

Add menu let as save script text, and toggle debugging windows:

```python
## main window menu
menubar = wx.MenuBar() ; main.SetMenuBar(menubar)

## file submenu
file = wx.Menu() ; menubar.Append(file,'&File')

## file/save
save = file.Append(wx.ID_SAVE,'&Save')

## file/quit
quit = file.Append(wx.ID_EXIT,'&Quit')

## debug submenu
debug = wx.Menu() ; menubar.Append(debug,'&Debug')

## debug/stack
stack = debug.Append(wx.ID_ANY,'&Stack\tF9',kind=wx.ITEM_CHECK)

## debug/words
words = debug.Append(wx.ID_ANY,'&Words\tF8',kind=wx.ITEM_CHECK)

## help submenu
help = wx.Menu() ; menubar.Append(help,'&Help')

## help/about
about = help.Append(wx.ID_ABOUT,'&About\tF1')
```

![](https://github.com/ponyatov/orth/blob/master/doc/img/file.png)
![](https://github.com/ponyatov/orth/blob/master/doc/img/debug.png)
![](https://github.com/ponyatov/orth/blob/master/doc/img/about.png)

The menu was defined, but we need to add actions will be activated by menu item selection:
```python
## file/quit
quit = file.Append(wx.ID_EXIT,'&Quit')
main.Bind(wx.EVT_MENU,lambda e:main.Close(),quit)
```
Here we bind menu event to the `main` window produced by `quit` menu item. We need only one method call to finish application, so we use lambda hint let us not to define callback function to process an event.

```python
## help/about
about = help.Append(wx.ID_ABOUT,'&About\tF1')
## about event callback
def onAbout(event):
    AboutFile = open('README.md')
    # we need only first 8 lines
    info = AboutFile.readlines()[:8]
    # functional hint to convert list to string
    info = reduce(lambda a,b:a+b,info)
    AboutFile.close()
    # display (modal) message box
    wx.MessageBox(info)
main.Bind(wx.EVT_MENU,onAbout,about)
```
![](https://github.com/ponyatov/orth/blob/master/doc/img/aboutmsg.png)

### editor via wx.stc: Styled Text Control (Scintilla)

For interaction with a system, we can use text editor pad with loaded scripts. wxPython does not yet support notepads you can see in interactive Mathematica-like systems, so we are limited only by a plain text editor. It is not a big problem -- plain text scripts are friendly with Git repository, and later we are going to move interaction from scripts to graph interface.
```python
editor = wx.stc.StyledTextCtrl(main)
```
On start we have the system to be ready for work, so some default script file must be loaded automatically:
```python
## load default editor script
def defaultScriptLoad(SrcFileName = sys.argv[0]+'.src'):
    main.SetTitle(SrcFileName)
    F = open(SrcFileName)
    editor.SetValue(F.read())
    F.close()
defaultScriptLoad()
```
![](https://github.com/ponyatov/orth/blob/master/doc/img/editor.png)
