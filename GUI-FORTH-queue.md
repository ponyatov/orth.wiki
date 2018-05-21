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
