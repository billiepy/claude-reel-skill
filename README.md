Claude Reel Skill

Create cinematic vertical 3D cartoon story videos inspired by game-style animated Shorts.

Claude Reel Skill is a code-driven video generation skill that turns a story plan into a fully rendered MP4. It uses Three.js, procedural animation, narration, sound effects and captions to create short-form animated stories.

No AI-generated footage or external video assets are required.

Features

- Procedural 3D Animation — Characters, animals, environments, objects and camera movements built entirely in code.
- Story-driven Scenes — Create different episodes using editable JSON story plans.
- Character Customization — Change character names, shirt colors, counts, years and other story details.
- Animal Reveals — Animated animal interactions, food throws and cinematic reveals.
- Voice Narration — Generate local speech using macOS "say" or Linux "espeak-ng".
- Animated Captions — Word-by-word subtitles synchronized with narration.
- Procedural Soundtrack — Built-in background music and sound effects.
- Custom Audio — Replace generated audio with your own soundtrack.
- Preview Tools — Generate scene sheets and individual frames before rendering.
- Vertical Video — Default output resolution of 1080 × 1920 at 30 FPS.

Requirements

- Node.js 20+
- npm
- Google Chrome or Chromium with WebGL2 support
- FFmpeg with "libx264" encoder
- "espeak-ng" (Linux) or macOS "say" for local narration

Installation

Clone the repository:

git clone https://github.com/billiepy/claude-reel-skill.git
cd claude-reel-skill

Install dependencies:

npm ci --ignore-scripts --no-audit --no-fund

If Chrome or Chromium is installed in a custom location, configure:

export CHROME_PATH=/usr/bin/chromium

Quick Start

Generate the default 45-second animated story:

node scripts/make.mjs --out town.mp4

The generated MP4 will be saved as "town.mp4".

Examples

Generate a custom story

node scripts/make.mjs --plan examples/payday.json --out payday.mp4

Generate a scene preview sheet

node scripts/make.mjs --plan examples/payday.json --sheet --out shots.jpg

Generate a specific frame

node scripts/make.mjs --plan examples/payday.json --still 5.9 --width 540 --out cover.jpg

Quick low-resolution preview

node scripts/make.mjs --width 540 --fps 15 --limit 6 --silent --out preview.mp4

Story Customization

Story episodes are controlled through JSON files.

Two example story plans are included:

File| Description
"examples/animals.json"| Default animal-based story
"examples/payday.json"| Short penguin and payday story

Copy an example before editing:

cp examples/payday.json my-story.json

Important story properties:

- "name" — Main character name.
- "shirt" — Character shirt color in hexadecimal.
- "count" — Story-specific count.
- "reps" — Exercise repetition count.
- "years" — Number of years.
- "duration" — Total video duration in seconds.
- "captionColor" — Subtitle color.
- "shots" — Ordered scene timeline.
- "lines" — Narration timestamps and dialogue.
- "words" — Optional word-level caption timing.
- "music" — Set to "false" to disable generated background music.

Scene Types

The renderer supports multiple scene types, including:

"street", "aerial", "hero", "best", "shrug", "pitch", "flight", "pet", "garage", "lineup", "walk", "door", "timer", "coins", "reward", "pool", "flock", "rest", "training", "gym", "clouds".

Each scene can have additional options. Refer to "SKILL.md" for the complete scene configuration and customization guide.

Custom Audio

Use an existing audio file instead of generated narration and music:

node scripts/make.mjs \
  --plan examples/payday.json \
  --audio soundtrack.wav \
  --out custom.mp4

Supported inputs include audio files and MP4 files containing audio.

When using custom audio, you can provide your own word-level captions through the JSON "words" array.

CLI Options

Option| Description
"--plan"| Story JSON file
"--out"| Output file path
"--width"| Output video width
"--fps"| Frames per second
"--audio"| Custom audio input
"--still"| Render a single frame at a timestamp
"--voice"| Select narration voice
"--limit"| Limit render duration
"--sheet"| Generate scene preview sheet
"--silent"| Render without audio

Default rendering settings:

- Resolution: 1080 × 1920
- Frame rate: 30 FPS
- Video format: MP4
- Video codec: H.264 (libx264)
- Audio codec: AAC

Project Structure

claude-reel-skill/
│
├── SKILL.md
├── README.md
├── package.json
├── package-lock.json
│
├── examples/
│   ├── animals.json
│   └── payday.json
│
└── scripts/
    ├── stage.html
    ├── town.js
    ├── make.mjs
    └── sound.mjs

How It Works

1. Define a story using a JSON plan.
2. The Three.js scene engine builds the 3D environment.
3. Characters, objects, animations and camera movements are generated procedurally.
4. Narration, music and sound effects are generated locally.
5. FFmpeg combines rendered frames and audio into an MP4.
6. The final video is ready for editing or publishing.

License

See the repository for licensing information.

---

Claude Reel Skill — Turn imaginative story ideas into animated 3D Shorts using code.
