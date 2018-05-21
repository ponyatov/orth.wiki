## editor via wx.stc Styled Text Editor (Scintilla)

To interact with the system we can use an interactive editor. It is not so powerful as Mathematica-like notebooks, but it is not a problem as plain text scripts much more friendly with Git repository, and later we are going to move fro scripts to graph interface.

```python
editor = wx.stc.StyledTextCtrl(main)
```
On start we want system to be ready for work, so we must load default script:
```python
def defaultScriptLoad(SrcFileName = sys.argv[0]+'.src'):
    main.SetTitle(SrcFileName)
    F = open(SrcFileName)
    editor.SetValue(F.read())
    F.close()
defaultScriptLoad()
```

We will use window title to store file name to visibly bind window and script name.

![](https://github.com/ponyatov/orth/blob/master/doc/img/editor.png)

As you see `\ comments` not properly aligned, but if you try to edit and save, you got nothing.
Here we need to expand editor menu to bind menu/hostkeys item to callback functions:
```python
## file/save
save = file.Append(wx.ID_SAVE,'&Save')
## file/save callback
def onSave(event):
    FileName = main.GetTitle()
    F = open(FileName,'w')
    F.write(editor.GetValue())
    F.close()
main.Bind(wx.EVT_MENU,onSave,save)
```
![](https://github.com/ponyatov/orth/blob/master/doc/img/save.png)

[[GUI/FORTH queue]]