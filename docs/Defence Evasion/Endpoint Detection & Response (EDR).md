# Endpoint Detection & Response (EDR)

- [Overview](#EndpointDetection&Response(EDR)-Overview)
- [Product Specific Guidance](#EndpointDetection&Response(EDR)-ProductSpecificGuidance)
- [Generic Evasion Strategies](#EndpointDetection&Response(EDR)-GenericEvasionStrategies)
- [Generic Cobalt Strike Evasion Techniques](#EndpointDetection&Response(EDR)-GenericCobaltStrikeEvasionTechniques)
- [API Hook Evasion Techniques](#EndpointDetection&Response(EDR)-APIHookEvasionTechniques)
  - [Removing Hooks](#EndpointDetection&Response(EDR)-RemovingHooks)
    - [Public Tools](#EndpointDetection&Response(EDR)-PublicTools)
    - [Internal Tools](#EndpointDetection&Response(EDR)-InternalTools)
    - [References](#EndpointDetection&Response(EDR)-References)
  - [System Calls (SysCalls)](#EndpointDetection&Response(EDR)-SystemCalls(SysCalls))
    - [Public Tools](#EndpointDetection&Response(EDR)-PublicTools.1)
    - [References](#EndpointDetection&Response(EDR)-References.1)
  - [Avoiding Hooked Functions - Uncommon And Novel API Usage](#EndpointDetection&Response(EDR)-AvoidingHookedFunctions-UncommonAndNovelAPIUsage)
    - [References](#EndpointDetection&Response(EDR)-References.2)
  - [Abusing Signed Drivers](#EndpointDetection&Response(EDR)-AbusingSignedDrivers)
    - [References](#EndpointDetection&Response(EDR)-References.3)
  - [Preventing Hooking](#EndpointDetection&Response(EDR)-PreventingHooking)
    - [Binary Signature Policy (blockdlls)](#EndpointDetection&Response(EDR)-BinarySignaturePolicy(blockdlls))
      - [Public Tools](#EndpointDetection&Response(EDR)-PublicTools.2)
      - [Internal Tools](#EndpointDetection&Response(EDR)-InternalTools.1)
      - [References](#EndpointDetection&Response(EDR)-References.4)
    - [Arbitrary Code Guard (ProcessDynamicCodePolicy)](#EndpointDetection&Response(EDR)-ArbitraryCodeGuard(ProcessDynamicCodePolicy))
      - [Internal Tools](#EndpointDetection&Response(EDR)-InternalTools.2)
      - [References](#EndpointDetection&Response(EDR)-References.5)
    - [Attach Debugger](#EndpointDetection&Response(EDR)-AttachDebugger)
      - [Public Tools](#EndpointDetection&Response(EDR)-PublicTools.3)
      - [References](#EndpointDetection&Response(EDR)-References.6)

# Overview

Endpoint Detection and Response (EDR) refers to software located on an endpoint that is designed to help the Blue Team with detection, investigation and mitigation of suspicious activity. EDR software typically consists of an "agent" deployed on endpoints that monitors for indications of suspicious behaviour such as well known TTPs regularly used by attackers.

# Product Specific Guidance

Details of known capabilities and evasion techniques for specific products are linked to below. Also see [MITRE ATT&CK evaluations of EDR](https://attackevals.mitre.org/evaluations.html) products to get an overview of capabilities of specific products.

Distribution of product specific information about bypassing EDR is currently limited to those with with a legitimate need to know. If you don't have access to the following pages then contact someone in the Adversary Simulation Group to sort out permissions for you.

**EDR & anti-virus with EDR-like capabilities**

- [Bitdefender GravityZone](/pages/viewpage.action?pageId=43614711)
- [Carbon Black](/pages/viewpage.action?pageId=48758992)
- [CylancePROTECT](/pages/viewpage.action?pageId=43614737)
- [CrowdStrike Falcon](/pages/viewpage.action?pageId=43614785)
- [FireEye HX](/pages/viewpage.action?pageId=43614794)
- [Microsoft Defender](/pages/viewpage.action?pageId=43614799)
- [Microsoft Defender for Endpoint (formerly Microsoft Defender ATP)](/pages/viewpage.action?pageId=43614814)
- [Microsoft Sysmon](/pages/viewpage.action?pageId=43614767)
- [Palo Alto Traps](/pages/viewpage.action?pageId=43614773)
- [Trend Micro Apex One](/pages/viewpage.action?pageId=43614764)

**Complementary software often seen alongside EDR**

- [Microsoft Advanced Threat Analytics (ATA)](/pages/viewpage.action?pageId=43614810)
- [Microsoft Defender for Identity (formerly Microsoft Azure ATP)](/pages/viewpage.action?pageId=43614805)

# Generic Evasion Strategies

1. Get good
2. Use legitimate administrative tools instead of attacker tools to perform lateral movement and post-exploitation where possible
3. Don't use known bad techniques or default settings in any tool (e.g. publicly available malleable C2 profiles for Cobalt Strike)
4. Avoid spawning new processes to the extent possible. If you must spawn a new process then try to make it blend in.
5. Use process injection techniques sparingly and inject into believable processes (e.g. iexplore.exe accesses the Internet, notepad.exe does not).
6. Traditional advice for evading anti-virus is "Don't touch disk!" but when dealing with EDR it can be sometimes be preferable to touch disk if this avoids the use of a well-known TTP.
7. The host used for initial access is the most likely to be detected. Implement contingency plans to maintain access on other hosts using different C2 channels and persistence mechanisms.
8. Use PowerShell sparingly (if at all). Alternatives such as in-memory execution of .NET assemblies or shellcode is preferable (Unless the particular EDR product has bad PowerShell visibility, then you might use PowerShell all the time).
9. Disable [EDR Windows Services](/display/STA/Disabling+EDR+Windows+Services) before laterally moving to a host if necessary.
10. See 1.

# Generic Cobalt Strike Evasion Techniques

Avoid using any post-exploitation commands that rely on process spawning, process injection or PowerShell. Further information is available at:

- [Cobalt Strike Blog - OPSEC Considerations for Beacon Commands](https://blog.cobaltstrike.com/2017/06/23/opsec-considerations-for-beacon-commands/)
- [bluescreenofjeff - Opsec Aggressor Profiles](https://bluescreenofjeff.com/2018-01-23-cobalt-strike-opsec-profiles/)

Use the blockdlls command to prevent EDR DLLs from being loaded into spawned child processes.

# API Hook Evasion Techniques

Most EDR works via "hooking" various suspicious Win32 API functions (e.g. CreateRemoteThread) at a userland level and filtering any calls to these functions to determine if they are malicious. Typically this hooking works via:

1. Injecting a DLL into all spawned processes very early during process creation.
2. The injected DLL executes code to hook Win32 APIs by locating these functions in the memory of the process and rewriting these functions to point to proxy functions in the injected DLL.
3. Any calls to the hooked APIs will now be passed to the injected DLL for inspection before being passed on to the real functions.

There are several techniques that can be used to evade API hooks that are discussed below.

## Removing Hooks

EDR adds hooks to functions by locating these functions in memory and overwriting the function's code with it's own code. It is possible to use this same process to remove a hook by overwriting the EDR's version of a function with a clean copy of the function. For example, if EDR hooks a a function in ntdll.dll, you could load a clean copy of ntdll.dll from disk and then overwrite that function's code in memory with the clean version (thus removing the EDR hook).

There are also other methods to effectively remove hooks such as modifying the import address table (IAT) in hooked DLLs. The IAT is essentially a list of functions and pointers to where those functions are in memory that is used when code needs to call that specific function. For example, you could recreate a clean version of the NtQueueApcThread function in memory and then modify the IAT of ntdll.dll to point to your clean function rather than the hooked function.

### Public Tools

- [Jthuraisamy - TelemetrySourcerer](https://github.com/jthuraisamy/TelemetrySourcerer) can be used to enumerate and remove kernel and userland hooks as well as ETW sessions.
- [FireWalker](https://github.com/mdsecactivebreach/firewalker) can be used to remove userland hooks.
- [ScareCrow](https://github.com/optiv/ScareCrow)
- [SharpUnhooker](https://github.com/GetRektBoy724/SharpUnhooker)

### Internal Tools

- BLIND KESTREL is an adaptation of [SharpUnhooker](https://github.com/GetRektBoy724/SharpUnhooker)
- DAZED FALCON can be used to remove user land hooks (in some cases).

### References

- [Spotless - Bypassing Cylance and other AVs/EDRs by Unhooking Windows APIs](https://ired.team/offensive-security/defense-evasion/bypassing-cylance-and-other-avs-edrs-by-unhooking-windows-apis)
- [Spotless - Full DLL Unhooking with C++](https://ired.team/offensive-security/defense-evasion/how-to-unhook-a-dll-using-c++)
- [Soloman Sklash - PE Parsing and Defeating AV/EDR API Hooks in C++](https://www.solomonsklash.io/pe-parsing-defeating-hooking.html)
- [dtm - Userland API Monitoring and Code Injection Detection](https://0x00sec.org/t/userland-api-monitoring-and-code-injection-detection/5565)
- [dtm - Defeating Userland Hooks (ft. Bitdefender)](https://0x00sec.org/t/defeating-userland-hooks-ft-bitdefender/12496)
- [Kuba Gretzky - Defeating Antivirus Real-time Protection From The Inside](https://breakdev.org/defeating-antivirus-real-time-protection-from-the-inside/)
- [Hoang Bui - Bypass EDR’s memory protection, introduction to hooking](https://medium.com/@fsx30/bypass-edrs-memory-protection-introduction-to-hooking-2efb21acffd6)
- [Threat Vector - Universal Unhooking: Blinding Security Software](https://threatvector.cylance.com/en_us/home/universal-unhooking-blinding-security-software.html)
- [Christopher Vella - Recent EDR & AV Observations](https://christopher-vella.com/2019/09/06/recent-edr-av-observations/)
- [CrikeyCon 2019 - Christopher Vella - Reversing & bypassing EDRs](https://www.youtube.com/watch?v=85H4RvPGIX4)
- [Jérémie Laval - Diverting functions in Windows with IAT patching](https://blog.neteril.org/blog/2016/12/23/diverting-functions-windows-iat-patching/)
- [Matteo Malvica - Silencing the EDR. How to disable process, threads and image-loading detection callbacks](https://www.matteomalvica.com/blog/2020/07/15/silencing-the-edr/)
- [bs - Removing Kernel Callbacks Using Signed Drivers](https://br-sn.github.io/Removing-Kernel-Callbacks-Using-Signed-Drivers/)
- [MDSec - FireWalker: A New Approach to Generically Bypass User-Space EDR Hooking](https://www.mdsec.co.uk/2020/08/firewalker-a-new-approach-to-generically-bypass-user-space-edr-hooking/)
- [Cobalt Strike Blog - Pushing back on userland hooks with Cobalt Strike](https://blog.cobaltstrike.com/2021/01/13/pushing-back-on-userland-hooks-with-cobalt-strike/)

## System Calls (SysCalls)

The lowest level userland APIs in Windows reside in ntdll.dll and are commonly hooked by EDR. Functions in high-level APIs (such as in kernel32.dll) are generally just friendlier interfaces for lower level functions in ntdll.dll. The functions in ntdll.dll make system calls (syscalls) to kernel level functions which are not directly exposed to applications. It is possible to emulate this syscall behaviour directly from a userland process and evade calling any potentially hooked functions in ntdll.dll directly.

### Public Tools

- [SysWhispers](https://github.com/jthuraisamy/SysWhispers)
- [SharpCall](https://github.com/jhalon/SharpCall)

### References

- [Outflank NL - Red Team Tactics: Combining Direct System Calls and sRDI to bypass AV/EDR](https://outflank.nl/blog/2019/06/19/red-team-tactics-combining-direct-system-calls-and-srdi-to-bypass-av-edr/)
- [Jack Halon - Red Team Tactics: Utilizing Syscalls in C# - Prerequisite Knowledge](https://jhalon.github.io/utilizing-syscalls-in-csharp-1/)
- [Jack Halon - Red Team Tactics: Utilizing Syscalls in C# - Writing The Code](https://jhalon.github.io/utilizing-syscalls-in-csharp-2/)
- [Spotless - Calling Syscalls Directly from Visual Studio to Bypass AVs/EDRs](https://ired.team/offensive-security/defense-evasion/using-syscalls-directly-from-visual-studio-to-bypass-avs-edrs)
- [Hoang Bui - Bypass EDR’s memory protection, introduction to hooking](https://medium.com/@fsx30/bypass-edrs-memory-protection-introduction-to-hooking-2efb21acffd6)
- [Cyberbit - Malware Mitigation when Direct System Calls are Used](https://www.cyberbit.com/blog/endpoint-security/malware-mitigation-when-direct-system-calls-are-used/)
- [j00ru - Windows System Call Tables](https://github.com/j00ru/windows-syscalls)
- [Specter Ops - Adventures In Dynamic Evasion](https://posts.specterops.io/adventures-in-dynamic-evasion-1fe0bac57aa)

## Avoiding Hooked Functions - Uncommon And Novel API Usage

EDR is not capable of hooking all functions for performance reasons so only hooks a small number of well-known functions that are commonly abused. If you can identify a novel and unique way to achieve your goals without using these commonly abused functions then you can evade detection as your uncommon API calls won't be hooked.

### References

- [Deep Instinct - Inject Me x64 Injection-less Code Injection](https://www.deepinstinct.com/2019/07/24/inject-me-x64-injection-less-code-injection/) (ReadProcessMemory instead of WriteProcessMemory)
- [NINA: x64 Process Injection](https://undev.ninja/nina-x64-process-injection/) (ReadProcessMemory instead of WriteProcessMemory)
- [antonioCoco - Mapping-Injection](https://github.com/antonioCoco/Mapping-Injection) (MapViewOfFile2 instead of MapViewOfFile)
- [TheXC3LL - GetEnvironmentVariable as an alternative to WriteProcessMemory in process injections](https://x-c3ll.github.io/posts/GetEnvironmentVariable-Process-Injection/)
- [Christopher Vella - Recent EDR & AV Observations](https://christopher-vella.com/2019/09/06/recent-edr-av-observations/)
- [CrikeyCon 2019 - Christopher Vella - Reversing & bypassing EDRs](https://www.youtube.com/watch?v=85H4RvPGIX4)
- [Spotless - AddressOfEntryPoint Code Injection without VirtualAllocEx RWX](https://ired.team/offensive-security/code-injection-process-injection/addressofentrypoint-code-injection-without-virtualallocex-rwx)
- [TrustedSec - Avoiding Get-InjectedThread For Internal Thread Creation](https://www.trustedsec.com/blog/avoiding-get-injectedthread-for-internal-thread-creation/)
- [Modexp - Windows Process Injection: Command Line and Environment Variables](https://modexp.wordpress.com/2020/07/31/wpi-cmdline-envar/)

## Abusing Signed Drivers

EDR hooks are typically implemented at the userland level and do not apply to drivers that operate at the kernel level. It is possible to abuse drivers with known vulnerabilities to perform actions for you instead of calling APIs directly.

### References

- [Ori Damari - Abusing Signed Windows Drivers](https://repnz.github.io/posts/abusing-signed-drivers/)
- [Matteo Malvica - Silencing the EDR. How to disable process, threads and image-loading detection callbacks](https://www.matteomalvica.com/blog/2020/07/15/silencing-the-edr/)
- [bs - Removing Kernel Callbacks Using Signed Drivers](https://br-sn.github.io/Removing-Kernel-Callbacks-Using-Signed-Drivers/)

## Preventing Hooking

In some cases it is possible to completely prevent an EDR's DLL from being loaded into a spawned process. If you can prevent the EDR DLL from being loaded then you can prevent any functions from being hooked. Typically this performed by finding a primitive in the vulnerable driver that can be used to read/write memory or to load an unsigned driver (containing malicious) code.

### Binary Signature Policy (blockdlls)

A binary signature policy can be applied to a process when it is created that prevents any non-Microsoft DLLs from being injected the process. This means that unless an EDR's DLL is signed by Microsoft it will not be able to be loaded into the spawned process. Notably, the DLL injected by [CrowdStrike Falcon](/pages/viewpage.action?pageId=43614785) is signed by Microsoft and cannot be prevented from loading via this technique.

#### Public Tools

- Cobalt Strike - The blockdlls command will implement this technique for any spawned child processes.

#### Internal Tools

- CYNICAL OSPREY
- ELUSIVE STORK

#### References

- [Microsoft - SetProcessMitigationPolicy function](https://docs.microsoft.com/en-us/windows/win32/api/processthreadsapi/nf-processthreadsapi-setprocessmitigationpolicy)
- [Microsoft - PROCESS\_MITIGATION\_BINARY\_SIGNATURE\_POLICY structure](https://docs.microsoft.com/en-us/windows/win32/api/winnt/ns-winnt-process_mitigation_binary_signature_policy)
- [Spotless - Preventing 3rd Party DLLs from Injecting into your Malware](https://ired.team/offensive-security/defense-evasion/preventing-3rd-party-dlls-from-injecting-into-your-processes)
- [XPN - Protecting Your Malware with blockdlls and ACG](https://blog.xpnsec.com/protecting-your-malware/)
- [Cobalt Strike Blog - Cobalt Strike 3.14 – Post-Ex Omakase Shimasu](https://blog.cobaltstrike.com/2019/05/02/cobalt-strike-3-14-post-ex-omakase-shimasu/)
- [Sekoia - Microsft Edge Binary Injection Mitigation Overview](https://www.sekoia.fr/blog/microsoft-edge-binary-injection-mitigation-overview/)

### Arbitrary Code Guard (ProcessDynamicCodePolicy)

Arbitrary Code Guard (ACG) is a mitigation that can prevent executable pages in memory from being allocated or modified. Typically, API function code in memory will have RX permissions and cannot be modified. However, EDR will often set the functions permissions to RWX to place a hook before setting it back to RX. Setting RWX permission (i.e. rather than RW) is necessary because this code must remain executable to prevent an access violation or similar error from occurring. You can use ACG to prevent EDR from planting hooks by preventing it from being able to set a function's code to a writable state. The downside to this technique is that also limits your own ability to set memory pages to RWX.

#### Internal Tools

- DAZED FALCON uses ACG as part of a technique to remove API hooks.

#### References

- [XPN - Protecting Your Malware with blockdlls and ACG](https://blog.xpnsec.com/protecting-your-malware/)
- [Spotless - ProcessDynamicCodePolicy: Arbitrary Code Guard (ACG)](https://ired.team/offensive-security/defense-evasion/acg-arbitrary-code-guard-processdynamiccodepolicy)

### Attach Debugger

When processes are spawned it is possible to attach to them as a debugger. Once a debugger is attached, it is possible to step through DLL load events and take action based on the specific DLL being loaded. For example, it is possible to overwrite the DllMain entry point on an EDR DLL and prevent it from running the code that would normally put hooks in place.

#### Public Tools

- [SharpBlock](https://github.com/CCob/SharpBlock)

#### References

- [CCob - Lets Create An EDR… And Bypass It! Part 1](https://ethicalchaos.dev/2020/05/27/lets-create-an-edr-and-bypass-it-part-1/)
- [CCob - Lets Create An EDR… And Bypass It! Part 2](https://ethicalchaos.dev/2020/06/14/lets-create-an-edr-and-bypass-it-part-2/)