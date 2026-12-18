# ZYN-DWT Cloud · Visual guide

Windows x64 · Cloud 1.4.1 · ZYN-WAWE 1.1.1

The Windows screenshots use the app’s English interface with sample content. Chrome and YouTube scenes are illustrations. ZYN-WAWE 1.1.1 ships in Russian. Its controls are translated here for this English guide.

## ZYN-DWT Cloud for Windows

![ZYN-DWT Cloud for Windows](images/01-overview.png)

Use Groq for dictation and translation. Add ZYN-WAWE when you want local dubbing in Chrome.

The Windows app sends recorded speech and selected text to Groq. The optional Chrome extension uses local models for YouTube. You can switch the Windows interface between English and Russian.

## Connect your own Groq account

![Connect your own Groq account](images/02-groq.png)

Use a Groq API key for dictation, editing and text translation. The installer contains no personal credentials.

On first launch, paste your key into the Groq panel. To remember it across restarts, keep the Windows account option checked. Clear that option for a single session. The eye reveals the active key or your replacement draft. Disconnect removes the saved key. Use Usage and Billing to open the corresponding pages in Groq.

## Dictate into a text field

![Dictate into a text field](images/03-dictation.png)

Hold the dictation shortcut, speak, then release to insert the text. Use the optional grammar and punctuation setting for a cleaner draft.

The default shortcut is Ctrl + Alt. Press Esc to cancel while recording or processing. Turn on grammar and punctuation correction to tidy up speech before insertion. The app keeps the latest result in view so you can copy it or translate all or part of it.

## Pick your languages, microphone and shortcut

![Pick your languages, microphone and shortcut](images/04-dictation-settings.png)

English and Russian are always enabled. Add more languages to use automatic detection, or choose one for the current recording.

Open Manage languages to search the list. Choose a microphone or follow the system default. You can also dictate with F8, F9, F10 or Ctrl + Shift. Choosing Ctrl + Shift for dictation moves the three translation shortcuts to Ctrl + Alt plus 1, 2 or 3.

## Dictate with the mouse

![Dictate with the mouse](images/05-mouse.png)

Use the small Z control near a supported editable field. Click the checkmark to insert or click Z again to cancel.

Enable Auto Detect by Mouse to show the Z control near supported editable fields. Right-drag it to move it. Use the tray menu to pause or resume, change translation settings, manage your Groq key, enable startup at sign-in or exit.

## Set two translation shortcuts

![Set two translation shortcuts](images/06-translation-settings.png)

Choose a target language for text you write and a second language for incoming messages. Change both whenever you like.

English and Russian are the default destinations. Use Ctrl + Shift + 1 for your own text and Ctrl + Shift + 2 for incoming text. You can change both destinations in Translation. Enable the floating buttons to choose a language immediately after selecting text.

## Read a message and write a reply

![Read a message and write a reply](images/07-selected-text.png)

Copy a translation from a read-only message. In an editable field, review the translation and replace your original text.

Select a paragraph or a longer passage. The result appears as the app translates it in parts. You can edit the result, copy it or switch destinations. Replace is available only for editable text.

## Translate text you can’t select

![Translate text you can’t select](images/08-screen-translation.png)

Press Ctrl + Shift + 3 and draw a box around a sign, an image or a video frame. Windows reads the selected text locally. Only the recognized text goes to Groq.

Pick the recognition language in Translation if Windows cannot read the selection. The matching Windows OCR language must be available. Switch between the original and translation, resize the text with Ctrl + mouse wheel, or press Esc to close.

## Install ZYN-WAWE in a Chrome profile

![Install ZYN-WAWE in a Chrome profile](images/09-chrome-setup.png)

In the app, open ZYN-WAWE for Chrome and pick a Chrome window. Repeat for each profile. They all use one set of models within the same Windows account.

Use Chrome 138 or later with WebGPU and shader-f16 support. The app enables Developer mode if needed. The first installation downloads about 2.94 GB. Verified parts are reused after an interruption. Keep the extension folder in place and refresh YouTube. If the old desktop app supplied your extension, remove the old Chrome entry before adding the Cloud copy.

## Watch a YouTube video in another language

![Watch a YouTube video in another language](images/10-youtube.png)

Open the wave icon next to the captions button. Choose the original and target languages, pick a voice and start dubbing. This preview shows English controls for the Russian-language extension.

The speaker and video are illustrative. Adjust the original and dubbed audio independently. Close the panel to keep watching or choose Stop dubbing to restore the original sound. Language pairs depend on available Chrome language packs. The extension includes an English-to-Russian fallback after setup.

## Choose who reads the translation

![Choose who reads the translation](images/11-voice-options.png)

Preview a narrator, use seven seconds of speech from the video or supply an audio sample. Use only your own voice or one you have permission to use.

For a voice from the video, choose a clear passage without music. The player takes a seven-second sample and rewinds. For your own sample, choose an audio file with 3–10 seconds of clear speech. Voice similarity varies. OmniVoice is intended for personal, non-commercial use.

## Dub videos with or without captions

![Dub videos with or without captions](images/12-advanced.png)

Use YouTube captions, import SRT or VTT, or enable local speech recognition. The extension can start automatically on videos with English captions.

Choose the original language when importing subtitles. You can show translated captions, enable automatic dubbing for English captions, and clear cached narrator clips in Advanced. Voice samples stay in the current tab.
