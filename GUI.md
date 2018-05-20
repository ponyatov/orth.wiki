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
Construct wxPython application
```python
app = wx.App()
```
and start GUI event processing loop
```python
app.MainLoop()
```
Run,.. and nothing happens: to run GUI we need at least one active window (wxFrame):
```python
main = wx.Frame(None,title=str(sys.argv))
main.Show()
```
`wxFrame` constructor parameters:
* parent window `= None`
* window `title` set to list of command parameters which was used to run system
