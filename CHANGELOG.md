# AudioDeck release notes

## 0.1.0

- Browse large WAV files on a continuous timeline. Zoom in to see individual samples or load a spectrogram on demand.
- Right-click the time, amplitude, or frequency scale to change its units.

- Check selection duration alongside the start and end times, including submillisecond selections.
- Reduce clicks at playback start and at the boundaries of short, discontinuous loops at normal speed.
- Limit spectrogram and large WAV cache sizes and reuse pending reads during rapid navigation.
- Check the source file before replacing it and protect WAV files with unsupported metadata.
- Keep library changes visible while VS Code persists them.

- Compare recordings on a shared timeline with waveform and spectrogram views, A/B playback, and per-channel measurements.
- Resize the analysis and side panels by dragging their dividers. Double-click a divider to reset it. Hide and show analysis to reset its height. The toggle stays in place while you scroll.
- Keep tracks legible when comparing three or more channels. Scroll vertically if they no longer fit.
- Fit waveforms and spectrograms to the available space as you open the search panel or add transcripts.
- Trim and edit compatible WAV files, rearrange channels, and export selected tracks. Extract clips from large recordings without loading the entire file into memory.
- Bookmark recordings in the Audio Library and search transcripts generated locally with Whisper.
- Transcribe with whisper.cpp by default. Review the download size and location before setup, manage local models, or switch to Python Whisper.
- Open files from a Linux terminal with the optional `audiodeck` launcher.
- Use AudioDeck in English or Simplified Chinese. The interface follows your VS Code display language.
