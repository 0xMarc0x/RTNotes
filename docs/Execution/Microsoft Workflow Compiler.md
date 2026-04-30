# Microsoft Workflow Compiler

- [Overview](#MicrosoftWorkflowCompiler-Overview)
- [Known Detection](#MicrosoftWorkflowCompiler-KnownDetection)
- [Basic Usage](#MicrosoftWorkflowCompiler-BasicUsage)
- [Lateral Movement](#MicrosoftWorkflowCompiler-LateralMovement)
- [Tips & Tricks](#MicrosoftWorkflowCompiler-Tips&Tricks)
- [Tools](#MicrosoftWorkflowCompiler-Tools)
  - [Internal Tools](#MicrosoftWorkflowCompiler-InternalTools)

# Overview

The Microsoft Workflow Compiler (*Microsoft.Workflow.Compiler.exe*) is a development tool present on modern versions of Windows similar to [MSBuild](/display/STA/MSBuild). The Workflow Compile takes an XML workflow file as input which can contain references to other files containing in-line code written in managed .NET languages (i.e. arbitrary C# code). This can be abused by an adversary to create a malicious XML workflow file that executes arbitrary code from a second file when Workflow Compiler runs. The primary use cases for this technique are to either perform initial shellcode staging on a system or lateral movement to another system. The use of Workflow Compiler may also be useful to circumvent poorly configured application whitelisting solutions that blindly trust Microsoft binaries.

This technique was discovered and extensively documented by Matt Graeber:

- [Arbitrary, Unsigned Code Execution Vector in Microsoft.Workflow.Compiler.exe](https://posts.specterops.io/arbitrary-unsigned-code-execution-vector-in-microsoft-workflow-compiler-exe-3d9294bc5efb)

# Known Detection

Generic usage of the Workflow Compiler technique is known to be detected the following anti-virus and [EDR](/pages/viewpage.action?pageId=43614308) software:

- Microsoft Defender

# Basic Usage

1. Create a malicious XML workflow file that executes your desired code from a secondary file.
2. Run Microsoft.Workflow.Compiler.exe payload.xml anyrandomfilename to execute the payload.

# Lateral Movement

Lateral movement with Workflow Compiler is identical to [MSBuild](/display/STA/MSBuild) except you are running *Microsoft.Workflow.Compiler.exe* instead and need to copy two files to the remote system instead of one.

# Tips & Tricks

- Make sure you clean up the workflow and payload files on the remote systems once you no longer need them (note that they aren't able to be deleted if *Microsoft.Workflow.Compiler.exe* is still running).
- The filename and extension of the workflow file can by anything you want.
- The filename of the secondary file containing the payload can also be anything you want (but must be correctly referenced in the XML workflow file)
- The second parameter for *Microsoft.Workflow.Compiler.exe* refers to an output file that will only be created if your workflow file fails to execute.
- You can evade detection looking for process creation of *Microsoft.Workflow.Compiler.exe* by creating a copy of *Microsoft.Workflow.Compiler.exe* to a different location and name before invoking it.

# Tools

## Internal Tools

- [CYNICAL OSPREY](https://bitbucket.cybercx.com.au/projects/STATOOLS/repos/cosmic-aviary/browse/CYNICALOSPREY) can create Workflow Compliler payloads which execute shellcode.