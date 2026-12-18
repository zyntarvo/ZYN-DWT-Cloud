# ZYN-DWT Cloud help

[Download for Windows x64](https://github.com/zyntarvo/ZYN-DWT-Cloud/releases/download/v1.4.1/ZYN-DWT-Cloud-Setup-1.4.1-x64.exe) · [Visual guide](guide.md) · [Back to the project](../README.md)

## First launch

- Run the EXE on Windows 10 or 11 x64. If a previous copy is open, exit it using the tray menu. Closing its main window can leave the app running.
- Choose **EN** or **RU** in the desktop window. Use **Groq Cloud** to enter your [Groq API key](https://console.groq.com/keys). The key check requests the available models. You need access to Whisper and a supported text model.
- To save your key, check **Remember for my Windows account**. To use the key only until you exit, clear that checkbox. To remove the saved key, choose **Disconnect**.
- Open Notepad, click an empty line, hold **Ctrl + Alt**, speak and release. If the recording is unclear, select a specific microphone and dictation language.

## Verify the installer

The Windows installer is unsigned. Windows may show a publisher warning. Check the [release page](https://github.com/zyntarvo/ZYN-DWT-Cloud/releases/tag/v1.4.1) and compare the downloaded file against the published SHA-256. In PowerShell, open the folder containing the download and run

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath .\ZYN-DWT-Cloud-Setup-1.4.1-x64.exe
```

Expected SHA-256 for version 1.4.1

```text
6d9b84df6859b339fbec95535d917be3c630f9b6e223dc51a47bc48051f18885
```

If the values differ, discard that file and download a fresh copy from the release page.

## Common questions

| Symptom | What to try |
| --- | --- |
| The app asks for a key after a restart | Open Groq Cloud and check the Windows save option. The saved key belongs to one Windows user. |
| Groq reports a limit | Check [your Groq usage](https://console.groq.com/dashboard/usage). If a rate limit was reached, wait before retrying. |
| Dictation and translation shortcuts conflict | Open Translation to see the active shortcuts. Selecting Ctrl + Shift for dictation changes the translation prefix to Ctrl + Alt. |
| A website or PDF won't let you select text | Use the screen region shortcut. Ensure the matching Windows OCR language is installed. |
| Replace is unavailable | Some selections are read-only. Copy the translated text instead. |
| No ZYN-WAWE button on YouTube | Confirm the extension is enabled in that Chrome profile. Refresh a normal YouTube watch page, then look next to CC. |
| The voice download stopped | Keep at least 3 GB free. Repeat installation to resume from the last verified part. |
| WebGPU is unavailable | Check Chrome hardware acceleration and GPU support for `shader-f16`. Try again after restarting Chrome. |
| The video has no captions | Use Advanced to load UTF-8 SRT or VTT subtitles, or enable local speech recognition. Live recognition introduces a delay. |
| A language pair is unavailable | Select the source language explicitly. Chrome may need to download a matching language pack. |
| The ZIP contains no EXE | GitHub’s Code ZIP and the offline guide contain documentation. Use the direct EXE link at the top of this page. |

## Switching from an earlier installation

Cloud installs separately from the earlier local ZYN-DWT app. Only one dictation instance can run at a time. Exit the old app and turn off its automatic startup if you plan to use Cloud instead.

If a profile already has an unpacked ZYN-WAWE extension from the old installation, remove that extension in Chrome before adding it from Cloud. Check your voice and volume preferences again after switching.

## Updates and removal

Install a newer Cloud release in the same app folder after exiting the previous copy. The app keeps preferences and the optional ZYN-WAWE folder in `%LOCALAPPDATA%\ZYN-DWT-Cloud`. Leave the extension folder in place while Chrome profiles use it.

To remove the app and its data, disconnect your Groq key, exit the app and uninstall ZYN-DWT Cloud from Windows Settings. If you also want to remove the shared models, remove ZYN-WAWE in each Chrome profile first. Delete the remaining user data folder only if you no longer need its settings or models.

## Reporting a problem

[Open a GitHub issue](https://github.com/zyntarvo/ZYN-DWT-Cloud/issues/new/choose) with the app version, Windows version and steps to reproduce it. Issues are public. Keep keys, private messages, personal files and identifying details out of screenshots and logs.
