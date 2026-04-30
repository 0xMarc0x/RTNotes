# Microsoft Office add-ins

Adversaries may abuse Microsoft Office add-ins to obtain persistence on a compromised system. Office add-ins can be used to add functionality to Office programs.

There are different types of add-ins that can be used by the various Office products; including Word/Excel add-in Libraries (WLL/XLL), VBA add-ins, Office Component Object Model (COM) add-ins, automation add-ins, VBA Editor (VBE), Visual Studio Tools for Office (VSTO) add-ins, and Outlook add-ins.

# MS Office Trusted Locations

Microsoft Office “Trusted Locations” can be abused for host [persistence](app://obsidian.md/persistence) as they allow DLL or Macros to execute despite the configured security settings (Ignores if macros or Add-ins have been blocked by GPO).  
This technique is often useful in VDI environments as it is common for the roaming profile to be copied across machines.

#### Excel StartUp

Excel have system and user specific “StartUp” locations. The user startup location can be written by any low-privileged user and instead of a WLL file they require a VBA-based Add-in.

Create a new Excel Document with a module containing the persistence mechanism.  
Save it as an “Excel Add-in” inside `%APPDATA%\Microsoft\Excel\XLSTART` and it will be launched every time the user opens MS Excel application.

![](cdc6dac42c4b0103036ae06bf9e41515e3a48824564145629dfea9c858ab27aa)