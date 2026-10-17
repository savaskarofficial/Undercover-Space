# Installation and updates

## Download and install

1. Download and extract the [Undercover Space download bundle](../downloads/Undercover-Space-Download.zip), or choose a build from the project's published releases.
2. Keep its accompanying notices and checksum, and read the selected release's requirements and compatibility notes.
3. Open the downloaded APK on the Android device where you intend to install it.
4. If Android requests permission to install from the downloading app, review and approve that request for the installation you initiated.
5. Complete installation, open Undercover Space and follow the app's setup flow.

Android requirements and supported device architectures are recorded for each release. The project overview does not promise compatibility with every device or guest application.

## Check the download

The repository's [checksum file](../downloads/SHA256SUMS) checks the standalone APK and the download bundle. The checksum file inside the extracted bundle checks its APK and accompanying notices. Keep each checksum with the files from the same download or release.

On Windows PowerShell:

```powershell
Get-FileHash .\Undercover-Space.apk -Algorithm SHA256
```

On a system with `sha256sum`, place both files in the same directory and run:

```bash
sha256sum -c SHA256SUMS
```

A matching checksum confirms that the files match. Application behavior and device compatibility still require testing on the intended device.

When verifying the repository download directory with `sha256sum -c SHA256SUMS`, keep both the standalone APK and the download ZIP in that directory. When verifying an extracted download bundle, run the same command inside the extracted bundle.

## Update an existing installation

Use an APK intended to update the installed application. Android checks the package identity and signing compatibility during an update. Read the release notes before replacing an evaluation build or moving between release channels.

An APK signed with a different certificate normally cannot update an existing installation unless a supported signing-certificate rotation connects them. A matching application name or package name does not establish signing compatibility. Record the exact installation error before attempting to resolve an update failure.

Keep a backup of data that matters to you. Avoid uninstalling the application solely to force an update, because removing the host application can remove its local spaces and data.

If installation or updating fails, record Android's exact message and follow the [support guide](SUPPORT.md). Include the installed and attempted build information in the report.

[Back to the project overview](../README.md)
