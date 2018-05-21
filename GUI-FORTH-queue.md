To interact between [[GUI]] and [[FORTH]] parts we need method to **send selected text** from [[editor]] to [[INTERPRET]] function.

To do this we must 
* create thread-safe interfacing queue
* run FORTH in background and
* add sending code to [[editor]]
