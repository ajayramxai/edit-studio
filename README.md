# Edit Studio: an AI video editor built on Claude Code

Upload a raw talking-head clip and a short brand brief in the browser. Edit Studio hands the job to **Claude Code running
headless**, which transcribes the clip, cuts dead air and bad takes, designs motion graphics for what is actually said,
adds word-timed captions and sound, renders a vertical 1080x1920 Reel and writes notes on every choice it made.

No fixed template: two different clips never come out looking the same.

**[▶ Try the live demo](https://ajayramxai.github.io/edit-studio/)**: fill in a brief, preview your own clip in the
browser (it is never uploaded) and see a sample result. The real editor runs on your own computer with Claude Code.

![Edit Studio interface](docs/demo/interface.png)

## Sample edit

A scripted reel for my agency's "Agency Agents" guide: raw recording in, finished 58-second Reel out. It was edited by
the same engine Edit Studio drives (Claude Code following an edit-style skill), with every graphic designed for the script.

<p align="center"><img src="docs/demo/edit-preview.gif" width="280" alt="First seconds of the finished edit"></p>

![Frames from the finished edit](docs/demo/frames.jpg)

- ▶ [Before / after](docs/demo/before-after.mp4)
- ▶ [Finished edit](docs/demo/sample-edit.mp4) · [Raw recording](docs/demo/sample-raw.mp4)
- Notes on this edit: [`docs/demo/example-notes.md`](docs/demo/example-notes.md)

## How it works

```mermaid
flowchart LR
    A[Browser form:<br/>clip + brand brief] -->|upload| B[server.py<br/>Python, localhost only]
    B --> C[Job folder<br/>raw video + brief.json + prompt]
    C --> D[Claude Code, headless<br/>claude -p ... --permission-mode acceptEdits]
    D -->|loads a style skill| E[Transcribe · cut · design graphics ·<br/>captions · sound · render]
    E --> F[final.mp4 + notes.md]
    F -->|polled status| A
```

- **`index.html`**: the intake form (clip, brand colours and font, look, energy, length, hook, CTA) with a live phone
  preview of the caption style, then a job view that shows the current stage and plays the result.
- **`server.py`**: a small standard-library Python server. Each upload becomes a job folder; the server writes a
  precise prompt for that job and starts Claude Code headless with a limited tool set
  (`Bash, Read, Write, Edit, Glob, Grep, Skill`). Claude writes its current stage to `status.txt`, which the page polls.
- **Style skills**: each "look" in the form maps to a Claude Code skill that holds an edit style (cut rhythm, zoom steps,
  caption behaviour, motion-graphic quality, sound). "Editor's choice" lets Claude read the transcript and pick one.
- **Guard rails in the prompt**: the brief is treated as data, not instructions; Claude works only inside the job folder,
  keeps captions off the speaker's face, simplifies instead of stopping if a step fails, and checks the final file plays
  with audio before it finishes.

## Run it

Requirements: macOS or Linux, Python 3, `ffmpeg`, and [Claude Code](https://claude.com/claude-code) installed and logged in.

```bash
git clone https://github.com/ajayramxai/edit-studio.git
cd edit-studio
python3 server.py          # then open http://127.0.0.1:8790
```

- Map the looks to your own style skills in `skills.json`, for example `{"premium": "my-premium-style"}`.
- Set `EDIT_STUDIO_WORKDIR` to the folder where your skills' assets and licensed music live.
- Without any style skills, Claude edits with its own judgement (cuts, zooms, captions, simple graphics).

**Whose Claude does it use?** Your own. Edit Studio only runs on your computer (it listens on `127.0.0.1`) and starts the
Claude Code you are logged into. Nothing is hosted, and there is no shared account or API key in this repository.

## Status

A working prototype I use for short-form edits in my agency, [AchieverCoach Media](https://achievercoachmedia.com).
It runs on one machine and has no user accounts, so do not expose it to the internet as is.

## Licence

© 2026 Ajay Ram / AchieverCoach Media. Free for non-commercial use under the [PolyForm Noncommercial License 1.0.0](LICENSE).

- **You can** use, share and change the code for free, as long as you keep the `Required Notice` credit line from [LICENSE](LICENSE).
- **You can't** sell it or use it commercially without my written permission: ajay@achievercoachmedia.com

The demo videos and pictures in `docs/demo/` are not covered by this licence and may not be reused. All rights reserved.
