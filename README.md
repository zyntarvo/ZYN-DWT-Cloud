<p align="center">
  <img src="docs/design/mark.png" alt="" width="74" height="74">
</p>
<h1 align="center">ZYN-DWT Cloud</h1>
<p align="center">
  Dictate into Windows apps, translate text on your screen and listen to YouTube in another language.
</p>
<p align="center">
  <a href="https://github.com/zyntarvo/ZYN-DWT-Cloud/releases/download/v1.4.1/ZYN-DWT-Cloud-Setup-1.4.1-x64.exe"><img src="docs/design/download.png" width="326" alt="Download ZYN-DWT Cloud for Windows x64"></a>
</p>
<p align="center">
  <strong>v1.4.1</strong> &nbsp; · &nbsp; Windows 10 / 11 x64 &nbsp; · &nbsp; 66.6 MB &nbsp; · &nbsp; English and Russian interface
</p>
<p align="center">
  <a href="https://zyntarvo.github.io/ZYN-DWT-Cloud/">Interactive gallery</a> &nbsp; · &nbsp;
  <a href="#get-started">Get started</a> &nbsp; · &nbsp;
  <a href="#shortcuts">Shortcuts</a> &nbsp; · &nbsp;
  <a href="#youtube-dubbing">YouTube dubbing</a> &nbsp; · &nbsp;
  <a href="https://github.com/zyntarvo/ZYN-DWT-Cloud/releases/tag/v1.4.1">Release notes</a>
</p>

[![ZYN-DWT Cloud desktop app showing dictation controls, microphone selection and the latest transcript](docs/images/01-overview.png)](https://zyntarvo.github.io/ZYN-DWT-Cloud/)

## Get started

1. **[Download the Windows installer](https://github.com/zyntarvo/ZYN-DWT-Cloud/releases/download/v1.4.1/ZYN-DWT-Cloud-Setup-1.4.1-x64.exe)** and run it. If an earlier ZYN app is running, exit it from the system tray first.
2. **Connect Groq.** [Create your own API key](https://console.groq.com/keys), paste it into the Groq panel and choose **Verify and save**. Dictation, editing and text translation need an internet connection. Your Groq account’s usage limits and charges apply.
3. **Try it in Notepad.** Click a blank line, hold <kbd>Ctrl</kbd> + <kbd>Alt</kbd>, say a sentence and release the keys. Your text appears at the cursor.

The single EXE includes the Windows app and the setup controls for the optional Chrome extension. You can start dictating without downloading voice models. The installer is unsigned. [Check its SHA-256](docs/support.md#verify-the-installer) before running it.

## Shortcuts

| What you want to do | Default shortcut |
| --- | --- |
| Dictate into the active field | Hold <kbd>Ctrl</kbd> + <kbd>Alt</kbd> and release to insert |
| Translate your selection into English | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>1</kbd> |
| Translate an incoming message into Russian | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>2</kbd> |
| Translate a region of the screen | <kbd>Ctrl</kbd> + <kbd>Shift</kbd> + <kbd>3</kbd>, then drag |
| Cancel dictation or close the screen reader | <kbd>Esc</kbd> |

Change either target language in **Translation**. If you assign <kbd>Ctrl</kbd> + <kbd>Shift</kbd> to dictation, the three translation shortcuts switch to <kbd>Ctrl</kbd> + <kbd>Alt</kbd> plus the same number.

## Dictation and translation

| Speak into a text field | Translate a message |
| :--- | :--- |
| [![Hold to speak and release to insert](docs/images/03-dictation.png)](docs/images/03-dictation.png) | [![Incoming and outgoing text translations](docs/images/07-selected-text.png)](docs/images/07-selected-text.png) |
| Choose your microphone and languages. Enable grammar correction or use the floating microphone control to dictate with the mouse. | Select text and choose either destination. Review the result, copy it or replace the original in an editable field. |

### Read text inside an image

Draw a rectangle around a sign, document or paused video. Windows recognizes the text locally and sends the words to Groq for translation. Compare with the original or enlarge the result with <kbd>Ctrl</kbd> + mouse wheel.

[![Selecting a region on a travel poster and reading its translation in a larger window](docs/images/08-screen-translation.png)](docs/images/08-screen-translation.png)

## YouTube dubbing

**ZYN-WAWE** is optional. Dubbing runs on your computer using Chrome WebGPU. It works independently of your Groq key.

1. Open the Chrome profile you want to use. In the Windows app, select **ZYN-WAWE for Chrome**, pick the window and click **Install**. This enables Chrome Developer mode if needed.
2. The first installation downloads **2.94 GB** of verified models. Repeat setup for other Chrome profiles in the same Windows account. They share one copy.
3. Refresh YouTube. Click the wave icon next to **CC**, choose a language and voice, then start dubbing. Adjust the original audio and translated voice independently.

[![YouTube dubbing preview showing English to Russian translation, narration and independent volume sliders](docs/images/10-youtube.png)](docs/images/10-youtube.png)

Choose a male or female narrator, use a short sample from the video or provide your own recording. **Use only your own voice or one you have permission to use.** You can import SRT or VTT subtitles. If captions are missing, local speech recognition adds a short delay.

Chrome 138 or later and WebGPU with `shader-f16` are required. Available language pairs depend on Chrome language packs. English to Russian has a local fallback. OmniVoice is intended for personal, non-commercial use.

*The desktop screenshots use example content. The Chrome and YouTube scenes are illustrations with English labels. The current ZYN-WAWE 1.1.1 panel is in Russian.*

## Your data

| Feature | Where processing happens |
| --- | --- |
| Dictation | Groq receives recorded speech. Optional cleanup sends the transcript for editing. |
| Text and screen translation | Groq receives selected or recognized text. Screenshots stay on your PC. |
| API key | Use it for one session or save it encrypted for your Windows account. Choose **Disconnect** to remove the saved key. |
| YouTube | Chrome runs speech recognition and voice synthesis locally. The extension can cache audio from preset voices. |

## Explore and get help

- [Browse all 12 images](https://zyntarvo.github.io/ZYN-DWT-Cloud/) or [read the illustrated guide on GitHub](docs/guide.md).
- [Setup, updates and troubleshooting](docs/support.md) · [Report a problem](https://github.com/zyntarvo/ZYN-DWT-Cloud/issues/new/choose)
- [Third-party notices](notices/README.md) · [Download the checksum](https://github.com/zyntarvo/ZYN-DWT-Cloud/releases/download/v1.4.1/ZYN-DWT-Cloud-Setup-1.4.1-x64.exe.sha256)

This is the official distribution repository for ZYN-DWT Cloud by [ZynTarvo](https://github.com/zyntarvo). The application source is private. GitHub’s **Code → Download ZIP** contains documentation and images. Use the **Windows installer** above to install the app.
