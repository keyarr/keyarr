Mostly interested in Android internals, Linux, reverse engineering and automation.

[oems24-audit](https://github.com/keyarr/oems24-audit)
A read-only reverse engineering audit of my personal research focused on OEM unlocking changes on the Samsung Galaxy S24 Ultra running One UI 8+. Documents bootloader behavior, AVB integration, Engineering Mode, TrustZone, and the findings from firmware analysis. This is a research audit, not a bootloader unlocking tool.

[degoogle-my-galaxy](https://github.com/keyarr/degoogle-my-galaxy)
An Android app for temporarily replacing or masking Google Play Services, Google Services Framework, and Play Store on rooted devices. Uses bind mounts instead of permanently modifying system APKs, with optional microG integration and a restoration mechanism.

[aquaman-pi2055-research](https://github.com/keyarr/aquaman-pi2055-research)
Reverse engineering and firmware research on the Xiaomi Mi TV Stick 1080p (aquaman / PI.2055). Covers kernel provenance, boot-chain analysis, firmware internals, and experiments that led to persistent root through KernelSU Next while keeping SELinux Enforcing. A research notebook, not a ROM or kernel release. To the best of my knowledge, this is the first publicly documented research effort to achieve root on this device without UART access or physical disassembly.

[touch-revived](https://github.com/keyarr/touch-revived)
An on-device Android patcher that rebuilds a supported Photoshop Touch APK for ARM64 devices. Applies the required SWF, DEX, resource, and runtime patches, then signs the resulting APK for installation or export.

Most of my projects start as solutions to problems I run into myself. Some are experimental, so check their repositories for findings, limitations, and current status.
