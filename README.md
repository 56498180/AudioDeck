# AudioDeck

Audio file browser for VS Code on Windows, macOS, and Linux.

Working on a remote server? Connect with **Remote - SSH**, open a folder in Explorer, and click a recording to listen without leaving VS Code. You can open local files the same way.

Compare waveforms, inspect spectrograms, edit WAV files, and open raw PCM. Search Whisper transcripts to jump straight to a spoken phrase.

![AudioDeck showing a waveform and a spectrogram aligned on the same timeline, with level and frequency measurements below](release/spectrum-en.png)

## Navigate long recordings

Open a large WAV file to see the entire timeline. Scroll over the waveform to zoom in, drag the overview to move through the recording, or switch to the spectrogram to inspect a frequency range. Over Remote - SSH, AudioDeck calculates the waveform and spectrogram on the server and reads audio in chunks for playback.

Right-click the time ruler to switch between seconds, minutes and seconds, or samples. Right-click the amplitude scale to see normalized values, sample values, percentages, or dBFS. The frequency scale supports Hz and kHz.

Large WAV files open in read-only mode. Select a passage and export it as a WAV file to edit or transcribe it separately.

## Listen side by side

1. Open a WAV file. If another player opens, right-click the file and choose **Open With… → AudioDeck**.
2. Drag a second recording into the editor. Drag across the waveform to select the passage you want to hear.
3. Choose two channels in **A/B comparison**. Press **Space** to play, then press **B** to switch between them. Loudness matching turns down the louder channel so you can focus on the difference in sound.

![Two WAV files on separate tracks with a table comparing RMS level, peak level, dominant frequency, and clipped samples](release/editor-en.png)

Check **Start**, **End**, and **Duration** before you cut. Zoom in to inspect individual samples. Scroll over the right-hand scale to change the vertical zoom without moving along the timeline. Changing the waveform scale leaves playback volume untouched.

The **Metrics** tab measures the same time range on every channel. Open **Spectrum** to overlay their FFT curves, or click **◉** on a track to hear it on its own.

| To do this | Use |
| --- | --- |
| Switch between waveform, spectrogram, and both views | **Alt+1**, **Alt+2**, **Alt+3** |
| Zoom in on a moment, amplitude, or frequency band | Scroll over the timeline, amplitude scale, or frequency scale |
| Select a time and frequency range | Press **F**, then drag in the spectrogram |
| Export channels in a specific order | Drag the tracks into place, check the channels you want, and choose **Export** |

## Keep recordings handy

Open **AudioDeck** in the Activity Bar. Drag files into the **Audio Library** to bookmark them, or drop them on the timeline to add their channels. Removing a bookmark leaves the recording on disk.

![AudioDeck library with waveform previews, file durations, sample rates, channel counts, and transcription status](release/home-en.png)

## Jump to a spoken phrase

Select WAV files and choose **Batch transcribe**. AudioDeck walks you through setup the first time you transcribe. Search the library for a word or phrase, then click a result to open the source file at the matching channel and time.

For a single recording, choose **Search transcripts** in the editor. AudioDeck asks before transcribing a recording for the first time. Word timings are estimates. When they’re unavailable, AudioDeck selects the matching segment instead. Export transcripts as TXT, SRT, or JSON.

## Edit and export audio

Choose the file you want to edit before trimming a selection or silencing a section. To build a new multichannel WAV, drag the tracks into order, select the channels you want, and export them together.

**Protect the original.** AudioDeck can save edits directly to compatible PCM WAV files. If the original contains extra metadata, export a new WAV to keep the original intact. If another application changes the file, reopen it before saving.

**Working with a long recording?** When a supported WAV exceeds the editor’s memory limits, AudioDeck reads it in sections. You can play it and extract a clip. Open the clip in the full editor to edit or transcribe it.

| Format | Support |
| --- | --- |
| WAV | Playback, analysis, and WAV export work without Python or FFmpeg |
| Raw PCM | Run **AudioDeck: Open as Raw PCM** to preview the waveform and listen before opening interleaved or planar audio |
| Kaldi WAV Ark | Open a local entry by its byte offset, such as `recordings.ark:23252` |
| MP3, FLAC, Ogg, Opus, M4A, AAC, AIFF | Playback depends on the codecs available in VS Code. MP3 and FLAC export require FFmpeg. Set `codes.audiodeck.ffmpegPath` if needed. |

## Open recordings from a Linux terminal

If AudioDeck is your default WAV editor, `code -r recording.wav` works right away. For a dedicated launcher, run **AudioDeck: Install the 'audiodeck' Command on Linux** from the Command Palette.

```sh
audiodeck recording.wav
audiodeck "before processing.wav" after.wav
audiodeck -n test.pcm
```

The launcher reuses the current window by default. Use `-n` for a new window. Multiple files open in separate tabs. To compare them on one timeline, drag them into the same editor.

Choose **Install and set as default** to associate audio formats that have no explicit editor assignment with AudioDeck throughout VS Code. Choose **Install launcher only** to keep your current settings.

The launcher installs on the Linux extension host at `~/.local/bin/audiodeck`. Make sure `~/.local/bin` and `code` are on your PATH. For VS Code Insiders, run `AUDIODECK_CODE=code-insiders audiodeck recording.wav`. Uninstalling the extension leaves the launcher and any file associations in place.

## Set up local transcription

**Start with a recording.** Choose **Start transcription** in the editor or search for a phrase in the speech panel. AudioDeck defaults to [whisper.cpp](https://github.com/ggml-org/whisper.cpp/releases/tag/b5907) and the multilingual Base model. You don't need Python.

On Windows and Linux (x64 or Arm64), AudioDeck checks for `whisper-cli` and the selected model. If either is missing, you’ll see the download size, source, and destination before you decide. On Windows x64, the first download is about 157 MB. AudioDeck verifies each download with SHA-256. You can cancel, retry, or work offline once setup is complete.

**Manage models.** Run **AudioDeck: Manage Transcription Models** from the Command Palette or choose **Manage Models** in the editor. Choose Tiny for speed, Base for everyday use, or Small, Medium, or Large v3 if you have more memory. Switch models, verify or delete a download, change the download folder, or use a trusted local `.bin` file. Changing folders leaves existing files in place.

**Offline or custom setup.** On macOS and other platforms without a bundled download, install `whisper-cli` yourself and select it in **Manage Models**. You can also point AudioDeck to a local [GGML model](https://huggingface.co/ggerganov/whisper.cpp). The automatic installer uses the system `tar` command and CPU builds from GitHub. Model downloads come from Hugging Face.

**Prefer Python Whisper?** Install Python 3.10 or later on the extension host and run the following command.

```sh
python -m pip install openai-whisper soundfile scipy
```

Set `codes.audiodeck.asr.pythonPath` to the Python executable and `codes.audiodeck.asr.modelPath` to a trusted local [Whisper](https://github.com/openai/whisper) `.pt` checkpoint. Then choose **Use Python Whisper** in **Manage Models**. Python checkpoints are managed separately.

**Where your data goes.** Whisper runs on the extension host, which can be a remote machine. AudioDeck saves transcripts for local files as plain-text JSON in its global storage. Transcribing a selection replaces the previous transcript for that channel. Removing a bookmark keeps the transcript. Choose **Remove transcript** to delete it.

AudioDeck follows the VS Code display language and supports English and Simplified Chinese.

## Feedback

[Report a bug or suggest a feature](https://github.com/56498180/AudioDeck/issues). For playback issues, include your operating system, VS Code version, file format, and whether you opened the file locally or over SSH. Leave out private recordings and server details.

[中文使用指南](docs/USER_GUIDE.md) · [Release notes](CHANGELOG.md)

## License

Apache License 2.0.
