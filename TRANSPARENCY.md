# Lumi transparency

What Lumi is, what it can touch on your phone, who it talks to, and how to check the file you installed. Everything here was checked against the app's own code.

## The app

| | |
| :--- | :--- |
| Where you get it | [GitHub releases](https://github.com/simpletoolsco/lumi/releases/latest) |
| Source code | [simpletoolsco/lumi-app](https://github.com/simpletoolsco/lumi-app), under the GPLv3 |
| Package name | `com.crisp.status` |
| Newest version | 2.7 |
| Updates | Inside the app, file checked by SHA-256 |

Lumi used to be on Google Play too, as a separate app (`app.lumi.status`). We took it down in December 2026 and it doesn't get updates anymore. The [privacy policy](https://simpletoolsco.github.io/lumi/privacy/) still covers what that version uses.

## Check your download

| Version | File | Size | SHA-256 | VirusTotal |
| :--- | :--- | :--- | :--- | :--- |
| 2.7 | `lumi-2.7.apk` | 50,231,687 bytes | `18cd1c51a2b68491cb7f5372d996fd0b481c80891161de0032ceddcb4cf49863` | Not scanned yet |
| 2.6 | `lumi-2.6.apk` | 50,222,403 bytes | `4880678f3bdd8fdbec9d2fdefd145edf3380303cf7235b696fe78e32a513de0d` | [0 / 59 engines flagged it](https://www.virustotal.com/gui/file/4880678f3bdd8fdbec9d2fdefd145edf3380303cf7235b696fe78e32a513de0d/detection) (21 Dec 2026) |

Some VirusTotal engines can't read APK files at all, so they show as unsupported. That is normal.

The SHA-256 of your file should match the table above.

Windows:
```
certutil -hashfile lumi-2.7.apk SHA256
```
Mac or Linux:
```
sha256sum lumi-2.7.apk
```

When Lumi updates itself, it does this check for you: if the downloaded file's SHA-256 doesn't match the one published with the release, Lumi deletes it and doesn't install it.

## Permissions

| Permission | Why |
| :--- | :--- |
| Internet, network state | Talk to WhatsApp and check for updates |
| Foreground service (data sync) | Keep a post going if you leave the app mid upload |
| Notifications | Show upload progress and when a post is done |
| Install apps | Install a Lumi update you chose to download. Only Lumi updates, and Android asks you first |

Lumi does **not** ask for your contacts, photos, files, camera, microphone, location, or phone number. You pick videos with Android's own picker, which hands Lumi only the file you chose.

## Who Lumi talks to

| Address | What for |
| :--- | :--- |
| WhatsApp's servers | Link your account and post your status, the same way WhatsApp Web does |
| `web.whatsapp.com` or `raw.githubusercontent.com` | Look up the current WhatsApp Web version number |
| `github.com/simpletoolsco/lumi` | Check for a new version and download it. Copies you build from the source don't do this |
| `simpletoolsco.github.io/lumi/status.json` | Our pause switch. If WhatsApp changes something, we can stop posting for everyone until it's safe |

No analytics, no crash reporting, no tracking of what you post.

## What stays on your phone

- Your WhatsApp link (the login keys), in Lumi's private app folder. Since 2.7 it's encrypted with a key that Android's Keystore protects
- Your videos, edits, thumbnails and post history
- Your audience choices
- Lumi's own log file

The lists of people you can share with come from your WhatsApp account, not your phone's contacts, and they stay on the phone. None of this is sent to us. Uninstalling Lumi deletes all of it. You can also unlink from WhatsApp's own Linked devices screen at any time.

## Scanner findings explained

Tools that read app code, such as APK Auditor or MobSF, flag anything that *could* be risky. Here is what they find in Lumi and why:

| Finding | What it is |
| :--- | :--- |
| Insecure HTTP URL | Lumi's own code has no `http://` links. These come from libraries, mostly schema and license addresses that are never opened |
| Exported activity | Lumi's home screen and the "Post as status" share option. Android needs these open so you can launch Lumi and share videos to it |
| Content provider with grantUriPermissions | Android's standard way to share one file with another app. It is not exported, so other apps can't browse it |
| Implicit intent | Opening links and the share sheet the normal Android way |
| Temp files | Short lived copies in Lumi's private cache while a video is prepared |
| SQLite without encryption | Part of the Node.js copy and Android's media library inside Lumi. Lumi doesn't keep your data in it |
| Reflection | Used inside Kotlin and Android libraries |
| No network security config | Android's default applies, which already blocks unencrypted connections |

## Things to know

- Lumi is not made by WhatsApp or Meta. It links to your account the same way WhatsApp Web does. It can be logged out, or your account limited or banned, so read the [terms](https://simpletoolsco.github.io/lumi/terms/) before using it.
- Lumi has a full copy of Node.js inside to run the WhatsApp connection. That's why the app is bigger than most.

## Found something?

Email **crisp.status.app@gmail.com**. If it's a security problem, please tell us privately first so we can fix it before it's public.
