# Product

Distilled from the Slidewise and Framewiser repositories. These are designs and
prototypes, not validated products: nothing here ran in service.

## Four passes at one idea

1. **Mimicoder** (March 2026): submit a coding tutorial URL, download a repository that
   reproduces it, with a commit history by phase. The service ran the coding agent itself.
2. **Framewatcher, renamed Framewiser** (April 2026): the service only prepares context
   (transcript and frames). The user's own agent interprets and reproduces.
3. **Slidewise** (May 2026): video to reveal.js slides. A paid API extracts; a skill has
   the user's agent write the HTML.
4. **Rebuild research** (November 2026, never built): compress any video into context an
   agent can see, read and zoom into. Slides and other human outputs become agent skills
   on top. See [the research](research-2026-11-30.md).

## Ideas worth keeping

- **Split at the reasoning boundary.** The service does deterministic extraction; the
  user's agent does the thinking. It is cheaper, simpler and works beyond coding videos.
  This was the reason for leaving Mimicoder's design.
- **Frames are the value.** Transcripts are easy to get. What an agent lacks is what was
  on screen.
- **Fetch frames on demand.** Ship a few keyframes and let the agent request any other
  sampled frame by ID. Slidewise instead returned every keyframe as base64 inside one
  JSON response, which pushes image bytes through the agent's context.
- **Deterministic frame ID:** milliseconds from the start, aligned to the sample period.
- **The deliverable is editable.** A self-contained HTML file the user refines by talking
  to their agent ("shorten slide 3", "split slide 5", "change theme") needs no editor UI.

## Framewiser API contract

The most finished API design. The later research found it wrong or premature in three
ways: the bundle is a dump with no on-screen text and no measure of loss against token
cost; fetching YouTube from a server gets blocked; and the control plane came before the
value was proven.

- `POST /v1/jobs` with a YouTube URL. The video ID is the idempotency key; repeating a
  request returns the existing job and refreshes its 30-day expiry. `forceRecreate`
  bypasses this.
- `GET /v1/jobs/{jobId}` for status (`queued`, `processing`, `completed`, `failed`).
- `GET /v1/jobs/{jobId}/bundle` for the ZIP, completed jobs only.
- `GET /v1/jobs/{jobId}/transcript`
- `GET /v1/jobs/{jobId}/frames` for the frame index.
- `GET /v1/jobs/{jobId}/frames/{frameId}` and `.../content` for one frame.
- A failed job never exposes a partial bundle as success.
- Internal frame metrics stay out of the public contract.

Planned stack: Cloudflare Worker, Queues, D1 and R2 for the control plane; a Python
processing worker on a container host; Better Auth API keys.

## Context bundle

- `README.md`: source metadata in frontmatter, what each file is, how to fetch more
  frames, and the task (reproduce what the video demonstrates).
- `manifest.json`: schema version, source, artifact paths, API paths, expiry.
- `transcript.csv`: `start_ms,end_ms,text`; header only when there are no captions.
- `frames/index.json`: sample period and count, segments (time and frame ID ranges),
  keyframes. It does not list every sampled frame.
- `frames/keyframes/`: images named by 10-digit zero-padded milliseconds.

## Slide skill

The service returned video metadata, segments (transcript, content type, keyframe) and a
suggested outline. The skill had the agent write one HTML file:

- reveal.js 5.1 from jsDelivr, with the highlight and notes plugins, so it needs a
  network connection to open despite being one file.
- Slide types: title, content bullets, code, keyframe image, summary, section divider.
- Each segment's transcript goes into `<aside class="notes">` as speaker notes.
- Iteration is plain file editing; PDF export is `?print-pdf` and print.

The [current skill](../skill/SKILL.md) keeps the deck format and has the agent get
captions and frames itself.

## Positioning tried on the landing page

- Headline: "Video in. Beautiful slides out." Audience: developers who present.
- Uses: tutorials and courses, meeting recaps, talks and podcasts, screen recordings.
- Distribution as a Claude Code skill: terminal-native, conversational refinement.
- The page was a waitlist ("free during beta"). It promised podcasts, meetings and local
  recordings, but the code had no speech-to-text, so it could not process most of them.

## Ideas from Mimicoder

- Phases as milestones (setup, core feature, integration, polish), one or more commits
  each, not a commit per command or per time slice.
- Each run in an isolated workspace with run-scoped credentials; video content is a
  prompt injection source.
- Redact secrets shown on screen or in commands.
- Require the user to attest reproduction rights; provide infringement reporting.
- Cache extraction so a retry does not pay for it again.

The parts of its code that were sampled were placeholders: the replay step wrote a
Markdown file per phase and committed it.
