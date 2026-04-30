# Excel XLL Add-ins

# Excel XLL Add-ins

- [Excel XLL Add-ins](#ExcelXLLAddins-ExcelXLLAdd-ins)
- [Overview](#ExcelXLLAddins-Overview)
- [Security Warnings](#ExcelXLLAddins-SecurityWarnings)
  - [Normal XLL](#ExcelXLLAddins-NormalXLL)
  - [Renamed XLL](#ExcelXLLAddins-RenamedXLL)
- [Considerations](#ExcelXLLAddins-Considerations)
- [Tips & Tricks](#ExcelXLLAddins-Tips&Tricks)
- [References](#ExcelXLLAddins-References)

# Overview

Excel has support for native code add-ins via the *XLL* format which is a normal DLL with Excel specific functions exported such as *xlAutoOpen*. XLL files are associated with Excel by default and will execute an included payload after a user clicks through a security warning. Alternatively XLL files can be executed via COM objects from scripting languages such as VBScript and JScript. This makes XLL files useful as a phishing payload against targets that use Excel. Additionally this technique can be used for lateral movement via DCOM against systems where Excel is installed.

# Security Warnings

## Normal XLL

When a user opens an XLL file they will be presented with a single security warning. The user must click the *Enable this add-in...* button before the payload is executed.

![](f6d762c540a6d16fe805ac9041ad4a6c871a3ee09ab934da6ab2a0245576c556)

## Renamed XLL

Excel has some content sniffing capability and is able to open various file types even if they have the wrong extension. It is possible to rename a file from *payload.xll* to *payload.xls* and Excel will still treat it as an Excel file. However, in this case Excel will display a second security warning indicating the file extension is not what was expected. The user must click the *Yes* button before the payload is executed.

![](e5b11a3cf7e29f56550889c1d8217f8581433ea7980a3aadcad105c26ec25e0c)

# Considerations

- The compiled XLL must match the architecture of Office/Excel on the target system. Historically the 32-bit version of Office was the default version that was installed but this has recently changed to the 64-bit version (at least for some versions of the Office installer).
- XLL files are native DLL files and consequently are more likely to be blocked my web browsers, mail filters or [proxies](/display/STA/Corporate+Proxies) than some other payload types.

# Tips & Tricks

One way to figure out if the target is using the 32-bit or 64-bit version of Office externally is via a tracking image in an email opened with Outlook. The user agent string will include *WOW64* if it is 32-bit:

```
Mozilla/5.0 (compatible; MSIE 10.0; Windows NT 10.0; WOW64; Trident/7.0; Microsoft Outlook 16.0.13628)
```

# References

- [Microsoft - Developing Excel XLLs](https://docs.microsoft.com/en-us/office/client-developer/excel/developing-excel-xlls)
- [Arno0x - shellcode\_multibyteXOR\_ExcelRegisterXLL.c](https://gist.github.com/Arno0x/f71a9db515ddea686ccdd77666bebbaa)
- [Ryan Hanson - DLL Execution via Excel.Application RegisterXLL() method](https://gist.github.com/ryhanson/227229866af52e2d963cf941af135a52)
- [vrsh3ll - Invoke-DCOM.ps1](https://github.com/rvrsh3ll/Misc-Powershell-Scripts/blob/master/Invoke-DCOM.ps1)
- [MWR Labs - Add-In Opportunities for Office Persistence](https://labs.mwrinfosecurity.com/blog/add-in-opportunities-for-office-persistence/)