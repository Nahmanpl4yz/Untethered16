\# Untethered16 – A11 Boot Chain Research



\## Target Device



\- Device: iPhone 8 Plus

\- SoC: Apple A11 Bionic

\- Model identifier: iPhone10,2 or iPhone10,5

\- Firmware: iOS 16.7.16 (20H392)



\## Boot Sequence



1\. BootROM – immutable hardware root of trust.

2\. iBoot – verifies and loads the operating system kernel.

3\. XNU Kernel – core of the iOS operating system.

4\. System Services – initializes essential operating system services.

5\. SpringBoard – launches the iOS Home Screen.



\## Existing Technologies



\### checkm8

\- Hardware BootROM vulnerability.

\- Used by palera1n.

\- Supports A11.

\- Does not independently provide untethered persistence.



\### Dopamine 3.0

\- Rootless jailbreak.

\- Supports A11 on iOS 16.7.16.

\- Semi-untethered.

\- Requires activation through its application after reboot.



\### palera1n

\- Uses checkm8.

\- Supports A11.

\- Semi-tethered.

\- Requires a computer to activate after reboot.



\## Research Objectives



1\. Understand the A11 secure boot process.

2\. Study existing jailbreak architectures.

3\. Investigate boot-time execution and persistence.

4\. Research whether true untethered operation is technically achievable.

5\. Avoid modifying the boot chain without a verified method.



\## Current Limitations



No verified implementation of a fully untethered jailbreak has been established for this project.



\## References



\- Apple Platform Security:

&#x20; https://support.apple.com/guide/security/boot-process-for-iphone-and-ipad-devices-secb3000f149/web



\- palera1n:

&#x20; https://github.com/palera1n/palera1n



\- Dopamine:

&#x20; https://github.com/opa334/Dopamine



\- Dopamine 3.0 release information:

&#x20; https://www.iclarified.com/101697/dopamine-30-jailbreak-released-with-ios-1731-support-ios-26-on-a12a13



