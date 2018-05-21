To interact between [[GUI]] and [[FORTH]] parts we need method to **send selected text** from [[editor]] to [[INTERPRET]] function.

To do this we must 
* create thread-safe interfacing queue
```python
import threading    # we need a separate thread for the interpreter
import Queue        # and the queue to send commands from GUI

Q = Queue.Queue()
```
* run FORTH in background and
```python
## interpreter queue processing thread
class Interpreter(threading.Thread):
    def __init__(self):
        threading.Thread.__init__(self)
        self.stop = False
    def run(self):
        while not self.stop:
            try: INTERPRET(Q.get(timeout=1))
            except Queue.Empty: pass
            
interpreter = Interpreter() ; interpreter.start()

app.MainLoop()      # start GUI event processing loop

interpreter.stop = True     # raise stop flag
interpreter.join()          # wait until interpreter thread stops
```
* add sending code to [[editor]]
```python
## key press callback
def onKey(event):
    char = event.GetKeyCode()   # char code
    ctrl = event.CmdDown()      # Ctrl key
    shift = event.ShiftDown()   # Shift key
    if char == 13 and ( ctrl or shift ): # Ctrl-Enter
        Q.put(editor.GetSelectedText())  # push FORTH request
    else: event.Skip()
editor.Bind(wx.EVT_CHAR,onKey)
```

### [[syntax colorizer]]