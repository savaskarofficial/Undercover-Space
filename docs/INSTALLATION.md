# Installation and updates

## Download and install

1. Download an APK from [GitHub Releases](https://github.com/savaskarofficial/Undercover-Space/releases). If you need version 0.4.68, download and extract the [archived ZIP bundle](../downloads/Undercover-Space-Download.zip).
2. Keep the APK's notices and checksum. Check the release notes for known issues.
3. Open the APK on your Android device.
4. If Android asks whether to allow installs from the app you used to open the APK, review the prompt before approving it.
5. Finish the installation, then open Undercover Space and follow the setup prompts.

The 0.4.94 sideload APK requires Android 8.0 (API 26) or newer and supports ARM64 and ARMv7 devices. Guest app compatibility varies by release and device.

## Check the download

To verify an APK from GitHub Releases, compare its SHA-256 hash with the published checksum for that asset. The [0.4.68 checksum file](../downloads/SHA256SUMS) covers the archived standalone APK and ZIP. The checksum file inside that ZIP covers its APK and notices.

In Windows PowerShell, replace the example filename with the name of your APK if needed.

```powershell
Get-FileHash .\Undercover-Space.apk -Algorithm SHA256
```

For the archived download, put the standalone APK, ZIP and checksum file in the same directory. If you extracted the ZIP, switch to its extracted directory instead. Run this command from the directory that contains `SHA256SUMS`.

```bash
sha256sum -c SHA256SUMS
```

A matching checksum confirms that the download matches the published file. Check app behavior on the Android device you plan to use.

## Update an existing installation

Android checks the APK's package ID and signing certificate during an update. Use a build from your installed release channel, and read the release notes before moving between evaluation and regular releases. A change of signing certificate requires a supported signing-certificate rotation.

Back up any data you need to keep before changing builds. Uninstalling Undercover Space can remove its local Spaces and data.

If the install fails, report Android's exact message and both app versions. [Support guide](SUPPORT.md)

[Back to the project overview](../README.md)
