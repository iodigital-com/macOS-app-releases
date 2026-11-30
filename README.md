# macOS app releases

Welcome to the public iO repository — here you’ll find release downloads and Sparkle update feeds for macOS. Note: this is not a source-code repository. Source and publishing tools are maintained separately on Gitea.

## Zipio

Packs files and folders into ZIP archives that open with the built-in tools in macOS and Windows. Current version: **1.6.0 (build 14)**.

- macOS 26 or later
- Intel and Apple silicon
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/zipio-v1.6.0/Zipio-1.6.0.zip"><img src="assets/Zipio.png" alt="Zipio app icon" width="128" height="128"></a>

[Download Zipio 1.6.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/zipio-v1.6.0/Zipio-1.6.0.zip) · SHA-256 `0252439daf9d475ff5a37193d0962825616b5d2f4685dab09e840dd25672dc97`

Unzip and drag `Zipio.app` to Applications. Zipio then checks for updates once a day; you can also choose **Check for Updates…** in the Zipio menu. Installing always asks first. Zipio 1.3.1 and earlier cannot update themselves: install 1.6.0 once by hand.

## UpgradeKit Test

A minimal test app for validating Sparkle updates through the UpgradeKit package, version 0.4.1 build 10. It is not a general-purpose updater for other apps.

- macOS 12 or later
- Intel and Apple silicon
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/upgradekit-test-v0.4.1/UpgradeKitTest-0.4.1.zip"><img src="assets/UpgradeKit-app-icon.png" alt="UpgradeKit app icon" width="128" height="128"></a>

[Download UpgradeKit Test 0.4.1](https://github.com/iodigital-com/macOS-app-releases/releases/download/upgradekit-test-v0.4.1/UpgradeKitTest-0.4.1.zip) · SHA-256 `029d7629133f0b43315d6a8ecd8a5c3d31eb067ae836f5b6ed2d005316287289`

## Nutwork

Menu bar app that explains in plain language whether the network works and, if not, where the chain breaks: Wi-Fi, IP address, router, DNS, internet or VPN. Current version: **1.7.1 (build 23)**.

- macOS 26 or later
- English, Swedish, French, Dutch and Danish
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/nutwork-v1.7.1/Nutwork-1.7.1.zip"><img src="assets/Nutwork.png" alt="Nutwork app icon" width="128" height="128"></a>

[Download Nutwork 1.7.1](https://github.com/iodigital-com/macOS-app-releases/releases/download/nutwork-v1.7.1/Nutwork-1.7.1.zip) · SHA-256 `01d1b9134947ecbce77eb7b8e2bf6bd21706e59085715923ef65bb8c71640878`

Unzip and open `Nutwork.app`; it offers to move itself to Applications. Nutwork then checks for updates once a day and shows what each update contains; you can also choose **Check for Updates…** in the Nutwork menu. Installing always asks first. Nutwork 1.5.1 and earlier cannot update themselves: install a newer version once by hand.

## Aivis

AI tagging and descriptions for files in Elvis DAM, on this Mac with Apple Intelligence or with iO Bonzai. Current version: **1.4.1 (build 11)**. Released 2026-11-25.

- macOS 27 or later
- Apple silicon
- Swedish and English
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/aivis-v1.4.1/Aivis-1.4.1.zip"><img src="assets/Aivis.png" alt="Aivis app icon" width="128" height="128"></a>

[Download Aivis 1.4.1](https://github.com/iodigital-com/macOS-app-releases/releases/download/aivis-v1.4.1/Aivis-1.4.1.zip) · SHA-256 `eeb80fdb86cc3c8464d80ee99643fefd172f24b6ee16f1b822c323f85d88f4a2` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/aivis-v1.4.1)

Unzip and open `Aivis.app`; if it is not in Applications, it offers to move itself there. Aivis then checks for updates automatically; you can also choose **Check for Updates…** in the Aivis menu. Installing always asks first. Aivis 1.1.0 and earlier cannot update themselves: install the current version once by hand.

Choose your own API key or a shared Bonzai project in account settings; Bonzai-shi is optional.

## Nuvis

Upload and download files and folders between Finder and Elvis DAM, with optional AI tagging. Current version: **1.4.1 (build 11)**. Released 2026-11-25.

- macOS 27 or later
- Apple silicon
- Swedish and English
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/nuvis-v1.4.1/Nuvis-1.4.1.zip"><img src="assets/Nuvis.png" alt="Nuvis app icon" width="128" height="128"></a>

[Download Nuvis 1.4.1](https://github.com/iodigital-com/macOS-app-releases/releases/download/nuvis-v1.4.1/Nuvis-1.4.1.zip) · SHA-256 `5bfaf21b77f19d4bc7aeccd81ef4fee40dbbd4a49f1e92ee280860e8af16ae48` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/nuvis-v1.4.1)

Unzip and open `Nuvis.app`; if it is not in Applications, it offers to move itself there. Nuvis then checks for updates automatically; you can also choose **Check for Updates…** in the Nuvis menu. Installing always asks first. Nuvis 1.1.0 and earlier cannot update themselves: install the current version once by hand.

Choose your own API key or a shared Bonzai project in account settings; Bonzai-shi is optional.

## Helpio

iO's IT help desk on the Mac: ask questions answered from iO's intranet and see your Jira tickets with AI summaries and urgency, in one window. Early preview, current version: **0.8.0 (build 11)**.

- macOS 27 or later; AI features need Apple Intelligence
- Apple silicon
- Needs iO's office network or a VPN gateway that allows personal access tokens (NL, BE or BG)
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/helpio-v0.8.0/Helpio-0.8.0.zip"><img src="assets/Helpio.png" alt="Helpio app icon" width="128" height="128"></a>

[Download Helpio 0.8.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/helpio-v0.8.0/Helpio-0.8.0.zip) · SHA-256 `461dcbdb6cd459a71c4bd35dd3be88ebdb2733f3a53d863a568495c166cf186f` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/helpio-v0.8.0)

Answers, ticket summaries and urgency estimates are created on the Mac by Apple Intelligence; ticket text is translated on the Mac to your preferred language. Apple may ask to download language packs. English and Swedish user interface.

Unzip and open `Helpio.app`; if it is not in Applications, Helpio offers to move itself there. Add your own Confluence and Jira personal access tokens in Helpio's settings. Helpio then checks for updates once a day; you can also choose **Check for Updates…** in the Helpio menu. Installing always asks first.

## Nugu

SFTP and SCP client with two panes, local and remote. Drag files to and from Finder and follow every transfer in the queue. Nugu uses the macOS SSH tools, so your SSH settings and agents such as 1Password keep working. Current version: **1.0.1 (build 4)**.

- macOS 26 or later
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/nugu-v1.0.1/Nugu-1.0.1.zip"><img src="assets/Nugu.png" alt="Nugu app icon" width="128" height="128"></a>

[Download Nugu 1.0.1](https://github.com/iodigital-com/macOS-app-releases/releases/download/nugu-v1.0.1/Nugu-1.0.1.zip) · SHA-256 `bfb58a6d21baed8ba78aff764d2ce64402b02d8b9a1d2bfc0a352c9ae42ff9d7`

Unzip and open `Nugu.app`; it offers to move itself to Applications. Nugu then checks for updates once a day; you can also choose **Check for Updates…** in the Nugu menu. Installing always asks first, and never interrupts a running transfer.

## Numage

Converts images into AIIF text prompts with on-device Apple Intelligence and renders AIIF files back into images with Image Playground. Includes batch export, roundtrip and Quick Look previews. Current version: **1.4.0 (build 7)**.

- macOS 27 or later
- Apple silicon with Apple Intelligence enabled
- Swedish and English
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/numage-v1.4.0/Numage-1.4.0.zip"><img src="assets/Numage.png" alt="Numage app icon" width="128" height="128"></a>

[Download Numage 1.4.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/numage-v1.4.0/Numage-1.4.0.zip) · SHA-256 `a664ff07b473282298f3f71ad3e72e9b53fc2c09568a4e4b2385c6004437986d` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/numage-v1.4.0)

Unzip and open `Numage.app`; if it is not in Applications, it offers to move itself there. The download also contains a README and four example AIIF files. Numage then checks for updates once a day; you can also choose **Check for Updates…** in the Numage menu. Installing always asks first and shows what the update contains. Numage 1.2.0 and earlier cannot update themselves: install the current version once by hand.

## Numage Pro

Converts images into AIIF text prompts and renders AIIF files back into images with iO Bonzai through iO BonzaiKit. All Bonzai processing stays in the EU. Includes batch export and roundtrip. Current version: **1.4.0 (build 8)**. Released 2026-11-30.

- macOS 27 or later
- Apple silicon
- An iO Bonzai API key
- Swedish and English
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/numage-pro-v1.4.0/Numage-Pro-1.4.0.zip"><img src="assets/Numage-Pro.png" alt="Numage Pro app icon" width="128" height="128"></a>

[Download Numage Pro 1.4.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/numage-pro-v1.4.0/Numage-Pro-1.4.0.zip) · SHA-256 `945115b957f67463799c415db430b53430271258d3cabc02984b44efe2477a69` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/numage-pro-v1.4.0)

The manual download includes a README and example AIIF files. Automatic updates use the separate app-only archive, [Numage-Pro-update-1.4.0.zip](https://github.com/iodigital-com/macOS-app-releases/releases/download/numage-pro-v1.4.0/Numage-Pro-update-1.4.0.zip), SHA-256 `b8d2d12d9f989d29359b9aef26aad35bc60b7eb288da1e6d9a30b1c1d7d41e5f`.

Unzip and open `Numage Pro.app`; if it is not in Applications, it offers to move itself there. In Settings, choose your own Keychain API key or a shared Bonzai project key read from the 1Password app (turn on Settings › Developer › Integrate with other apps in 1Password; the 1Password CLI is not needed). Bonzai-shi is optional; each job retains its selected credential source. Numage Pro then checks for updates once a day; you can also choose **Check for Updates…** in the Numage Pro menu. Installing always asks first and shows what the update contains. Numage Pro 1.0.0 cannot update itself: install the current version once by hand.

## OneDrivinator

Resets OneDrive for Mac with Microsoft's own reset script, saves and reconnects your SharePoint libraries, and cleans up leftovers after review. Share a standard set of SharePoint sites as a `.onedrivinator` site list that colleagues open with a double-click. Current version: **1.2.0 (build 23)**.

- macOS 26 or later
- English, Swedish, Danish, Dutch and French
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/onedrivinator-v1.2.0/OneDrivinator-1.2.0.zip"><img src="assets/OneDrivinator.png" alt="OneDrivinator app icon" width="128" height="128"></a>

[Download OneDrivinator 1.2.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/onedrivinator-v1.2.0/OneDrivinator-1.2.0.zip) · SHA-256 `e631e45d25073a348acc94882c8f0710d810f18a7942b6aab2086a9d297b5a82`

Unzip and open `OneDrivinator.app`; it offers to move itself to Applications. It needs Full Disk Access, and guides you through granting it. OneDrivinator then checks for updates once a day; you can also choose **Check for Updates…** in the OneDrivinator menu. Installing always asks first.

## IndyLock

Menu bar app that stops several Adobe InDesign users from editing the same `.indd` file at the same time when the files are synced through OneDrive or SharePoint. IndyLock writes its own lock file next to the document, shows who has it open, and blocks the open until the document is free. Current version: **0.10.0 (build 14)**.

- macOS 26 or later and Adobe InDesign 2026
- Swedish
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/indylock-v0.10.0/IndyLock-0.10.0.zip"><img src="assets/IndyLock.png" alt="IndyLock app icon" width="128" height="128"></a>

[Download IndyLock 0.10.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/indylock-v0.10.0/IndyLock-0.10.0.zip) · SHA-256 `a4ea159c347ebb8eaf3a1b94bfab73da930163f7c8fd2911cdf9d56e7f04e057`

Unzip and open `IndyLock.app`; it offers to move itself to Applications. Quit InDesign, then choose **Installera InDesign-pluginet…** in the IndyLock menu (administrator password required), and click the warning about `.indd` files so Finder opens InDesign documents through IndyLock. IndyLock then checks for updates once a day; you can also choose **Sök efter uppdateringar…** in the menu. Installing always asks first, and the update dialog shows what is new. **Versionsinformation** in the menu opens the release notes for the installed version.

## Apprentio

Onboarding checklist for iO developers on the Mac. Apprentio checks and helps set up Xcode, Homebrew, 1Password, Cursor, VS Code, Claude and Xcode with Bonzai, Skilldex, Git accounts for Gitea, GitHub and GitLab, the shared Gitea packages, code signing and the team's distribution certificates. Swedish and English user interface. Current version: **0.10.0 (build 25)**. Released 2026-11-30.

- macOS 27 or later
- Apple silicon
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/apprentio-v0.10.0/Apprentio-0.10.0.zip"><img src="assets/Apprentio.png" alt="Apprentio app icon" width="128" height="128"></a>

[Download Apprentio 0.10.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/apprentio-v0.10.0/Apprentio-0.10.0.zip) · SHA-256 `a9d4accacffcd0cd278094e25054e348f114e12e4513979298dcfc9ad3a8f967`

Unzip and open `Apprentio.app`; it offers to move itself to Applications. Apprentio then checks for updates once a day; you can also choose **Sök efter uppdateringar…** in the Apprentio menu. Installing always asks first, and never interrupts a running installation. Apprentio 0.2.4 and earlier cannot update themselves: install 0.2.5 once by hand.

## Nusweeper

Shows what takes up space on your Mac's disks, in Finder-style columns sorted largest first, with a storage diagnosis that explains what can be cleaned up and how. Available in English, Swedish, Danish, Dutch and French. Includes the read-only command-line tool `nusweeper` for Terminal and scripts. Current version: **0.6.1 (build 13)**. Released 2026-11-30.

- macOS 27 or later
- Apple silicon
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/nusweeper-v0.6.1/Nusweeper-0.6.1.zip"><img src="assets/Nusweeper.png" alt="Nusweeper app icon" width="128" height="128"></a>

[Download Nusweeper 0.6.1](https://github.com/iodigital-com/macOS-app-releases/releases/download/nusweeper-v0.6.1/Nusweeper-0.6.1.zip) · SHA-256 `c8fc7310fd0b2a2c2f7f45037e714fcc31dd3c4d7dcd85b21ab24f5c0a9e42ed` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/nusweeper-v0.6.1)

Unzip and open `Nusweeper.app`; it offers to move itself to Applications. Nusweeper then checks for updates once a day; you can also choose **Check for Updates…** in the Nusweeper menu. Installing always asks first, and the update dialog lists what is new; **Help › Release Notes** shows the notes for the installed version. Earlier stable versions offer 0.6.1 as an update. For complete results, give Nusweeper Full Disk Access in System Settings › Privacy & Security.

## Roomer

Day overview of conference room bookings at iO, from Microsoft 365. One row per room across the whole day, opening at 08:00–18:00, for your own campus or any other, with favourite rooms across campuses, a room filter and a menu bar item that shows which rooms on your campus, or any campus you choose, are free right now. Plan a meeting by dragging in the timeline and open it prefilled in Outlook on the web; your own meetings are highlighted. Click a meeting or room for details. Sign in with your iO account. Current version: **0.6.1 (build 12)**.

Known issue: live room loading with a signed-in user has not yet been verified for this release. Microsoft Graph returned timeouts and a service-unavailable response during testing.

- English, Swedish, Dutch, French, Danish and Bulgarian interfaces
- macOS 26 or later
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/roomer-v0.6.1/Roomer-0.6.1.zip"><img src="assets/Roomer.png" alt="Roomer app icon" width="128" height="128"></a>

[Download Roomer 0.6.1](https://github.com/iodigital-com/macOS-app-releases/releases/download/roomer-v0.6.1/Roomer-0.6.1.zip) · SHA-256 `17b0e096663e07ca291eed97a9004f96439e7be1d12eb2a508f10e2f289b3222`

Unzip and open `Roomer.app`; it offers to move itself to Applications. Roomer then checks for updates once a day; you can also choose **Check for Updates…** in the Roomer menu. Installing always asks first. The update dialog shows what changed; **Help → Release Notes** opens the notes for your installed version.

## Nutag

Keywords, titles, descriptions, copyright and place for image files on your own disk. AI analysis through Bonzai or Apple's on-device model proposes keywords, descriptions, translations and a geotag, which you approve before anything is saved. Bonzai costs can go to a project chosen from Bonzai-shi; its key is read through 1Password's desktop integration, with approval in 1Password. Metadata is written to XMP, IPTC and EXIF for compatibility with Finder, Lightroom, Bridge and Photo Mechanic; camera RAW files get an `.xmp` sidecar. Current version: **0.4.0 (build 7)**. Released 2026-11-30.

- macOS 27 or later
- Apple silicon
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/nutag-v0.4.0/Nutag-0.4.0.zip"><img src="assets/Nutag.png" alt="Nutag app icon" width="128" height="128"></a>

[Download Nutag 0.4.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/nutag-v0.4.0/Nutag-0.4.0.zip) · SHA-256 `08a6e63fad1263fe551840e2c39ae707af81ef688aa3abe286e3c1d813616ddb` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/nutag-v0.4.0)

Unzip and open `Nutag.app`; it offers to move itself to Applications. Nutag then checks for updates once a day; you can also choose **Check for Updates…** in the Nutag menu. Installing always asks first. 0.1.1 and later offer 0.4.0 as an update; 0.1.0 has no updates, so install the current version by hand once.

## Certio

Internal tool for an iO team. It only works with an iO account that has been granted access. Current version: **0.9.3 (build 17)**. Released 2026-11-29.

- macOS 27 or later
- Apple silicon
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/certio-v0.9.3/Certio-0.9.3.zip"><img src="assets/Certio.png" alt="Certio app icon" width="128" height="128"></a>

[Download Certio 0.9.3](https://github.com/iodigital-com/macOS-app-releases/releases/download/certio-v0.9.3/Certio-0.9.3.zip) · SHA-256 `9f3ff3169ae0d33a420ce1f25af581c4296d04cf9b9a1602da955a57a5847840`

Unzip and open `Certio.app`; it offers to move itself to Applications. Certio then checks for updates once a day; you can also choose **Check for Updates…** in the Certio menu. Installing always asks first. Earlier versions offer 0.9.3 as an update.

## Bonzai-shi

**SQLite setup is explicit:** upgrade every registry consumer, stop them and retire older installed application binaries before using Bonzai-shi to initialize, import JSON or recover a recorded interrupted setup. Reads never automatically migrate or fall back to JSON. Publishing or installing these releases does not authorize live migration.

Manages Bonzai project keys in 1Password, sorted by brand and project, with bundled Cursor and Claude menu bar launchers. Current version: **0.8.0 (build 8)**. Released 2026-11-29.

- macOS 27 or later
- Apple silicon
- 1Password desktop app signed in to the iO account, and an iO Bonzai API key; the 1Password CLI only for the terminal command
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/bonzai-shi-v0.8.0/Bonzai-shi-0.8.0.zip"><img src="assets/Bonzai-shi.png" alt="Bonzai-shi app icon" width="128" height="128"></a>

[Download Bonzai-shi 0.8.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/bonzai-shi-v0.8.0/Bonzai-shi-0.8.0.zip) · SHA-256 `357bdde151b6754c1ca4dc1d77759742f18cec64d565a7bda44de224d77fcbb4` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/bonzai-shi-v0.8.0)

Quit the previous Bonzai-shi, unzip and drag `Bonzai-shi.app` itself to Applications with Finder. **Manual bootstrap:** 0.2.0 and earlier have no configured updates; install the current version by hand once. 0.3.0 was the first updater-enabled manager. Future versions are checked automatically; **Check for Updates…** is in the app menu and **Help → Release Notes** opens the installed version's notes. Installing always asks first, and update relaunch waits for active key operations.

[Stable update feed](https://iodigital-com.github.io/macOS-app-releases/bonzai-shi/appcast.xml). Bonzai-shi is a separate product with bundle ID `com.iodigital.it.bonzaishi`. Its dedicated feed does not replace, redirect or update Bonzai Key or any other key-manager app. App-specific preferences and window state are not migrated.

The app bundles its matching CLI and offers installation or upgrades from its menu, retaining previous binaries. There is no separate CLI binary download. Claude sessions require Claude Code with `--bare` support and the 1Password CLI; Node.js is not required. `run cursor` opens folders in Cursor Launcher's per-key profiles.

Cursor Launcher and Claude Launcher are now included in Bonzai-shi. Use **Menu bar launchers…** to start or stop them and set Launch at Login. Before switching, quit older standalone launchers and disable their Open at Login setting; existing profiles are kept.

## Cursor Launcher (legacy standalone download)

Opens separate Cursor profiles for Bonzai project keys. Current version: **0.3.0 (build 8)**. Released 2026-11-25.

- macOS 27 or later
- Apple silicon
- 1Password CLI and registered Bonzai keys; Cursor
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/cursor-v0.3.0/Cursor-Launcher-0.3.0.zip"><img src="assets/Cursor-Launcher.png" alt="Cursor Launcher app icon" width="128" height="128"></a>

[Download Cursor Launcher 0.3.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/cursor-v0.3.0/Cursor-Launcher-0.3.0.zip) · SHA-256 `87444e89395aa4e7664ffbc740d5dfc54303f0c37420fe8259c4f6adf36828ad` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/cursor-v0.3.0)

Quit the previous launcher, unzip and drag `Cursor Launcher.app` itself to Applications with Finder. **Manual bootstrap:** 0.1.2 and earlier have no configured updates; install the current version by hand once. 0.2.0 was the first updater-enabled launcher. Future versions are checked automatically; **Check for Updates…** and **Release Notes** are in the menu bar menu. Installing always asks first, and update relaunch waits for active profile launches. Existing profiles are kept.

[Stable update feed](https://iodigital-com.github.io/macOS-app-releases/cursor/appcast.xml). Requires the explicit SQLite setup and retirement of older consumers described above; no automatic JSON migration or fallback.

From Bonzai Launcher: delete the old app and turn on **Open at Login** again in Cursor Launcher; profiles are kept.

## Claude Launcher (legacy standalone download)

Opens separate Claude Desktop profiles for Bonzai project keys. Current version: **0.3.0 (build 6)**. Released 2026-11-25.

- macOS 27 or later
- Apple silicon
- 1Password CLI and registered Bonzai keys; Claude Desktop
- Signed with Developer ID and notarised by Apple
- Update archives include Sparkle EdDSA signatures

<a href="https://github.com/iodigital-com/macOS-app-releases/releases/download/claude-v0.3.0/Claude-Launcher-0.3.0.zip"><img src="assets/Claude-Launcher.png" alt="Claude Launcher app icon" width="128" height="128"></a>

[Download Claude Launcher 0.3.0](https://github.com/iodigital-com/macOS-app-releases/releases/download/claude-v0.3.0/Claude-Launcher-0.3.0.zip) · SHA-256 `5b73345ebbe52c8746a7f46d2a8d708833c46df9192598421ea6b470a5eccf64` · [Release notes](https://github.com/iodigital-com/macOS-app-releases/releases/tag/claude-v0.3.0)

Quit the previous launcher, unzip and drag `Claude Launcher.app` itself to Applications with Finder. **Manual bootstrap:** 0.1.1 and earlier have no configured updates; install the current version by hand once. 0.2.0 was the first updater-enabled launcher. Future versions are checked automatically; **Check for Updates…** and **Release Notes** are in the menu bar menu. Installing always asks first, and update relaunch waits for active profile launches. Existing profiles are kept.

[Stable update feed](https://iodigital-com.github.io/macOS-app-releases/claude/appcast.xml). Requires the explicit SQLite setup and retirement of older consumers described above; no automatic JSON migration or fallback.

## All apps

For installed apps with updates configured, use the app's update command — no GitHub account is required to download. Bonzai-shi 0.3.0, Cursor Launcher 0.2.0 and Claude Launcher 0.2.0 are the first updater-enabled versions and must be installed manually once; subsequent updates use their separate signed feeds. Releases tagged `-test-` are update tests, not stable versions.

[Full releases](https://github.com/iodigital-com/macOS-app-releases/releases)
