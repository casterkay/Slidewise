# Video processing

Distilled from the Slidewise prototype, the Framewiser plans and a set of video-support
plans written for the Skill Seekers project. Library behavior and thresholds were not
re-verified; check them before use.

## Libraries chosen

- `yt-dlp`: metadata, chapters, downloads.
- `youtube-transcript-api` (1.x, instance methods `list` and `fetch`): captions without
  downloading the video.
- `faster-whisper`: speech-to-text when there are no captions.
- PySceneDetect `ContentDetector` with OpenCV headless: scene boundaries and frames.
- `easyocr`: text on screen. Heavy (PyTorch); keep it optional.
- `ffmpeg`: audio and video handling.

## Pipeline

- **Transcript ladder:** manual captions, then auto captions, then sidecar SRT/VTT, then
  Whisper (planned, never built). Record which source was used.
- **Audio only for speech-to-text:** 16 kHz mono; do not download video for it.
- **Segmentation:** chapters give the coarse windows; scene detection splits inside each
  one; fixed time windows are the fallback. Merge tiny segments and split long ones
  (Framewiser suggested a 3 to 5 s minimum and 45 to 60 s maximum).
- **Frame sampling:** a steady cadence such as 1 fps at up to 720p, plus per-frame scene
  change, perceptual difference, text density and duplicate signals to pick keyframes.
- **Frame classification heuristic:** dark suggests editor or terminal, bright and uniform
  suggests a slide, dense edges suggest a diagram. Untested; a dark-themed slide or a
  dim room would be misread.
- **Errors:** skip a failed video or frame and say so; never report a partial result as
  complete.

## Dependency tiers

- Base: `yt-dlp` and `youtube-transcript-api`, small, no GPU, captioned YouTube only.
- Visual: add scene detection, OpenCV and Pillow.
- Heavy: add Whisper and OCR, each optional, with an import guard that names the fix.
- faster-whisper has no Apple GPU (MPS) support and runs on CPU there.

## Testing approach planned

Mock `yt-dlp` and the transcript API, use JSON transcripts and synthetic images, commit
no video files, and keep real-network runs out of CI.

## Defects in the prototype

Found by reading the code; the tests were not run. Avoid these in any successor.

- A keyframe that fails to read is skipped, but keyframes are matched to segments by list
  position, so every later one lands on the wrong segment.
- Usage logging always fails: `usage_log.job_id` references `extraction_jobs`, which is
  never written, and the error is only logged as a warning. Billing would record nothing.
- The API takes a server file path from the caller (`file_path`, or a path in `url`), so
  a client can probe and read local video and subtitle files.
- A non-YouTube URL is treated as a local file and returns success with an invented title
  and no content.
- Local files get duration 0, which bypasses the length limit; without a sidecar subtitle
  they yield nothing.
- The first segment is always the title slide and the last always the summary, so their
  content is lost. "Key takeaways" is one sentence from each of the first five segments,
  and `max_slides` can cut the summary off.
- Segment type comes from substring matches such as "hello", "class " and "git ".
- Keyframe failure is silent: the response still says success.
- The blocking pipeline runs inside an `async` endpoint and stalls all other requests.
