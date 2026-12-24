# NVDA Coach

Interactive screen reader training inside NVDA. 64 lessons across eight chapters,
taught step by step — no videos, no PDFs, no switching windows.

Free. GPL v2. By Tony Gebhard, Assistive Technology Instructor.

**Current version:** 1.7.3

## Install

**[Download NVDA Coach v1.7.3](https://github.com/tonygeb23/nvdaCoach-/releases/download/v1.7.3/nvdaCoach-1.7.3.nvda-addon)**
— or get it from the NVDA Add-on Store (Tools → Add-on Store).

Open the `.nvda-addon` file; NVDA installs it and asks you to confirm. Then
press **NVDA+Shift+C**.

Needs NVDA 2024.1 or later. Tested through 2026.3.1.

## What's new in 1.7.3

NVDA Coach is now in Arabic, its tenth language.

- **Arabic**, by Ikrami Ahmed: the whole interface, all 64 lessons, the
  manual, the practice page, the resources page and the store listing.
- **The certificate reads right to left** in Arabic.

## What's new in 1.7.2

A translation update, with no change to the English lessons.

- **Russian**, by Valentin Kupriyanov: the whole interface is now in
  Russian, and the manual covers all eight chapters.
- **Polish**, by Michał Dziwisz: the ten interface strings still in English
  are translated, and several lesson hints are corrected.
- **Simplified Chinese**, by Cary Rowen: a revision of all eight chapters,
  the manual and the interface.
- **Traditional Chinese**, by keyang556: all eight chapters, the manual and
  the interface brought up to date.

## What's new in 1.7.1

A translation update, with no change to the English lessons.

- **Japanese**, by Katsutoshi Tsuji: the six original chapters now carry the
  1.6.0 corrections.
- **Simplified Chinese**, by Cary Rowen: a revision of every lesson, the
  manual, the practice pages and the interface, with consistent terminology.
- **Practice window titles can be translated.** Simplified Chinese and
  Polish have them.
- **Translators credited by name** where they had been left out.

## What's new in 1.7.0

- **A new chapter on add-ons and the Add-on Store**, eleven lessons: what
  add-ons are, how to judge whether to trust one, how to find your way around
  the store, and how to install, update, disable and remove them. It ends with
  a tour of 25 of the most downloaded add-ons.
- **An optional chapter for braille display users**, eight lessons. It does not
  count toward the certificate, so nobody is held back for hardware they do
  not own.
- **Tested with NVDA 2026.3.1**, and every existing lesson re-checked against
  that version's user guide. Twenty corrections, the worst of which left laptop
  students pressing `NVDA+Up Arrow` to read the current line, when on laptop
  layout that key reads the line above. The laptop key is `NVDA+L`.
- **The certificate could not be exported in 1.6.0.** One misplaced variable
  name made the export fail every time, with a message blaming the Downloads
  folder. Fixed, and covered by a test.
- **A test suite that runs outside NVDA**, `python -m unittest discover -s tests`,
  which walks every lesson through the real lesson runner.

The two new chapters are drafted in all eight other languages. Those drafts
are machine-assisted, use NVDA's own wording for each language, and are
waiting for review by each language's translator; see
`translators/REVIEW-NOTES-1.7.0.md`.

[Full history](CHANGELOG.md).

## Coverage

**1. Getting Started — 14 lessons.** The three kinds of keyboard command, then
the essentials: the NVDA key, title bar, time, silencing speech, current focus,
Tab, buttons and checkboxes, reading a line, Input Help, the user guide,
keyboard layout, Alt+Tab, battery. Several use a live practice form.

**2. Your Keyboard — 3 lessons.** Where the modifier keys are on desktop and
laptop boards, how Fn and the function keys work, choosing your NVDA keyboard
layout. Early on purpose: physical confidence before commands.

**3. Reading and Moving Through Text — 8 lessons.** Character, word and line
navigation; document start and end; Say All; selection with Shift+arrows;
paragraph and page movement; font and formatting with NVDA+F. Each lesson has a
practice text area in the Coach window.

**4. Browse Mode and the Web — 10 lessons.** Browse mode, headings and heading
levels, links, form fields, browse/focus toggling, landmarks and lists, the
Elements List, Find, and table cells. A practice web page opens automatically.

**5. Object Navigation — 6 lessons.** The object pyramid, moving across a level,
up and down levels, reading the navigator object, routing focus, and when to
reach for it. Desktop and laptop layouts both documented.

**6. Customizing NVDA — 4 lessons.** Keyboard layout, speech rate and voice
including the synth settings ring, audio output device, and audio ducking.

**7. Add-ons and the Add-on Store — 11 lessons.** What add-ons are and why
they are not vetted, opening and navigating the store, searching and
filtering, reading about an add-on before installing it, installing,
updating, disabling and removing, add-on files and incompatible add-ons,
restarting with add-ons disabled, and a tour of 25 of the most downloaded
add-ons.

**8. Using a Braille Display — 8 lessons, optional.** Connecting a display,
reading and scrolling, routing keys, braille tables, tethering and braille
mode, control abbreviations, braille input, and comfort settings. Not
required for the certificate.

The Certificate of Completion is offered when chapters 1 to 7 are complete.

## How it works

One step at a time. Each step speaks an instruction, names the key, and waits
for you to do it and press Enter.

| Key | Action |
|-----|--------|
| Enter / Space | Next step, or next lesson once complete |
| F1 | Repeat the instruction |
| F2 | Hint (press again for up to 3) |
| F3 | Skip this step |
| Ctrl+N | Next lesson |
| Ctrl+B | Previous lesson |
| Ctrl+R | Restart this lesson |
| NVDA+Shift+C | Lesson picker, or back to the Coach window |
| Escape × 3 | Close |

Completed lessons are marked in the picker and survive an NVDA restart.

`NVDA+Shift+C` can be remapped: NVDA menu → Preferences → Input Gestures → NVDA
Coach.

## In use

- **[NVDA Coach: From First Keystroke to Confidence](https://www.youtube.com/watch?v=hpbxCDttU5A)** — *Blind Abilities*, Jeff Thompson
- **[Bits & Bytes S2 Ep10](https://www.youtube.com/watch?v=SR-sR0in_Dk)** — *The Knowledge Chest*
- **[RNIB Tech Talk #614](https://podcasts.apple.com/ke/podcast/tech-talk-614-activision-nvda-coach-rnib-shop/id1151878596?i=1000764115174)** — 28 April 2026
- **[Demonstration walk-through](https://www.youtube.com/watch?v=-JXX_u-RQB4)** — a full lesson, start to finish
- **[Can't find a teacher? Use the NVDA Coach](https://www.youtube.com/shorts/0KtsuOs2Lqg)** — *Guidance for the Blind*

## For instructors and TVIs

Built by an AT instructor for classroom and one-to-one use. Assign a chapter
before a session, use it as a warm-up, or set it for independent practice
between appointments. The picker shows progress at a glance.

**Custom lessons:** every lesson is a JSON file in
`globalPlugins/nvdaCoach/lessons/`. Drop in a new `.json` to add a set; the
existing files are the templates, and the format is in the
[user guide](doc/en/readme.html).

For custom lesson development, email
[info@tonygebhard.me](mailto:info@tonygebhard.me).

## Building

```bash
cd nvdaCoach-source
python -c "
import zipfile, os
version = next(l.split('=')[1].strip() for l in open('manifest.ini', encoding='utf-8') if l.startswith('version'))
output = f'nvdaCoach-{version}.nvda-addon'
if os.path.exists(output): os.remove(output)
with zipfile.ZipFile(output, 'w', zipfile.ZIP_DEFLATED) as zf:
    zf.write('manifest.ini', 'manifest.ini')
    for root, dirs, files in os.walk('globalPlugins'):
        dirs[:] = [d for d in dirs if d != '__pycache__']
        for file in files:
            if not file.endswith('.pyc'): zf.write(os.path.join(root,file), os.path.join(root,file).replace(os.sep,'/'))
    for root, dirs, files in os.walk('doc'):
        for file in files: zf.write(os.path.join(root,file), os.path.join(root,file).replace(os.sep,'/'))
    for root, dirs, files in os.walk('locale'):
        for file in files: zf.write(os.path.join(root,file), os.path.join(root,file).replace(os.sep,'/'))
"
```

## Planned

Email and Office chapters · difficulty and pace
settings · instructor progress reporting.

Ideas and corrections: [open an issue](https://github.com/tonygeb23/nvdaCoach-/issues)
or email [info@tonygebhard.me](mailto:info@tonygebhard.me).

## Thanks

- **Valentin Kupriyanov** and the **[NVDA.ru community](https://nvda.ru)** — as
  head of the Russian-speaking NVDA community, Valentin identified the broken
  localization architecture that had been failing silently from the start,
  proposed the internationalization overhaul that made NVDA Coach usable
  worldwide, contributed the complete Russian translation across all six
  chapters, caught the missing `nvda.mo` in 1.5 that left Russian speakers
  reading English, and in 1.7.2 finished the Russian interface and manual for
  all eight chapters. Far beyond translation.
- **Jessica Tegner** — early feedback, feature and lesson requests
- **John Hess** — corrected the laptop layout gestures in Object Navigation
- **Brandon Patterson** — corrected the synth settings ring keystrokes
- **Darrell Hilliker** — accessibility review
- **Rui Fontes** — NVDA Portuguese translation team
- **Umut KORKMAZ** — Turkish translation
- **Edson Miranda** — Brazilian Portuguese store listing, and the start of
  the translation
- **Katsutoshi Tsuji** — Japanese translation, and its revision against the
  1.6.0 corrections
- **Michał Dziwisz** — Polish translation, and in 1.7.2 the rest of the
  interface and corrections to the lessons
- **Cary Rowen** ([cary-rowen](https://github.com/cary-rowen)) — Simplified
  Chinese translation: lessons, manual, practice pages and interface, and the
  change that made the practice window titles translatable
- **keyang556** ([keyang556](https://github.com/keyang556)) — Traditional
  Chinese translation, and its update to all eight chapters in 1.7.2
- **Ikrami Ahmed** — complete Arabic translation: interface, all 64 lessons,
  manual, practice page and resources page
- **Mateo Quintela** — Spanish localization testing and practice text
- **Chris, Mike, Kevin, Julie, Larry, Jim, McKayla and Skyler** — AT
  specialists, from the April 2026 training sessions
- **Nash** — feature and lesson requests
- **Brian**, **Gene**, **Joseph**, and the anonymous community members who wrote
  in with corrections and encouragement

**Want to translate, or correct a translation?** [TRANSLATING.md](TRANSLATING.md)
lists who looks after each language, how to reach them, and how to add a new one.

## Contact

**Tony Gebhard**, Assistive Technology Instructor
[info@tonygebhard.me](mailto:info@tonygebhard.me) · [tonygebhard.me](https://tonygebhard.me)
