# Badminton Classroom Studio — Implementation Plan

## Purpose
Build a local-first Windows desktop application to manage production of **The Badminton Classroom** YouTube videos. It is a production organiser, not an AI generator or video editor.

## Channel and brand
- Name: The Badminton Classroom. Tagline: Learn. Practise. Improve.
- Mascot: Coach Ace, friendly adult male badminton coach; dark hair, short beard, navy polo with lime accents, navy shorts, white shoes.
- Colours: navy #102D46, lime #C9E85B, white #FFFFFF, light grey #F2F4F6.
- Typography: Montserrat Bold titles; Inter supporting text.
- Long videos: 1920×1080, 16:9; Shorts: 1080×1920, 9:16.
- Keep Coach Ace visually consistent using the approved master reference. AI-generated badminton hands, fingers and racket geometry must be coach-reviewed. Prefer real close-up footage for grip demonstrations.

## MVP outcomes
1. Create and manage episodes and scenes.
2. Store narration, visual descriptions, image prompts, animation prompts and coach review notes.
3. Import or link assets; preview images; open files/folders; detect missing files.
4. Track scene and episode production status and checklist.
5. Manage Shorts linked to a long-form episode.
6. Store YouTube title, description, tags, thumbnail, publication status/date.
7. Maintain a brand library (logo, Coach Ace reference, backgrounds, diagrams).
8. Back up and restore project data.

Out of scope: embedded AI image/video/voice generation, timeline editing, automatic YouTube publishing, cloud sync, collaboration, authentication and paid API dependencies.

## Technical architecture
- .NET 8, WPF, MVVM, CommunityToolkit.Mvvm.
- SQLite + EF Core for metadata; files remain on disk.
- Microsoft.Extensions.Hosting for dependency injection and app composition.
- Serilog for local logging; xUnit for tests.
- Core contains domain entities, enums, interfaces and validation; Infrastructure contains EF Core, filesystem and services; App contains Views, ViewModels, controls and resources.
- Use async I/O, CancellationToken where appropriate, nullable reference types and migrations that preserve data.

## Suggested solution structure
```
BadmintonClassroomStudio.sln
src/
  BadmintonClassroomStudio.App/
  BadmintonClassroomStudio.Core/
  BadmintonClassroomStudio.Infrastructure/
  BadmintonClassroomStudio.Tests/
docs/
samples/episode-001-seed-data.json
scripts/
AGENTS.md
README.md
```

## Domain model
- Episode: Id, Code, Title, Description, TargetDuration, Status, YouTubeTitle, YouTubeDescription, Tags, ThumbnailAssetId, PlannedPublishDate, CreatedAt, UpdatedAt.
- Scene: Id, EpisodeId, Number, Title, TargetDurationSeconds, Narration, VisualDescription, ImagePrompt, AnimationPrompt, ProductionMethod, TechnicalReviewNotes, Status, SortOrder.
- Asset: Id, EpisodeId (optional), SceneId (optional), Name, RelativePath, AssetType, IsLinked, Notes, CreatedAt.
- Short: Id, EpisodeId, Title, Hook, Script, TargetDurationSeconds, Status, ThumbnailAssetId, PublishDate.
- BrandAsset: Id, Name, RelativePath, AssetType, Notes.
- Enums: EpisodeStatus, SceneStatus, AssetType, ProductionMethod, ShortStatus.
Use stable IDs and validate relationships and status transitions.

## Storage and folders
Use a user-selected project root. Suggested layout:
```
BadmintonClassroom/
  Brand/
  Episodes/EP001-Badminton-Grips/
    Scripts/ Voiceover/ Images/ Footage/ Audio/ Exports/ Shorts/
  Database/
  Backups/
```
Keep database metadata separate from media binaries. Prefer relative asset paths within the project. Support copy and link import modes, collision-safe filenames, missing-file detection and explicit confirmation before destructive actions. Never silently overwrite or delete source media.

## UI
Navigation: Dashboard, Episodes, Brand Library, Settings.
Screens: dashboard; searchable episode list; episode workspace with scene list/checklist; scene editor; asset library; Shorts; settings for project root and backup/restore.
Prioritise quick scene editing and asset access. Include clear loading, empty, success and error states.

## Episode 001 seed content
Title: **Badminton Grips Explained — Forehand and Backhand Grip for Beginners**. Target 7m30s. Create these scenes:
1. Introduction — 25s — Coach Ace.
2. Why grip matters — 40s — Coach Ace + graphics.
3. Understand racket handle — 45s — technical diagram.
4. Forehand grip — 80s — real hand/racket demonstration.
5. Common mistakes — 50s — real demo + graphics.
6. Backhand grip — 80s — real hand/racket demonstration.
7. Compare both grips — 40s — diagram + Coach Ace.
8. Practice challenge — 60s — real demo + Coach Ace.
9. Recap/outro — 30s — Coach Ace.
Learning outcomes: explain why grip matters; identify basic forehand/backhand grips; recognise common mistakes; practise changing grips.
Narration/technical notes: forehand handshake starting point, natural V between thumb/index finger, relaxed fingers; avoid squeezing and panhandle grip for ordinary overhead shots. Backhand uses a grip adjustment and thumb support, but do not prescribe one thumb position for every backhand shot. Practice switching grips 10 times. Coach must approve all technical details.
Create two Shorts: “Forehand Grip in 30 Seconds” and “Backhand Grip Explained”.

## Validation
Episode readiness checks should identify missing script/narration, required assets, technical review, voiceover, completed footage/animation, edit, thumbnail and final export. Validation must name the affected scene or field and must not silently change status.

## Implementation phases
1. Inspect repository; scaffold solution, DI, logging, nullable and tests.
2. Implement domain model, validation and unit tests.
3. Add SQLite/EF Core, migrations and idempotent seed loading.
4. Add project-root and filesystem/asset services with tests.
5. Build WPF shell, dashboard, episode and scene workflows.
6. Add asset library, preview and validation report.
7. Add Shorts and publishing metadata.
8. Seed EP001, write user guide, test backup/restore, Release build and clean-install.

## Acceptance criteria
- User can create/edit episodes and reorder scenes; data persists after restart.
- EP001 can be loaded repeatedly without duplicates.
- Assets can be copied or linked safely; missing files are visible.
- Validation report identifies missing requirements.
- Two Shorts can be managed independently and linked to EP001.
- Backup can be restored and verified.
- Release build and automated tests pass.

## Codex task sequence
Run one phase at a time. First inspect the existing repository and report findings. After each phase, build and run relevant tests; report changed files, commands, results and limitations. Do not claim completion if build/tests fail. Avoid unrelated refactors.

## Production toolchain boundary
ChatGPT: planning, scripts, prompts and image generation. Google Flow: selected animation clips. Google AI Studio or ElevenLabs: narration. Krita: asset cleanup. DaVinci Resolve: final editing. This app organises production and does not replace these tools. ChatGPT subscription does not include OpenAI API usage; any future API integration is optional and separately billed.
