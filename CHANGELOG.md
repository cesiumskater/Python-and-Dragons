# Changelog

All notable changes to **Python and Dragons** (*The Verdant Code*) are recorded
here. The format is based on [Keep a Changelog](https://keepachangelog.com/),
and the project aims to follow [Semantic Versioning](https://semver.org/).

> **About the dates:** dates are taken from each version's own release notes and
> reflect the project's narrative timeline. The git history shows every release
> was committed in January 2026. Where a version's documentation disagreed with
> itself, the conflict is noted. This file consolidates the per-version
> changelogs that previously lived in scattered `vX.Y.Z/` folders.

---

## [Unreleased]

Post-2.2.0 work, not yet tagged as a release: a full QA pass that hardened the
game, plus documentation and repository housekeeping.

### Changed — Rewards and hints
- **Rewards now match the story.** Lessons pay what their text promises: Act IX
  lessons 15–100 XP, the Act IV–VIII finales 200, and Acts I, II, III and VI a
  completion bonus (+50, +50, +100/+50 Rep, +1,000) once every lesson in the Act
  is passed. 4,267 XP and 1,520 Rep in all (was a flat 10 XP / 5 Rep, 2,000 XP).
  Three "Act complete" banners that appeared mid-Act were removed, and the
  story text of those lessons (Dictionary Comprehensions, Quicksort, Web APIs)
  now leads on to the rest of their Act instead of declaring it finished.
  Wrong totals ("Total XP: 10,000+", the Act VII recap) corrected.
- **Hints.** Type `H` at any quiz question to rule out half the wrong answers,
  or `HINT` in an Act IX code challenge (their printed hints moved behind it,
  and the seven without one got one). The Settings toggle now controls this.
- **Scoring:** full XP for a first-try pass without hints; a hint halves it;
  a pass after a failed attempt gives 75%; both give 25%. Reputation is not
  reduced. Failed attempts are saved. A missed optional Knowledge Check doesn't
  count. A typo at a quiz prompt is asked again instead of marked wrong.
- **Skill levels and hero ranks scale** with the new totals (Legendary at 70% of
  the maximum XP instead of 40%; Mythic Hero at 98% of the maximum Rep).
- Membership quiz: question 3 was never counted, so one slip failed the quiz.

### Changed — Saving
- **Progress is now kept wherever you launch the game from.** Saves used to go
  to the current folder, so launching from another folder looked like lost
  progress. They now live in `~/.verdant_code/` (override with
  `VERDANT_CODE_HOME`), and an old save in the launch folder is moved there once.
- **Saves are written safely and privately:** a temp file swapped in on success
  (no half-written saves), a `.bak` backup used if the main save is damaged, and
  owner-only file permissions on macOS/Linux.
- **Reset ALL progress is now in Settings** too (type `RESET` to confirm); it
  deletes the save and its backup.

### Fixed — Bug bash
- **Act IX code challenges work.** They read one line, so multi-line answers
  couldn't be entered; code is now typed or pasted over several lines, ending
  with `END`. `asyncio`, `ast`, `threading`, `queue` and `ThreadPoolExecutor` were
  never imported, so six challenges (including Final Battle Part I) could not be
  passed. Seven passed on an empty answer; each now checks what it asks for.
  Memory Management rejected correct generators on Python 3.13 (size check).
  Player code now runs with `__name__ == '__main__'`. Removed literal `\n` text.
- **Corrupt saves no longer crash the game** (non-object JSON, non-UTF-8 bytes);
  out-of-range Act numbers are reset.
- **"Continue your quest" picks the right lesson:** it no longer re-serves a
  lesson already completed, and no longer claims "all lessons complete" while
  earlier Acts are unfinished.
- **Skipped lessons can earn their XP** when passed later; milestone
  achievements are no longer missed when skips interleave, and count only
  passed lessons.
- **Menus stay open:** Story Mode returns to its own menu until you choose
  "Return to main menu"; Reference Mode's "Back" returns to Act selection.
- **Ctrl+C really saves** before saying "Progress saved".
- Python version check no longer rejects a future Python 4.x.
- **Mythic Hero of Fraylon is reachable.** Each lesson gives +5 Rep (905 in
  all), but the top ranks needed 1,200 and 1,800, so passing every lesson
  topped out at Logic Master. Rank thresholds now fit the 905 available
  (Mythic Hero at 900); saves from earlier versions get their rank recomputed.
- **Quiz accuracy:** three questions taught something inaccurate - a directory
  with `__init__.py` is a *package* (not a module), `filter()` returns an
  iterator (the question now wraps it in `list()`), and the f-string alignment
  question used an undefined variable.
- **Reference Mode** practice now says whether you passed (it always said
  "Practice complete!"), and it honours the "Page long story text" setting.
- The end-of-game screen mentions lessons you skipped instead of calling you a
  master regardless; no "Progress saved!" message when auto-save is off or the
  save failed; pressing Enter at "Use default?" keeps the default hero.

### Fixed — Gameplay & QA (the v2.2.0 game)
- **The storyline is readable again.** Each lesson's story and teaching text
  (about 170 lines for a typical lesson, up to about 1,000) was printed in one
  burst, so it scrolled away and the first thing players saw was the pitfalls
  and challenge. Lesson text now pauses after each screenful ("Press Enter to keep reading"),
  sized to the terminal. It is on by default and can be turned off in Settings.
  The lesson's scene intro now shows before the Knowledge Check, and pressing
  Enter at "Continue to next lesson?" now continues the story.
- **Clearer per-lesson skip prompt.** The terse "(c) Continue (s) Skip (q) Quiz
  to skip" prompt before each lesson is now a **Knowledge Check** screen that
  names the lesson, explains it has a short quiz to test what you already know,
  and offers: (t) take the quiz, (c) continue to the lesson (default on Enter), or
  (s) skip entirely. The quiz is now the lesson's real graded challenge instead
  of a self-reported "do you understand this? yes/no", and passing it counts as
  completing the lesson: full XP, reputation and achievements. Skipping without
  the quiz still earns no XP.
- **New players can skip the placement quiz.** Starting a new story no longer
  pushes beginners through all 10 skill-assessment questions. The first option
  is now "I'm new to Python - skip the quiz, start at Act 0" (also the default
  when you just press Enter), and invalid input re-prompts instead of starting
  the quiz. The quiz itself is adaptive: answering "Never coded before" ends it
  immediately at Act 0, `q` stops it at any point, and it ends early after two
  missed or skipped questions in a row.
- **Clean startup.** Removed developer scaffolding that printed ~372 lines of
  build noise on every launch (5 stray `if __name__ == "__main__"` harnesses and
  14 bare top-level `print()` banners left over from concatenated lesson
  modules). The game now opens directly on the Pre-Flight Check.
- **Challenges grade for real.** Previously 161 of 182 lesson challenges read the
  player's answer and ignored it (always passed). All **181 lessons now score
  answers** and require a passing majority — 147 structured quizzes were
  converted to real scoring and 13 intro/reveal lessons were given new
  3-question graded quizzes. Verified: every answer-capturing challenge passes on
  correct answers and fails on wrong ones (0 anomalies).
- **Accurate XP ceiling:** `TOTAL_XP_AVAILABLE` corrected `2715` -> `2000` (the
  true achievable total).
- **Graceful exit:** EOF / closed stdin no longer dumps a Python traceback.
- **Skill assessment** can now recommend **Act V** (the score map skipped it).
- **Functional Settings menu** (toggle hints / auto-save / skipping); removed a
  duplicate auto-save message; `time_played` stored tidily.

### Added
- **Reset storyline** (Story Mode, last option). Deletes the save file and all
  progress only after the player types `RESET` in all caps; anything else
  cancels. The new-game welcome and placement then start again.
- Root `README.md` (with a Version History section), consolidated `CHANGELOG.md`,
  and a `docs/` folder (index, version history, architecture, release map).
- `scripts/create-release-tags.sh` to publish a git tag (and optional draft
  GitHub Release) for every documented version.
- Annotated git tags for all releases `v0.0.4` … `v2.2.0` (created locally;
  **push pending** — the sandbox proxy blocks tag pushes; run the script above).

### Changed
- **Removed version sprawl:** the 18 historical version folders (`v0.0.X` …
  `v2.1.6`) were deleted from the working tree, shrinking it from ~149 MB to
  ~9 MB. Every release remains recoverable from git history by tag or commit SHA
  (see [docs/versions.md](docs/versions.md)). Only the current release (`v2.2.0/`)
  stays in the tree.
- **Clean root:** removed the original prototype `Pythons and Dragons1.0.py` and a
  stale `game_progress.json` sample save from the repository root. Both remain
  recoverable from git history.

### Fixed
- Reconciled the current release file's version metadata to `2.2.0` (header
  docstring, `VERSION` constant, and `RELEASE_DATE`); it previously reported
  `2.1.3` / `2.1.6`.
- Captured the legacy `Save updates 0_0_2.txt` note as the `[0.0.2]` entry below,
  then removed the redundant file.

## [2.2.0] — 2026-01-23 (Current)

### Changed
- Code cleanup pass on the Master Edition codebase.

> The version-metadata inconsistency originally noted here (header `2.1.3` /
> `VERSION` `2.1.6` vs. release `2.2.0`) was resolved in the Unreleased
> maintenance section above.

## [2.1.6] — 2026-01-07

### Changed
- Comprehensive testing verification across all 181 lessons.

## [2.1.5] — 2026-01-07

### Changed
- Improved Reference Mode lesson flow.

## [2.1.4] — 2026-01-07

### Fixed
- Menu navigation fixes.

## [2.1.3] — 2026-01-06

### Changed
- Comprehensive testing verification — 5,611 automated tests passing.

## [2.1.2] — 2026-01-06

### Changed
- PEP 8 and PEP 20 compliance verified.

## [2.1.1] — 2026-01-06

### Changed
- Comprehensive testing verification — 3,439 automated tests passing.

## [2.1.0] — 2026-01-06

### Fixed
- General bug fixes.

### Changed
- PEP 8 style improvements.

### Added
- `.gitignore` for Python cache and save files.

## [2.0.0] — 2026-01-04 — "Master Edition"

### Changed
- **Rebranded** to *The Verdant Code 2.0 — Master Edition*; declared
  production-ready. (Note: this is a MAJOR bump for a primarily metadata +
  quality release; no breaking API changes were introduced.)
- Version metadata updated to 2.0.0 throughout.

### Fixed
- Carried in the fixes that made v1.3.0 actually compile and run:
  - Resolved 1,391 quote-delimiter conflicts.
  - Resolved 119+ nested triple-quote issues.
  - Corrected remaining syntax errors; verified compilation.

### Verified
- All 181 lessons tested; zero runtime errors; PEP 8 / PEP 20 compliance
  confirmed; save/load, menu navigation, and story init tested.

### Notes
- Save files are fully backward/forward compatible with v1.3.0.

## [1.3.0] — 2026-01-01 — "The Complete Journey"

### Added
- **Complete Act IX — The Master's Path**: 20 advanced lessons (metaclasses,
  descriptors, AST, protocols, async, advanced generators/context managers, the
  four design-pattern families, memory management, performance, security,
  architecture, concurrency, distributed systems) culminating in the two-part
  **Final Battle**.
- Act IX lesson registration in the game registry; complete storyline resolution
  and epilogue.

### Changed
- Total lesson count: **181** (was 80 wired up in v1.2.2).
- Total XP available: **2,715** (was ~1,000).
- Header/documentation updated to reflect all Acts 0–IX.

### Fixed
- Removed **7 duplicate lesson classes** (~4,081 lines) that were bloating the
  file (DesignPatterns Structural/Behavioral/Functional, MemoryManagement,
  PerformanceOptimization, SecurityBestPractices, ArchitecturePatterns).
- File size reduced from 127,425 → 123,344 lines.

### Known Issues (at release)
- Quote-delimiter conflicts in some `teach()` methods prevented compilation; a
  bundled `fix_quotes.py` utility was provided. These were fully resolved in
  v2.0.0.

## [1.2.2] — 2025-12-25

### Added
- Act IX lessons authored (lessons 3–20 across multiple modules).
- Lesson template standards and storyline-progression documentation.

### Status
- Acts 0–VIII complete (**161 lessons**); Act IX defined but **not yet
  registered** (inaccessible to players until v1.3.0).
- 127,425 lines total.

### Known Issues (at release)
- Duplicate class definitions causing file bloat.
- Version info still reporting only 80 lessons complete.

## [1.2.1] — 2025

### Changed
- Onboarding and quickstart refinements; release-notes documentation.

## [1.2.0] — 2025-12-22 — "From Zero to Enterprise"

### Added
- **Act 0 — The Awakening** (6 lessons): what Python is, installing Python,
  terminal basics, editors/IDEs, Hello World, understanding errors.
- **Act VIII — The Forge of Mastery** (enterprise skills): Git & GitHub, virtual
  environments, packaging, project structure, unit testing, `pdb`, PEP 8 /
  linting, logging, configuration, CI/CD.
- **Act IX — The Master's Path** (initial advanced topics): metaclasses &
  descriptors, design patterns, decorators & context managers, generators &
  iterators, async/await, Flask & Django intros, performance optimization.
- **Skill Assessment System**: a 10-question quiz that recommends a starting Act.
- **Skip System**: per-lesson skip plus a 3-question test-out quiz; skipped
  lessons tracked separately.
- Portfolio projects (CLI task manager, CSV data analyzer, web scraper).
- Pre-flight environment check; "Common Pitfalls" section for every lesson.
- New docs: onboarding, enterprise roadmap, proposed lessons, assessment,
  executive summary, implementation notes, quickstart.

### Changed
- **Save System v2.0**: versioned save format with auto-upgrade of older saves;
  corruption protection. Backward compatible with v1.1.5 saves.
- Act I reordered for "quick wins first" (Hello World → I/O → Errors → Zen).
- Type hints and docstrings added throughout the core systems.

## [1.1.5] — 2025-12-22 — "The Lost Language"

### Added
- **RepresentingTextLesson** — Unicode/UTF-8, `ord()`/`chr()`, encode/decode.
- **ListGamesLesson** — an interactive "Corrupted Catacombs" dungeon-crawler
  mini-game built from list operations.
- "Lost Language of Nature" narrative framework tying every concept to the
  world-saving mission; richer Act introductions.

### Changed
- Topic registry grew to **153** topics; both new lessons wired into the
  LessonFactory (no longer GenericLesson stubs).

### Notes
- Existing save files remain compatible.

## [1.1.3 – 1.1.4] — 2025

### Added
- Comprehensive topic coverage; dual Story/Reference modes; cybersecurity topics;
  auto-save.
- Expanded storyline summaries and an enhanced table of contents.

### Fixed
- Navigation improvements and assorted bug fixes.

## [1.1.2] — 2025

### Added
- Cybersecurity topics and the Zen of Python lesson.
- Story-mode demo and game-fixes documentation.

## [1.1.0] — "2024-10-01" — The Verdant Code (Enhanced Edition)

### Added
- **Renamed** from *The Serpent's Code* to *The Verdant Code*.
- Story Mode with save/load; Reference Mode for quick lookup.
- Table-of-contents navigation; XP and progression system.
- Cybersecurity topic integration.

---

## The Serpent's Code era (`v0.0.x`)

The original prototype, titled **The Serpent's Code**, created by "Danny &
Claude." It established the world of Fraylon and the core game engine.

## [0.0.2] — 2025 — Robust Save System

> Recovered from the legacy dev note `Save updates 0_0_2.txt` and turned into a
> proper changelog entry.

### Added
- **Cross-platform save locations** with sensible per-OS defaults and a
  current-directory fallback when the home folder isn't writable:
  - Windows: `%APPDATA%/SerpentsCode/saves/`
  - macOS: `~/Library/Application Support/SerpentsCode/saves/`
  - Linux: `~/.local/share/SerpentsCode/saves/`
- **Multiple save slots** — 3 manual slots (each showing player name, level, XP,
  and last-saved time) plus a separate autosave slot.
- **Backup & recovery** — automatic backup before overwriting a save, with
  recovery from corrupted saves.
- **Atomic writes** — saves are written to a temp file first, then moved into
  place, to avoid half-written/corrupted save files.
- **Import / export** — portable save files for sharing or moving between
  machines.
- **Quick-save** support during gameplay.

### Changed
- Replaced the basic save routine with the robust save system described above;
  added clearer error messages and a permission check before saving.

## [0.0.0 – 0.0.1] — 2025 — Initial Prototype

> Summarized from `v0.0.X/v_0_0_0_Features.txt`.

### Added
- First single-file release of *The Serpent's Code*.
- **5 playable quests** (of 19 planned): The Mossy Burrow (variables & print),
  The Corrupted Creek (conditionals), The Talking Toad (input & string methods),
  The Arcane Archive (lists & indexing), The Ritual of Balance (functions &
  returns).
- Core systems: game engine + menu, code validator with safe execution,
  JSON save/load, XP and leveling, achievement tracking, narrative integration.

---

## Versioning

This project follows [Semantic Versioning](https://semver.org/): MAJOR for
incompatible changes, MINOR for backward-compatible features, PATCH for
backward-compatible fixes.

> **Historical note:** version numbers in this project have not always tracked
> SemVer strictly (e.g., v2.0.0 was largely a rebrand + quality release rather
> than a breaking change). Entries above describe what actually changed.
