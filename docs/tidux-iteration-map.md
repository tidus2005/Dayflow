# Tidux Iteration Map

This branch is for testing Dayflow as the base for a personal Mac work-log workflow before deciding whether to upstream focused changes or build a separate app.

## Local Development Entry

- Build/run script: `script/build_and_run.sh`
- Codex Run action: `.codex/environments/environment.toml`
- Xcode project: `Dayflow/Dayflow.xcodeproj`
- Primary app target: `Dayflow`
- Bundle identifier: `teleportlabs.com.Dayflow`

## Current Build Note

`xcodebuild` currently stalls while creating Swift Package working copies for Sparkle, Sentry, PostHog, and GRDB. This appears to be an Xcode/SPM dependency-resolution issue before Swift compilation starts. Re-run the build after Xcode finishes package checkout or after clearing the relevant DerivedData package cache.

## Useful Code Entry Points

- Daily standup and copy flow: `Dayflow/Dayflow/Views/UI/DailyView+Standup.swift`
- Daily recap provider picker: `Dayflow/Dayflow/Views/UI/DailyView+Provider.swift`
- Timeline Markdown formatting: `Dayflow/Dayflow/Utilities/TimelineClipboardFormatter.swift`
- Markdown range export: `Dayflow/Dayflow/Views/UI/Settings/OtherSettingsViewModel.swift`
- Recording privacy settings: `Dayflow/Dayflow/Views/UI/Settings/RecordingPrivacySettingsViewModel.swift`
- Recording privacy UI: `Dayflow/Dayflow/Views/UI/Settings/SettingsRecordingPrivacyTabView.swift`
- Screen recording permission flow: `Dayflow/Dayflow/Views/Onboarding/ScreenRecordingPermissionView.swift`
- Screen recorder lifecycle: `Dayflow/Dayflow/App/AppDelegate.swift`
- Start/stop deep links: `Dayflow/Dayflow/App/AppDeepLinkRouter.swift`
- Screenshot transcription prompts:
  - `Dayflow/Dayflow/Core/AI/ChatCLIProvider+Transcription.swift`
  - `Dayflow/Dayflow/Core/AI/GeminiDirectProvider+Transcription.swift`
  - `Dayflow/Dayflow/Core/AI/OllamaProvider.swift`

## Candidate Personal Changes

- Chinese daily-log output preference and prompt tuning.
- Codex-specific activity classification and naming.
- Obsidian-friendly Markdown export template.
- Privacy presets for password managers, personal chat, browser private windows, and finance pages.
- Local read-only context endpoint for assistant integration, if the app architecture can support it cleanly.

## Upstream Contribution Rule

Keep `personal/tidux-workflow` for personal experiments. When a change is generally useful, create a focused branch from `upstream/main`, port only that change, add tests where practical, and open a pull request from the fork.
