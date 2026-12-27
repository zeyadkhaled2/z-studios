# Z Studios

<img src="assets/z-studios-logo.png" width="144" alt="Z Studios logo">

**Local voice restoration for creators.**

Z Studios is a closed-source desktop application designed to help reduce background noise and room echo in recorded speech, while preserving your original media.

## Downloads

**[Download Z Studios 2.2.0 — Public Beta 1](https://github.com/zeyadkhaled2/z-studios/releases/download/v2.2.0-beta.1/Z-Studios-Setup-x64.exe)** (Windows x64, 23.5 MiB).

[Release notes, checksums and third-party materials](https://github.com/zeyadkhaled2/z-studios/releases/tag/v2.2.0-beta.1). First installation requires an internet connection and approximately 269 MiB of direct, checksum-verified dependency downloads. Recording processing works offline afterwards. The beta is unsigned and was tested on the development Windows PC; an independent clean device and NVIDIA workflow have not yet been validated for this exact beta. Follow your security policy and verify checksums.

This repository is the official download and support hub, **not** the application source repository.

## What it does

- Improve speech in audio recordings and supported video files, with local processing.
- Choose a simple enhancement mode or fine-tune noise, echo, EQ and dynamics with Advanced controls.
- Listen to an optional before/after comparison before saving.
- Export to a separate file without overwriting your original recording.

Results depend on the recording. Restoration cannot recreate speech that was never captured, and not every media format or video metadata feature is supported.

## System requirements

- Windows 10 version 22H2 or Windows 11, on a native AMD64/x64 PC. Windows x86, Windows ARM64, macOS and Linux are not currently supported.
- Local CPU processing works without NVIDIA hardware. Optional GPU-based effects require compatible NVIDIA hardware and a separately installed supported NVIDIA Broadcast runtime.
- Sufficient storage for the application, temporary processing files and exports.

## Privacy and updates

Audio and video processing takes place on your PC. Z Studios does not require an account, paid cloud API, subscription, or upload of your recordings. The optional update checker requests public GitHub release metadata over HTTPS; it does not upload media, filenames, preferences or diagnostics. An available update can be opened manually on GitHub. The checker does not automatically download or install updates.

## Usage and support

Z Studios is intended to be free to use, including for creating and monetizing your own audio or video outputs. The application itself is closed-source and may not be resold or redistributed by users, subject to the applicable terms and separate third-party licenses. See the [Z Studios freeware usage terms](USAGE-TERMS.txt). Applicable third-party notices and separate third-party source materials accompany the release; the application source remains private. Support and future updates are not guaranteed.

Report reproducible bugs through GitHub Issues; see [security and safe reporting](SECURITY.md) before sharing any diagnostic information. Never upload private recordings.

Z Studios and its logo are the project's brand identity. Third-party product names belong to their respective rights holders; no affiliation or endorsement is implied.
