# Compiled HTML Help (CHM)

- [Overview](#CompiledHTMLHelp(CHM)-Overview)
- [Zone Identifier Mitigation](#CompiledHTMLHelp(CHM)-ZoneIdentifierMitigation)
- [Payload Creation](#CompiledHTMLHelp(CHM)-PayloadCreation)
  - [Public Tools](#CompiledHTMLHelp(CHM)-PublicTools)
- [References](#CompiledHTMLHelp(CHM)-References)

# Overview

Microsoft Compiled HTML Help (CHM) is a file format historically used for help documentation on Windows systems. A CHM is essentially proprietary archive format that contains various other files such as HTML files and images. CHM files can contain embedded [VBScript or JScript](/pages/viewpage.action?pageId=43614872) as well as some types of embedded objects such as shortcuts that run arbitrary commands when clicked. Historically this has meant that CHM files were a viable [phishing](/display/STA/Phishing+for+Initial+Access) payload and this technique was used extensively in wild by adversary groups.

# Zone Identifier Mitigation

Known techniques to execute content via CHM files have since been disabled when opening a CHM file from an Internet location. This mitigation is implemented by checking the zone identifier on the CHM file and will prevent execution of unsafe content in most cases (e.g. directly opening a downloaded CHM file, opening CHM in downloaded ZIP file etc). This makes the use of CHM files by themselves nonviable as a phishing payload in most cases.

In order to use CHM files as a viable phishing payload they must be combined with other techniques such as:

- Packaging the CHM file inside a [container](/display/STA/Phishing+With+Containers) that does not apply the zone identifier such as [ISO](/display/STA/Phishing+With+Containers).
- The use of social engineering to instruct the user on how to remove the zone identifier and *unblock* the CHM file.

# Payload Creation

## Public Tools

- [Microsoft - HTML Help Workshop and Documentation](https://www.microsoft.com/en-nz/download/details.aspx?id=21138)
- [Nishang - Out-CHM](https://raw.githubusercontent.com/samratashok/nishang/master/Client/Out-CHM.ps1)
- [Oddvar Moe - GenerateCHM](https://gist.githubusercontent.com/api0cradle/95ae3c7120f16255d94088bd8959f4b2/raw/fa25b85e85bbb64c5cf021adf92b125357086a6f/GenerateCHM_1.0.ps1)

# References

- [Rene Freingruber - Flying under the radar](https://itsecx.fhstp.ac.at/wp-content/uploads/2018/11/02_Rene_Freingruber_Flying_under_the_radar_freingruber_v1.00.pdf)
- [Proofpoint - Oops, they did it again: APT Targets Russia and Belarus with ZeroT and PlugX](https://www.proofpoint.com/us/threat-insight/post/APT-targets-russia-belarus-zerot-plugx)
- [hyp3rlinx - Microsoft Uncompiled HTML Help CHM File - XML External Entity Injection](http://hyp3rlinx.altervista.org/advisories/MICROSOFT-WINDOWS-HTML-HELP-UNCOMPILED-CHM-FILE-XML-EXTERNAL-ENTITY-INJECTION.txt)