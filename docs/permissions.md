# Permissions

macOS asks you to approve some actions before an app can perform them. SenseBar asks for each permission only when a feature needs it, except Accessibility, which is required during setup.

You can review or change permissions at any time in **System Settings → Privacy & Security**, and see their status in **SenseBar Settings → Permissions & Shortcuts**.

| Permission | Required? | Used for |
| --- | --- | --- |
| **Accessibility** | Yes | Global interactions, actions on selected text, and integration with supported apps. |
| **Screen Recording** | For Capture | Screenshots and screen recording. |
| **Audio Capture** | For Audio Studio and recording | Per-app volume and equalizer, and recording system audio. |
| **Microphone** | Optional | Recording your voice, and voice following in Script Reader. |
| **Camera** | Optional | Showing your webcam in screen recordings. |
| **Speech Recognition** | Optional | Voice following in Script Reader, and creating subtitles. |
| **Bluetooth** | Optional | Connection status and battery level of supported accessories. |
| **Automation** | Optional | Sending playback commands to supported apps. |

If you deny a permission, only the features that need it stop working. The rest of SenseBar keeps working.

Some permission names differ slightly between macOS versions.

## A feature does not work after I granted permission

1. Quit SenseBar and open it again. macOS applies some permissions only after a restart of the app.
2. In **System Settings → Privacy & Security**, turn the permission for SenseBar off and on again.
3. If it still does not work, [open a bug report](https://github.com/Ngochiendev/SenseBar-Community/issues/new?template=bug_report.yml) and mention the permission.
