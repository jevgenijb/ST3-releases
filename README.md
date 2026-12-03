# Sport Tables 3

Releases of Sport Tables 3, a Windows app for league seasons: schedules, results, standings, cross tables,
play-offs and statistics, entered by hand or imported from data sources. The app checks this page for updates.

**[Download the latest release](../../releases/latest)**: two files.

- `SportTables3_<version>_x64.msix`: the app
- `SportTables3.cer`: the certificate the app is signed with

Sport Tables 3 runs on Windows 10 (version 1809 or later) and Windows 11, on an x64 PC. The older releases
keep their notes here; only the latest has files to download.

## Installing

The app is signed with its developer's own certificate, so Windows needs to be told to trust it. You do
this once per PC, and it needs an administrator account.

1. Double-click `SportTables3.cer` and choose **Install Certificate**.
2. Choose **Local Machine**, then **Next**, and allow the change if Windows asks.
3. Choose **Place all certificates in the following store**, then **Browse**, pick **Trusted People**,
   and choose **OK**, **Next** and **Finish**.
4. Double-click the `.msix` file and choose **Install**.

Sport Tables 3 then appears in the Start menu. (Older release notes call these steps INSTALL.md.)

## Updating

From version 1.3.0.0, once a day at start, Sport Tables 3 looks here for a new version and, when there is one,
shows what is new in it. **Update now** downloads it and opens it in Windows' App Installer, which closes the app
and installs it; **Skip this version** stops it being offered at start. **Settings > Updates** turns the check
off, or checks now.

To update by hand, download the new `.msix` from the latest release and double-click it. Your season files and
settings are kept, and there is no need to uninstall first.

The certificate only needs installing again when a release says it has changed.

### Moving from an earlier version

From 1.3.0.0 the app is published and signed by **Sport Tables 3**, with a new certificate (thumbprint
`03638BAE3C0F5530FDAEDBE36FDFAA65919C6118`, valid until December 2031). Earlier versions were signed with another
certificate, valid until October 2031, and to Windows the new one is another app: it installs beside the old one rather than over it. Once, then:

1. Install the new `SportTables3.cer` as in steps 1–3 of **Installing**.
2. Uninstall the old Sport Tables 3 (Settings > Apps > Installed apps): the one whose publisher
   isn't Sport Tables 3.
3. Double-click the new `.msix`.

Your season files are kept; the app's settings start afresh (choose the season files folder, language and theme
again).

## Uninstalling

Open **Settings > Apps > Installed apps**, find **Sport Tables 3** and choose **Uninstall**. To remove the
certificate too, run `certlm.msc`, open **Trusted People > Certificates** and delete **Sport Tables 3**, and the
earlier certificate too if an earlier version was installed (there may be more than one; delete them all).

## If it won't install

- **"Ask the app developer for a new app package... not signed with a trusted certificate"**: the
  certificate isn't in **Trusted People** on **Local Machine**. Repeat steps 1–3 with the `SportTables3.cer`
  of the release you are installing, making sure you chose Local Machine, not Current User.
- **A "can't validate" or root certificate warning while installing the certificate**: the store wasn't
  Trusted People on Local Machine. Choose **No** and start again at step 1.
- **Double-clicking the `.msix` does nothing**: install **App Installer** from the Microsoft Store.
