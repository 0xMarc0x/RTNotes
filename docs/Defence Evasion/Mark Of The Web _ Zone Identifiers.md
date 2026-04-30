# Mark Of The Web / Zone Identifiers

- [Overview](#MarkOfTheWeb/ZoneIdentifiers-Overview)
- [File Formats Unaffected by MoTW](#MarkOfTheWeb/ZoneIdentifiers-FileFormatsUnaffectedbyMoTW)
- [Applications Unaffected By Zone Identifiers](#MarkOfTheWeb/ZoneIdentifiers-ApplicationsUnaffectedByZoneIdentifiers)
- [Internet Explorer / Edge - Downloaded HTML Files](#MarkOfTheWeb/ZoneIdentifiers-InternetExplorer/Edge-DownloadedHTMLFiles)
- [References](#MarkOfTheWeb/ZoneIdentifiers-References)

# Overview

Mark of the Web (MotW) or the Zone Identifier Alternate Data Stream (ADS) is a Windows security feature where additional metadata is stored with a file indicating where the file originated from.

Mark of the Web is commonly used to tag files as being downloaded from the Internet which instructs applications to treat the files differently when being opened. For example, Microsoft Office applications will typically open a file with the Mark of the Web in protected view.

# File Formats Unaffected by MoTW

- ISO
- VHD/VHDX

# Applications Unaffected By Zone Identifiers

- 7-Zip

# Internet Explorer / Edge - Downloaded HTML Files

By default, IE opens downloaded .html files with local file access and a file:// origin. The same-origin policy then prevents the page making AJAX calls to Internet sites. We can reverse this default by including a comment like this in a \*downloaded\* .html file:

<!-- saved from url=(0014)about:internet -->

The above comment will bypass same-origin policy and allow the .html file to make AJAX requests to any internet domain. The cost, however, is that scripts can no longer read local files, so we can't include payloads doing both in one file (easily?).

This alternative also allows access to a local intranet, where this is configured:

<!-- saved from url=(0016)<http://localhost> -->

# References

- [Outflank NL - Mark-of-the-Web from a red team’s perspective](https://outflank.nl/blog/2020/03/30/mark-of-the-web-from-a-red-teams-perspective/)
- [Didier Stevens - .ISO Files With Zone.Identifier](https://blog.didierstevens.com/2017/07/18/iso-files-with-zone-identifier/)
- <https://github.com/mgeeky/PackMyPayload>