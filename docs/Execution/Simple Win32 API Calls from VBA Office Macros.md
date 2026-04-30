# Simple Win32 API Calls from VBA Office Macros

The following was written to help CS2 test the Defender ASR "Win32 API calls from Office macro" rule, but it's a basic example of how to call Windows APIs from an Office macro.

To see it in action (on a VM, not your corp environment please):

- Create/open a Word document
- Press `Alt-F11` to open the Visual Basic editor
- Double-click on the `ThisDocument` node
- Paste the below
- Run the macro (either put the cursor within DodgyThings and click the Play button, or use Developer | Macros from the Word ribbon)

```
Private Declare PtrSafe Function GetSystemDirectoryA Lib "kernel32" (ByVal lpBuffer As String, ByVal nSize As Long) As Long
Private Declare PtrSafe Function GetTempPathA Lib "kernel32" (ByVal nBufferLength As Long, ByVal lpBuffer As String) As Long
Private Declare PtrSafe Function CopyFileA Lib "kernel32" (ByVal lpExistingFileName As String, ByVal lpNewFileName As String, bFailIfExists As Boolean) As Boolean
Private Declare PtrSafe Function DeleteFileA Lib "kernel32" (ByVal lpFileName As String) As Boolean
Private Declare PtrSafe Function ShellExecuteA Lib "shell32" (ByVal Hwnd As Long, ByVal lpOperation As String, ByVal lpFile As String, ByVal lpParameters As String, ByVal lpDirectory As String, ByVal nShowCmd As Long) As Long

Sub DodgyThings()
    Dim SysPath As String
    SysPath = Space(255)
    ret = GetSystemDirectoryA(SysPath, Len(SysPath))
    SysPath = Left(SysPath, ret)
    MsgBox "System32 path: " & SysPath
    
    Dim TempPath As String
    TempPath = Space(255)
    ret = GetTempPathA(Len(TempPath), TempPath)
    TempPath = Left(TempPath, ret)
    MsgBox "Temp path: " & TempPath
    
    OldCalcPath = SysPath & "\calc.exe"
    NewCalcPath = TempPath & "\ccxcalc.exe"
    
    MsgBox "Copying """ & OldCalcPath & """ to """ & NewCalcPath & """"
    ret = CopyFileA(OldCalcPath, NewCalcPath, False)
    
    MsgBox "Launching """ & NewCalcPath & """"
    ret = ShellExecuteA(0, "", NewCalcPath, "", "", 1)
    
    MsgBox "Deleting """ & NewCalcPath & """ (when you OK this message box)"
    ret = DeleteFileA(NewCalcPath)
End Sub
```