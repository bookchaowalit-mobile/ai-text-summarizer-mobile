# Text Summarizer — Mobile

## Template copy

This repo is one of the name-substituted .NET MAUI 11 template copies in
`bookchaowalit-mobile`: it shares the layout (`src/<Name>.Core` class library +
xUnit tests in `tests/` + MAUI app at the root), the build setup and the CI of
the canonical template, [`bookchaowalit-mobile/productivity-time-tracker-mobile`](https://github.com/bookchaowalit-mobile/productivity-time-tracker-mobile).
Only the domain code and screens differ. Consolidation or archiving is pending
owner decision D5 (BD-033), see
`repository-catalog/portfolio/MOBILE-CONSOLIDATION-2026-10.md` in solo-empire.

CI builds and tests the core library, compiles shared XAML/C# without a workload,
builds the Android Debug package, and builds and launches the app on an iOS 27.2
simulator. The shared security workflow also runs in CI.

.NET MAUI app for **Text Summarizer** — condense long text into its key sentences, on the device.

Part of [Chaowalit Greepoke](https://bookchaowalit.com)'s 101 Portfolio Projects.

## Status

- `src/TextSummarizer.Core` — plain `net11.0` class library with the app's domain
  logic, covered by xUnit tests in `tests/TextSummarizer.Core.Tests` (21 tests).
- `TextSummarizer.csproj` + XAML at the repo root — the .NET MAUI 11 app in the standard
  `dotnet new maui` layout (`App.xaml`, `AppShell.xaml`, `MauiProgram.cs`,
  `Platforms/Android`, `Platforms/iOS`, `Resources/`). One page, **Summarize**: paste text, pick a sentence budget, get the extractive summary with word counts, compression, reading time and keywords.
  State is in memory for now (see [docs/UPGRADE-PLAN.md](docs/UPGRADE-PLAN.md)).
- Verified locally without the MAUI workload: the shared XAML/C# compiles
  against `Microsoft.Maui.Controls` 11 with XamlC (`-p:MauiSharedCheck=true`,
  which builds a plain `net11.0` target and skips `Platforms/`). The Android and iOS heads have separate CI jobs.

## Core features (`TextSummarizer.Core`)

- Sentence splitting that does not break on common abbreviations (`Dr.`, `e.g.`) or decimals (`3.14`)
- Offline extractive summary: stop-word-filtered term frequency, length-normalised, slight lead-sentence bias; output keeps original sentence order and never invents text
- Sentence budget from a target ratio, compression ratio reporting
- Top keywords and reading-time estimate

## Tech Stack

- **Core:** C# / .NET 11 class library (nullable enabled, warnings as errors)
- **Tests:** xUnit
- **App:** .NET MAUI 11 — Android, iOS

## Getting Started

```bash
dotnet test tests/TextSummarizer.Core.Tests                                    # core + unit tests
dotnet build TextSummarizer.csproj -c Release -p:MauiSharedCheck=true          # app XAML/C# check, no workload needed
dotnet workload install maui-android && dotnet build TextSummarizer.csproj -f net11.0-android   # Android app (needs Android SDK + JDK 21)
dotnet workload install maui-ios && dotnet build TextSummarizer.csproj -f net11.0-ios -p:TargetFrameworks=net11.0-ios -p:RuntimeIdentifier=iossimulator-arm64
```

On Linux, the app uses the Android target. The iOS simulator build requires
macOS with Xcode 27.2 selected and the iOS 27.2 simulator runtime.

`global.json` pins SDK `11.0.100` and workload set `11.0.100.1`. Android builds
require JDK 21 and the Android 37 SDK. The app supports Android 7.0 (API 24) and
iOS 15 or later.

## Related

- **Frontend:** [bookchaowalit-website/text-summarizer-frontend](https://github.com/bookchaowalit-website/bookchaowalit-text-summarizer-frontend)
- **Portfolio:** [bookchaowalit.com](https://bookchaowalit.com)

## License

MIT
