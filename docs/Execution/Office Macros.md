# Office Macros

- [Overview](#OfficeMacros-Overview)
- [Language Support](#OfficeMacros-LanguageSupport)
- [Code Execution](#OfficeMacros-CodeExecution)
- [Convincing The Target To Enable Macros](#OfficeMacros-ConvincingTheTargetToEnableMacros)
  - [Red Team #1](#OfficeMacros-RedTeam#1)
  - [Trickbot](#OfficeMacros-Trickbot)
  - [Unknown #1](#OfficeMacros-Unknown#1)
  - [Unknown #2](#OfficeMacros-Unknown#2)
- [Tools](#OfficeMacros-Tools)
  - [Public Tools](#OfficeMacros-PublicTools)
  - [Internal Tools](#OfficeMacros-InternalTools)
- [Tips & Tricks](#OfficeMacros-Tips&Tricks)
- [Recommended Reading & Conference Presentations](#OfficeMacros-RecommendedReading&ConferencePresentations)

# Overview

Macros are executable code such as Visual Basic for Applications (VBA) that can be inserted into Office documents such as Word and Excel documents. Macros can be used to execute arbitrary code on a system which is useful for dropping an implant onto a target system during phishing.

# Language Support

Macros can be written in several different languages:

- Visual Basic for Applications (VBA) - A Visual Basic 6.0 derived language similar to the standard VBScript engine in the [Windows Script Host](/pages/viewpage.action?pageId=43614872).

  - [Microsoft - Office VBA Reference](https://docs.microsoft.com/en-us/office/vba/api/overview/)
- WordBASIC - A QuickBASIC derived language that is a precursor to VBA. WordBASIC is still supported in modern versions of Office.
- Excel 4.0 Macros (XLM) - An older Excel specific macro language still support by new versions of Excel on both Windows and MacOS
  - [Microsoft - Working with Excel 4.0 macros](https://support.office.com/en-us/article/working-with-excel-4-0-macros-ba8924d4-e157-4bb2-8d76-2c07ff02e0b8)
  - [Outflank - Old school: evil Excel 4.0 macros (XLM)](https://outflank.nl/blog/2018/10/06/old-school-evil-excel-4-0-macros-xlm/)
- AppleScript - Only supported by the MacOS version of Office.

VBA and Excel 4.0 Macros are both subject to [AMSI](/display/STA/AMSI) inspection.

# Code Execution

There are multiple ways you can use macros to bootstrap arbitrary code execution (or perform other manipulation of the target host) including:

- Calling external programs with the [Shell](https://docs.microsoft.com/en-gb/office/vba/Language/Reference/User-Interface-Help/shell-function) function
- Dropping files to disk that are executed later (e.g. autorun folders or DLL hijacks)
- Modifying system settings or registry keys directly from the macro (e.g. adding a PowerShell one liner to an autorun registry key)

Typically code to execute one of the above approaches is inserted into an event that guaranteed to be executed when user views a document such as:

- [Workbook.Open](https://docs.microsoft.com/en-us/office/vba/api/excel.workbook.open)
- [Workbook.BeforeClose](https://docs.microsoft.com/en-us/office/vba/api/excel.workbook.beforeclose)
- [Document.Open](https://docs.microsoft.com/en-us/office/vba/api/word.document.open)
- [Document.Close](https://docs.microsoft.com/en-us/office/vba/api/word.document.close(even))

However, the use of manual triggers such as requiring the user to press a button or click through a dialog box is also sometimes used in an attempt to evade malware sandboxes.

# Convincing The Target To Enable Macros

The main obstacle to using macros is that targets typically have to click through several security warnings to get the macro to run. Phishing with macros usually requires a pretext to be developed to convince the target to run macros. Some examples of how this can be achieved are shown below.

## Red Team #1

![](90f01776aa9e66ee70a7aea5e20cd8b39d08171ad8eb6cf63e7c8a701b614e26)

An Excel spreadsheet used during a Red Team Exercise that was successful against multiple targets. The phishing pretext impersonated their internal IT team sending an announcement about printer issues and included a "Printer Diagnostic Tool" for the targets to run.

## Trickbot

![](f9634f577d9f67a0255c7eb8d18a1394ce175aebeb70bd9f35eccee65bf498b7)

Attachment sent during December 2016 email campaigns by Trickbot that tries to convince users to enable macros. Note the use of \*.doc extension to avoid having to use \*.docm if saving in the newer version of Word.

## Unknown #1

![](e2992792ebf656d620f148f9a9468bd3467eb120582e75b29a6e0986d3852a7a)

## Unknown #2

![](1740f11d67c17008121cd73cdd1aa139d21816546f5f7fdaf97b382a9eb0eb6b)

Possibly from TrickBot/Dyre campaign.

# Tools

## Public Tools

- [Luckystrike](https://github.com/Shellntel/luckystrike/) ([Blog Post](https://www.shellintel.com/blog/2016/9/13/luckystrike-a-database-backed-evil-macro-generator))
- [Excel4-DCOM](https://github.com/outflanknl/Excel4-DCOM)
- [EXCELntDonut](https://github.com/FortyNorthSecurity/EXCELntDonut)

## Internal Tools

- EXILED FANTAIL can create Excel 4.0 macros that execute shellcode inside of Excel.
- EXPOSED TOUCAN can create VBA macros that perform authentication using Windows credentials to external HTTP URLs regardless of security settings
- RAMPANT ALBATROSS can create VBA macros that drop a provided file to a specified target location. Files are encoded as either base64 or hex strings and stored as text inside the macro.

# Tips & Tricks

- Older file formats such as DOC and XLS can contain macros and look less suspicious than newer macro enabled formats like DOCM and XLSM.

# Recommended Reading & Conference Presentations

- [Stan Hegt - The MS Office Magic Show](http://www.irongeek.com/i.php?page=videos/derbycon8/track-3-18-the-ms-office-magic-show-stan-hegt-pieter-ceelen)
- [Laughing Mantis - NextGen Office Malware](https://github.com/glinares/OfficeMalware/blob/master/Laughing_Mantis-NextGen-Office-Malware-Hushcon-2016.pptx)
- [Laughing Mantis - NextGen Office Malwarev2.0](https://github.com/glinares/OfficeMalware/blob/master/Next%20Gen%20Office%20Malware%20v2.0%20-%20Greg%20Linares%20%26%20Dagmar%20Knechtel%20-%20HushCon%20East%202017%20-%20Revised.pdf)
- [Outflank - Abusing the SYLK file format](https://outflank.nl/blog/2019/10/30/abusing-the-sylk-file-format/)
- [rvrsh3ll - Phishing for “Access”](https://medium.com/rvrsh3ll/phishing-for-access-554105b0901e)
- [Walmart Labs - Pesky Old-Style Macro Popups — Advanced Maldoc Techniques](https://medium.com/walmartlabs/pesky-old-style-macro-popups-advanced-maldoc-techniques-8868ed02d845)
- [FortyNorth Security - MalDoc Fu - Some Ideas for Malicious Document Delivery](https://fortynorthsecurity.com/blog/maldoc-fu-some-ideas-for-malicious-document-delivery/)