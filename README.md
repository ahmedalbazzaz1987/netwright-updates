# Netwright Studio updates

This repository holds the signed update feeds and installers that Netwright Studio downloads when you press
**Settings › Updates › Check for Updates**. It is served by GitHub Pages at
https://ahmedalbazzaz1987.github.io/netwright-updates/.

- `windows/appcast.xml` and the Windows installers (`Netwright-Studio-<version>-Windows-Setup.exe`)
- `mac/appcast.xml` and the Mac disk images (`Netwright-Studio-<version>.dmg`)

Every installer is signed with the publisher's Ed25519 key. The app checks the size and signature against the public
key built into it before it opens anything it downloaded, so a file changed here or on the way is refused.

## Download the latest version

| System | File |
|---|---|
| Windows 10/11 | [Netwright-Studio-0.9.6-Windows-Setup.exe](https://ahmedalbazzaz1987.github.io/netwright-updates/windows/Netwright-Studio-0.9.6-Windows-Setup.exe) |
| macOS 14 or later | [Netwright-Studio-0.9.6.dmg](https://ahmedalbazzaz1987.github.io/netwright-updates/mac/Netwright-Studio-0.9.6.dmg) · [zip](https://ahmedalbazzaz1987.github.io/netwright-updates/mac/Netwright-Studio-0.9.6-macOS.zip) |

SHA-256 checksums: [SHA256SUMS.txt](SHA256SUMS.txt)

The app is free and not signed with an Apple or Microsoft developer certificate. On Windows, if "Windows protected your PC" appears, click **More info → Run anyway**. On macOS, right-click the app and choose **Open**; if macOS says it is damaged, run `xattr -cr "/Applications/Netwright Studio.app"` in Terminal.
