## editor via wx.stc: Styled Text Control (Scintilla)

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

You see that `\ comments` alignment is not good, but if you edit and try to save. nothing happens.