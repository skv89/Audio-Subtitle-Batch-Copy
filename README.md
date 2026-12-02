# Audio and Subtitle Batch Copy

Copy audio and subtitles from one set of files into another, one pair per row. Keep the destination video, choose which tracks should start by default, and process the whole batch. Audio is copied unchanged by default; video is never re-encoded.

I’m a longtime fan and user of [MKVToolNix](https://mkvtoolnix.download/). When I wanted to put the original language tracks and captions back into a whole season of restored videos, I wanted something simpler and more efficient to use. For this particular job, I find Batch Copy more streamlined and intuitive: the source and destination sit side by side, each row has its own audio and subtitle settings, and one button processes them all.

![Batch Copy with three episodes paired and their default tracks visible](docs/batch-copy.png)

## Download and run

[Download v1.3.0 for Windows x64](https://github.com/skv89/Audio-Subtitle-Batch-Copy/releases/download/v1.3.0/Audio-Subtitle-Batch-Copy-v1.3.0-Windows-x64.zip). Extract the **entire ZIP** into a writable folder and open **Audio and Subtitle Batch Copy.exe**. FFmpeg and ffprobe 9.1 are included. No installer, system FFmpeg, or Python installation is required.

**Upgrading?** Extract to a new folder. Keep the previous copy until you’ve tried the new one. If your old app folder has a `data/` folder, copy it to bring your preferences and logs across. The published v1.2.4 kept logs in Windows’ local application-data folder; those stay in place, and you don’t need to copy anything from v1.2.4. Don’t copy an old `runtime/` over the new one.

Looking for the previously published source? The [v1.2.4 tag](https://github.com/skv89/Audio-Subtitle-Batch-Copy/tree/v1.2.4) is unchanged. For the current Windows application, use the portable download above.

## Your first batch

1. Add the files containing the tracks you want on the **Source** side. Add the videos that should receive them on the **Destination** side. A batch can contain up to 120 pairs. Check each pair; drag filenames within their column to rearrange them.
2. For each row, choose whether to copy source audio, subtitles, or both. You can keep destination tracks too. Pick the default audio and subtitle tracks, or choose **No default subtitle**.
3. Leave **Container** on **Match destination**, or select **MKV**, **MP4**, or **MOV**. Click **Process batch**. Review any compatibility choices before the app writes the batch outputs.

**What if an audio track won’t fit?** For example, a row may contain both AAC and WavPack audio. For MP4, you can convert just the WavPack track to AAC-LC and keep the original AAC, or choose MKV to preserve both when the selected tracks fit. Each affected row needs your choice. AAC-LC is lossy; the app never converts compatible audio to match. A file that fits a container may still use a codec your player cannot decode.

![Compatibility review showing one row set to MP4 with AAC-LC and a second row set to MKV with the original WavPack audio](docs/track-choices.png)

**What about subtitles?** For a SubRip (SRT) track going into MP4, approve conversion to MP4 timed text or use MKV to preserve the original subtitle. If the row needs both audio and subtitle changes, you see both before approving. Compatible subtitles don’t need conversion. Styled text can lose formatting; image-based subtitles such as PGS aren’t turned into text.

**Existing files:** With the default `_copied_audio` suffix, earlier outputs stay in place. Another run creates `Episode 01_copied_audio (2).mp4`, then `(3)`. The only intentional in-place option is to clear the suffix and target the original destination path; the app asks before replacing that video.

**Editing:** Click a row number and press **Delete** to remove the row, or click a source or destination cell and press **Delete** to clear only that side. **Insert** adds a row. **Ctrl+Z / Ctrl+Y** undo and redo table edits, not completed file operations. The half-light/half-dark icon beside Minimize switches themes.
