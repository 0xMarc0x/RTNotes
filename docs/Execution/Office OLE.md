# Office OLE

- [Overview](#OfficeOLE-Overview)
- [Access](#OfficeOLE-Access)
  - [OLE Payload Auto Focus](#OfficeOLE-OLEPayloadAutoFocus)
- [References](#OfficeOLE-References)

# Overview

Object linking and embedding (OLE) is a Microsoft technology that allows documents to be embedded or linked from other documents. Primarily OLE is used in Office applications for functionality such as embedding an Excel spreadsheet inside a Word document. OLE has historically been used used a phishing vector in Office documents by embedding executable files or scripts into documents and tricking users into opening them. This particular type of OLE objects embedded in Office are also referred to as Packager Shell Objects. However, up to date and patched versions of Office applications have mitigated OLE attack vectors making this a largely unusable technique against most targets. Examples of mitigation against common OLE payloads in Office are shown below:

![](24c21b59ee554d2682b971d8d3581377c513ba42d7155f96a5170e5f5bd7e919)![](3077da2ab503a91c420ea467d2c6df99b9b5f300b8b41357064512ff8d42534c)

# Access

Microsoft have implemented mitigation against OLE payloads in all Office applications except for Access. Presumably this decision was made due to legitimate requirements by customers to use OLE in Access documents. The consequence of this is that OLE payloads in Access documents are still feasible assuming the target has Access installed. While Access is installed by default your results with real world targets will vary as shown in the below example from MURKY WATERS:

![](fcb3212b9c0a5b72dc594e12431d9f2b0a6dc10aaad07a122598eb559fb572b6)

## OLE Payload Auto Focus

The effectiveness of OLE payloads in Access can be improved by auto-focusing the OLE object when the document is opened. This results in the target being prompted to open the OLE document immediately as they open the Access document as shown in the example below. Note that even though the yellow security bar and warning is displayed this doesn't prevent the target from opening the OLE object (i.e. the document is opened in Protected View but it doesn't matter).

![](64852d10d21720fdb3aed3a06d3d3ee2c3fb7f73e03a86d971b3879d9aa830a3)

An auto focusing OLE payload in Access can be created through the following steps:

- Create a new Access document and add a blank form

![](250ec4e0520a79f50fc4458597167ae9396042f8c6a966e5228ce1465167b0ce)

- Open the form in design view and copy and paste an OLE object (e.g. a LNK file)

![](d5a91594bfaf8bb7a1e82d3597461818dcd5b3ee05d6007456592a7fc11409b7)

- Right click the OLE object and open the properties. Change the following properties:

```
Enabled: Yes
Locked: No
Auto Activate: GetFocus
```

![](19e6ea0f853f36e60fd57bbbf91ebbdc503bd6b49bd1926fe85a772a21742b8d)

- Open File -> Options -> Current Database and set "Display Form" to the form contained the OLE object:

![](bb89a59361dc7b197c657ba6a39a4258dba9180fe59ad768e6815200d5d71af3)

- Save the document and reopen it to verify that the OLE object open prompt appears:

![](f696ddc0c8fa6e888c2a00154d04515e107ae777d68bf60837968f0280363f57)

# References

- [Cofense - PowerPoint and Custom Actions](https://cofense.com/powerpoint-and-custom-actions/)
- [enigma0x3 - Packager Shell Object being used as an infection vector](https://enigma0x3.net/2015/03/19/packager-shell-object-being-used-as-infection-vector/)
- [Securify - Click me if you can, Office social engineering with embedded object](https://securify.nl/blog/SFY20180801/click-me-if-you-can_-office-social-engineering-with-embedded-objects.html)
- [rvrsh3ll - Twitter post about Access OLE auto focus](https://twitter.com/424f424f/status/1090810524672188421)