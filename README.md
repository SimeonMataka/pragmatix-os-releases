# Pragmatix OS: the apps

This is where the finished app files of Pragmatix OS are kept, for the Pragmatix team. There is no code here.

## Which one do I need?

| | Where it works | What to download | Releases are called |
| --- | --- | --- | --- |
| **Website** | Any browser, on any computer | Nothing. Open the address and sign in. | |
| **Android app** | Android phones and tablets | The file that ends in `.apk` | Android app 1.5.0 (tag `v1.5.0`) |
| **Windows app** | Computers with Windows 10 or 11 | The file that ends in `.exe` | Windows app 1.0.0 (tag `desktop-v1.0.0`) |

The Android app and the Windows app are two different programs. Each has its own version numbers, so a higher number on one says nothing about the other. There is no iPhone app yet: open the website in Safari, tap Share, then Add to Home Screen.

**The easy way:** sign in to Pragmatix OS and open **Get the app**. It always offers the right version. You need an account to use any of the apps.

## Good to know

- **Android** asks once whether your browser may install apps. Allow it. A new version replaces the old one, and you stay signed in.
- **Windows** may say that it does not know this program. Press **More info**, then **Run anyway**. You need no administrator rights.
- The `.sha256` file next to an app is its checksum, for whoever wants to check that the download is complete.

## For whoever publishes a version

| | Android app | Windows app |
| --- | --- | --- |
| 1 | Build the app on Expo | Run **Windows app** under Actions in the code repository |
| 2 | Here: **Actions > Publish a version > Run workflow** | It makes the release here |
| 3 | In Pragmatix OS: **Settings > Phone and computer apps > Import from GitHub**, then **Publish** | The same |

Nobody is offered a version before step 3.
