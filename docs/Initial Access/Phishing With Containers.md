# Phishing With Containers

- [Overview](#PhishingWithContainers-Overview)
- [Considerations](#PhishingWithContainers-Considerations)
- [ISO](#PhishingWithContainers-ISO)
  - [Windows 10](#PhishingWithContainers-Windows10)
- [ZIP](#PhishingWithContainers-ZIP)
  - [Considerations](#PhishingWithContainers-Considerations.1)
  - [Windows 10](#PhishingWithContainers-Windows10.1)
- [CAB](#PhishingWithContainers-CAB)
  - [Windows 10](#PhishingWithContainers-Windows10.2)
- [VHD / VHDX](#PhishingWithContainers-VHD/VHDX)
  - [References](#PhishingWithContainers-References)

# Overview

Containers are file formats such as compressed archives (e.g. ZIP files) that contain other files. Containers have several use cases when [phishing](/display/STA/Phishing+for+Initial+Access):

- Bypassing filtering of file extensions or mime types (e.g. an email filter may block DOCM files but allow a ZIP file containing an DOCM file to pass)
- Preventing analysis of files through use of either encrypted containers (e.g. password protected ZIP files with the password in the body of the email) or unusual container formats not supported by scanners

# Considerations

When using containers during phishing you should be wary that:

- The use of encrypted containers can trigger automatic quarantining or warning messages (e.g. some organisations automatically quarantine all encrypted ZIP files because they cannot be password protected)
- More exotic container formats require third party applications that may not be present on the target system (e.g. don't send a RAR file unless you know the target can open it)
- [Mark of the Web](/pages/viewpage.action?pageId=43614861) (MotW) and zone identifier handling differs between container formats and may or not apply to contained files
- Containers can also have metadata attributes that may be attributable

# ISO

An ISO file is an image of an optical disc like CDs and DVDs and can be created with various tools such as *mkisofs* on Linux:

```
mkisofs -joliet-long -o importantdocuments.iso ./payload/
```

## Windows 10

Windows 10 has built in support for the ISO format in Explorer where double clicking an ISO file will automatically mount it and display it like a folder. Importantly note that:

- Files inside the ISO **do not** have a [zone identifier](/pages/viewpage.action?pageId=43614861) applied them and they are **not** treated as downloaded files ([Example](https://blog.didierstevens.com/2017/07/18/iso-files-with-zone-identifier/))
- ISO files **do** get scanned by Microsoft SmartScreen for malicious content before being opened
- The default Explorer behaviour to hide file extensions applies (e.g. *important.docx.exe* will appear as *important.docx* by default)

These properties make ISO files an ideal container format for phishing Windows 10 targets. However earlier versions of Windows do not have any support for the ISO format by default.

![](3dc1f52512e12e30add552644fbca2140e3f1d6b87b1b806981bb6590f14df9f)

# ZIP

A ZIP file is a compressed archive that is widely supported by most operating systems. Because ZIP files are familiar to many non-technical people and used during normal business processes which means most organisations do not filter or block them. ZIP files can be useful during phishing to bypass naive defences such as file extension blocking or an inability to scan password protected ZIP files.

## Considerations

When using ZIP files during phishing be aware that:

- Most modern anti-virus scanners and email filters are able to scan files contained inside a ZIP file or identify a ZIP file that is password protected and cannot be scanned.
- Mature organisations usually handle encrypted ZIP attachments by either quarantining them or inserting a warning message into emails

## Windows 10

Windows 10 includes built-in handling for ZIP files through Explorer. Files inside a ZIP file will inherit the zone identifier of a downloaded ZIP file and be treated as downloaded files.

![](8d57e227b6173d420f25c29d23ec721555a0d514930b4924c54d6acdf1d406f6)

# CAB

Cabinet (CAB) files are a proprietary Microsoft archive format supported by Windows.

CAB files can be created using the built-in makecab.exe tool in Windows:

```
makecab.exe openthis.lnk documents.cab
```

## Windows 10

Windows 10 includes built-in handling for CAB files through Explorer similar to ZIP files. An important difference is that files cannot be directly opened and instead the user will be prompted to extract the file first. Any extracted files will inherit the zone identifier of a downloaded CAB and be treated as downloaded files.

![](81aa525705f8a640732c63eef9c14361698dde87746fcc511eada519ad7bfffd)

# VHD / VHDX

Virtualised Hard Disks (VHDs) are containers that once mounted appear like almost identical to physical hard disk. By default, double clicking a VHD in Windows will automatically open and mount the virtual disk. Similar to ISO files, files inside a VHD **do not** have a [zone identifier](/pages/viewpage.action?pageId=43614861) applied them. VHDs can be created using the Disk Management Control Panel Applet in Windows. Once a VHD has been created, you can initialise it, create a partition, and add files like a normal physical hard disk. You can then detach the VHD and use the the VHD file as a phishing payload.

The problem with VHDs as a phishing payload is that they cannot be mounted without **Local Administrator** privileges. This makes them unsuitable for phishing against most targets unless you know that a specific user has Local Administrator privileges.

## References

- [Will Dormann - The Dangers of VHD and VHDX Files](https://insights.sei.cmu.edu/cert/2019/09/the-dangers-of-vhd-and-vhdx-files.html)
- [Microsoft - Manage Virtual Hard Disks (VHD)](https://docs.microsoft.com/en-us/windows-server/storage/disk-management/manage-virtual-hard-disks)