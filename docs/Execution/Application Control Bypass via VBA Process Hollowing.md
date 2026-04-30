# Application Control Bypass via VBA Process Hollowing

VBA-RunPE is a VBA implementation of the process hollowing technique, allowing arbitrary executables to be run from the memory of Microsoft Word or Microsoft Excel.

Don't use this on your CyberCX managed host. Our SOC sees it, and while in a customer environment during a project they were all "hey this is cool please tell us more so we can write notes", you probably won't get the same reaction if you randomly start doing it in our environment.

If macros are not disabled, the payload can be put in a `.docm` or `.xlsm` file and run that way.

If macros are mostly disabled (e.g. a signed-macros-only policy), this can still be run if you have an interactive GUI session as follows:

- Run Word / Excel and open a new blank document.
- Press Alt-F11 to open the Visual Basic Editor.
- Double-click on the document/workbook node (not the Normal template!), either:
  - Project (Document1) → Microsoft Word Objects → ThisDocument
  - VBAProject (Book1) → Microsoft Excel Objects → ThisWorkbook
- Paste the contents of RunPE.vba from the repo below into the empty code window.
- Edit the strSrcFile variable near the end to point at your chosen PE. The target executable must match the bitness (32 or 64) of the Office installation.
- Press F5.

If VBA is disabled completely, this may not be possible.

![](38df8333a5e5a3af18ef0d048761ee0be6704ef5166df3c89a51234036da259b)

### References

Code: <https://github.com/itm4n/VBA-RunPE/tree/master>

Technical writeup: <https://itm4n.github.io/vba-runpe-part1/>, <https://itm4n.github.io/vba-runpe-part2/>

Cortex XDR detection reference: <https://www.paloaltonetworks.com/blog/security-operations/detecting-vba-process-hollowing-with-cortex-xdr/>