---
title: "Turning team meetings into notes, and checking what the AI gets wrong"
description: "A three-layer pipeline that captures an online meeting on a laptop, transcribes it on a stronger Linux machine, and has an AI assistant write the notes. The design, the checks I added after real failures, and the bugs I found when I reviewed it."
date: 2026-12-02
tags: [project, ai-agents, python]
publish: true
---

Daily syncs, technical meetings and sharing sessions contain decisions and action items that never reach a ticket or a wiki page. An AI assistant can't use them unless someone writes them up. So I built a pipeline called meeting-intel, which turns a recorded online meeting into structured notes the assistant can read. I used it for stand-ups, technical meetings and a few important discussions.

The idea and the design are mine, and I built it with AI coding agents over about a month from mid-September 2026. The code is private, so this post is about the design.

## Why three layers

My laptop isn't powerful, and the team has a Linux machine that is: many CPU cores, no GPU. Speech-to-text is the heavy part, so I use the machine that's already there and keep the laptop for what only it can do.

```mermaid
flowchart TD
  L["Laptop: capture"] --> U["Upload"]
  U --> X["Linux machine: transcribe, pick frames"]
  X --> S["Assistant skill: checks, notes"]
  S --> N["Meeting notes"]
```

In short: the laptop records audio and screen, the Linux machine does the heavy transcription, and an assistant skill checks the data and writes the notes.

On the laptop, one script records two audio streams. The first is the system output, which is what other participants say. The second is my microphone, because my own voice never comes out of my headphones and would be missing from the transcript. Both are mixed into one file. It also takes a screenshot every 30 seconds, keeps it only when enough of the screen changed, and runs the operating system's built-in text recognition on each one, so only frames with unreadable content need a vision model. It uploads the folder to the Linux machine.

On the Linux machine, faster-whisper transcribes the audio on CPU. A second script picks at most 20 representative screenshots. A third deletes the raw audio and screenshots once the notes exist: it previews by default and needs a confirmation flag to delete, and it keeps the transcript and metadata.

In the assistant skill, an agent reads the transcript and the chosen frames, runs a set of data-quality checks, and writes notes with decisions, action items, open questions and a summary.

My first design claimed that everything stays offline. That isn't quite true. The audio is transcribed on our own machine and never goes to a transcription service, but the assistant reads the text and up to 20 screenshots.

## What real meetings changed

The first real test was a 20-minute stand-up. Transcription took about two minutes, but the output was poor. Jargon was mangled, and six real speakers collapsed into one or two labels. All 58 screenshots were flagged for the vision step, and loading just five images into one session overflowed the assistant's context. Four changes came out of it:

- A bigger model, with a short list of our domain terms as a hint. I estimated the biggest model at about 17 minutes for a 20-minute meeting, too slow on a CPU machine, and the middle one at about six, so I picked the middle one.
- Screenshot selection by image hash, with a cap of 20, so the vision step stays inside the context window.
- A coverage floor. On a workshop of almost eight hours, the hash was dominated by the unchanging meeting window, and 100 candidate frames collapsed to two, both in the first three minutes. Now the selection back-fills frames at even time intervals. The cost is that a static meeting still sends about 20 near-identical frames.
- Loading the model from the local cache first. One run sat for 18 minutes because the library tried to reach its model hub on a network where that connection hangs.

Speaker labels are still weak. They come from a heuristic that starts a new label after a pause, so they don't follow voices. Real speaker separation needs a large extra dependency, and I deferred it.

## Checks for what goes wrong

Four cheap checks run before any notes are written. Each exists because something failed silently:

| Check | What happened |
|---|---|
| Audio shorter than the session | One session had two seconds of audio over a seven-hour day. |
| Speaker labels that only count up | In one session, 227 of 227 label changes advanced by exactly one. They carried no information, so the skill drops them and writes timed blocks instead. |
| Text recognition returned nothing | Then the vision step is the only evidence, and nothing may be inferred from text. |
| Selected frames miss the second half | The unseen tail often holds the most important content. |

A popup left on screen can also hide a whole stretch of frames. Hash-based selection doesn't notice, because the popup never changes. In one session a reminder covered the slides for about an hour and 40 minutes. The skill marks that stretch unreadable rather than guessing what was behind it.

The worst failure was a vision subagent that invented eight plausible identifiers and reported them as visible on screen. They became the headline finding and spread into a team summary and a project README before anyone caught it. A second run of the same prompt was clean, so you can't predict it. The rule is now this: anything that becomes a headline, a decision input or a number someone acts on is verified by reading the frame myself, and named strings are cross-checked against the audio and the recognised text, because invented ones appear in neither. If two claims in a batch are wrong, the whole batch is thrown away. A wrong published claim gets a visible correction notice, not a quiet edit.

## What I found when I reviewed it

For this post I ran only the Linux-side pieces, on synthetic data, with no real meeting and no speech model. I didn't run the Windows scripts, which have worked in my daily use.

- Screenshot times can be off by almost a minute. The recording's start is taken from the session folder's name, which is accurate only to the minute. With a recording that really started 50 seconds into the minute, every screenshot was placed 50 seconds late against a 30-second matching window. I haven't measured how much it affected real notes.
- The language setting never arrives. The laptop writes one name for it and the Linux script reads another, so it falls back to English unless I pass the language on the command line. It's harmless for English meetings.
- The frame selection behaves as designed. Sixty frames of six slides came down to 20 spread across the meeting, and a second run changed nothing. A meeting with one unchanging screen also got 20 frames.
- The checks and the cleanup behave as documented. Each check flagged its planted fault. The cleanup deleted nothing until confirmed, skipped a session with no transcript, and left the transcript and metadata in place.
- There are no automated tests in the folder.

## What I'd do differently

- Write the exact start time into the session metadata and use it.
- Add real speaker separation, or stop showing labels at all.
- Add a test that runs a short synthetic meeting through every stage.
- Say in the notes where a meeting wasn't fully captured, which the checks make possible.

## What I took from it

Use the machine you already have. A pipeline should say what it lost: truncated audio, empty text recognition and missing frames were all silent until I wrote the checks. And an AI reading a screenshot can sound certain while inventing content, so anything someone will act on gets checked against the original.

If you're skimming for skills: Python, audio and screen capture, speech-to-text pipelines, data-quality checks, and building and reviewing AI-assisted workflows.
