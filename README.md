# PhotoDev

PhotoDev is a desktop app for developing photos, for macOS and Windows. You open a folder of RAW photos and image files, pick, star and tag them, and develop them with live edits laid out as in Lightroom: white balance, exposure and tone with a histogram, colour by hue, a point curve, sharpening and noise reduction, lens corrections, crop and straighten. Then you save presets and export JPEG, TIFF or PNG.

Your edits are kept in a small file beside each photo; the photo itself never changes. A RAW file's picks, stars and labels go into its XMP sidecar, which Photomatch and Lightroom read.

**PhotoDev is free, and isn't sold.** There's no subscription and no account. If you'd like to support it, [donations through GitHub Sponsors](https://github.com/sponsors/fkuhne) are welcome, and never required.

**The first beta is on its way.** It will be on [PhotoDev's page](https://fkuhne.github.io/photodev/) and in the [releases](../../releases); watch this repository to hear when it's out.

## Installing

Once it's out, download the installer for your computer from [PhotoDev's page](https://fkuhne.github.io/photodev/), or from the newest release, at the top of the [releases](../../releases).

**macOS** (Apple silicon: M1 or later):
1. Open the `.dmg`, and drag PhotoDev to Applications.
2. Open PhotoDev. macOS says it can't check it for malicious software, because PhotoDev isn't signed by Apple. Click **Done**.
3. Open **System Settings → Privacy & Security**. Near the bottom, it says PhotoDev was blocked: click **Open Anyway**, and enter your password.
4. Open PhotoDev again, and click **Open**. From then on it opens as any other app.

**Windows** (64-bit):
1. Run the `-setup.exe` installer.
2. Windows may say it protected your PC, because the installer isn't signed. Click **More info**, then **Run anyway**.
3. Follow the installer. It installs PhotoDev for you alone, and needs no administrator's password.

To update, download the new release and install it over the old one. Your edits, ratings and settings stay.

## Problems and ideas

Open an [issue](../../issues): say what you did, what you expected and what happened, with your computer and its OS. **Help → Diagnostics** in PhotoDev shows what it knows and measured; you can copy its text into the issue.

## Licence and privacy

PhotoDev is free to use, under [its licence](LICENSE.txt). Its source isn't published.

PhotoDev works on your computer: no account, no tracking, and it never goes online itself. Help → Check for Updates opens a page in your browser, telling it only which version you have. If you let AI tools control PhotoDev, in Settings, an AI tool you've set up reads your photos' names, details, ratings and edits, and usually sends them to its own service.

## Open-source parts

PhotoDev is built with Tauri, React, LibRaw, Adobe's XMP Toolkit and other open-source libraries, each under its own licence, listed in **About PhotoDev → Third-party notices**. LibRaw is used under the CDDL 1.0; its source, as PhotoDev builds it, comes with each release. Lens corrections use [Lensfun](https://github.com/lensfun/lensfun)'s lens database, under CC BY-SA 3.0, shipped converted as its own file under that licence.
