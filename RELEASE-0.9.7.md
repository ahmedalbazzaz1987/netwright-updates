# Publishing 0.9.7 (to finish on the Windows PC, which holds the update key)

Mac files in this branch: `mac/Netwright-Studio-0.9.7.dmg` and the zip, built by the Release (macOS) workflow,
version 0.9.7, **build 45**. Release notes: `notes/0.9.7.html`.

On the Windows PC (PowerShell):

    git clone https://github.com/ahmedalbazzaz1987/netwright-updates D:\netwright-updates
    cd D:\netwright-updates; git checkout release-0.9.7
    cd <netforge-studio clone>; git pull
    .\windows\publish-update.ps1 -Updates D:\netwright-updates -Notes D:\netwright-updates\notes\0.9.7.html -MacBuild 45

This builds and signs the Windows installer, signs the Mac disk image, and writes both appcast.xml files.
Then in D:\netwright-updates: review, delete this file, add the Windows line to SHA256SUMS.txt and README.md,
commit, push, and merge release-0.9.7 into main. GitHub Pages publishes within a few minutes.
