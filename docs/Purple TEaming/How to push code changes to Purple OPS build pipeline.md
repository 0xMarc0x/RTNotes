# How to push code changes to Purple OPS build pipeline

# Table of Contents

- [Overview](#HowtopushcodechangestoPurpleOPSbuildpipeline-Overview)

# Overview

Note

There is no copy of the Purple OPS code base currently in the CyberCX GitHub Enterprise instance. There is only a copy of **[Twilight](/display/STA/Purple+Team%3A+Setting+up+Twilight)** to support the automated build pipeline.

First thing to know, we essentially have 2 Purple OPS code repositories but only 1 is used by the automated build pipeline when using the Microsoft Forms.

1. The public one: **<https://github.com/CyberCX-STA/PurpleOps>**
2. The Bitbucket one: **<https://bitbucket.cybercx.com.au/projects/PTPRIV/repos/purpleops-ccx/browse>**

Think of the public Github repository as production and the BitBucket one as pre-production, we stage our code changes there before we make them public for consumption.