# Privacy

SenseBar processes your data on your Mac. It does not require an account, and it does not upload your files, clipboard history, or recordings.

## What stays on your Mac

- Screenshots, screen recordings, and capture projects.
- Clipboard history and text recognized in images.
- Files in the File Tray.
- Audio processing in Audio Studio.
- Dictionary lookups and pronunciation, which use the macOS dictionary and voices.
- Speech recognition for Script Reader and subtitles. SenseBar asks macOS to recognize speech on your Mac only. If the offline speech files for your language are not installed, these features stay off until you install them. Your audio is not sent online.

SenseBar stores its data in `~/Library/Application Support/SenseBar`.

## Features that use the internet

| Feature | What is sent | Where |
| --- | --- | --- |
| **Online translation** | The text you translate. | Google Translate. If it fails, Microsoft Bing, then MyMemory when the source language is known. |
| **Media artwork** | Information about the playing media, such as its title. | YouTube or Apple's iTunes Search service. |
| **Updates** | A request to check for and download new versions. | The SenseBar update service. |
| **License activation** | Your license key and a random device identifier created by SenseBar. It is not your Mac's serial number. | The SenseBar license service. |

**When does translation send text?** When you type in Translate, or send selected text, a clipboard item, or recognized text to it. The translation shortcut uses your clipboard if no text is selected.

**Browser artwork:** to find artwork for media playing in a browser, SenseBar may read the title and address of the browser tab on your Mac.

## Control what SenseBar can access

- Turn off features you do not use in **SenseBar Settings → Features**.
- Turn off automatic update checks in **Settings → About**.
- Manage permissions in **System Settings → Privacy & Security**.

## Questions

Ask in [Discussions](https://github.com/Ngochiendev/SenseBar-Community/discussions). To report data being sent in a way not described here, follow the [Security policy](../SECURITY.md).
