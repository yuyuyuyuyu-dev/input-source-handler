# Input Source Handler

A simple macOS utility to switch input sources using custom keyboard shortcuts.

[![CI](https://github.com/yuyuyuyuyu-dev/input-source-handler/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yuyuyuyuyu-dev/input-source-handler/actions/workflows/ci.yml?query=branch%3Amain)
[![Release](https://github.com/yuyuyuyuyu-dev/input-source-handler/actions/workflows/release.yml/badge.svg)](https://github.com/yuyuyuyuyu-dev/input-source-handler/actions/workflows/release.yml)
[![Latest release](https://img.shields.io/github/v/release/yuyuyuyuyu-dev/input-source-handler?logo=github)](https://github.com/yuyuyuyuyu-dev/input-source-handler/releases/latest)
[![Homebrew cask](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyuyuyuyuyu-dev%2Fhomebrew-tap%2Fmain%2FCasks%2Finput-source-handler.rb&search=version%20%22%28%5B%5E%22%5D%2B%29%22&replace=v%241&label=homebrew%20cask&logo=homebrew&color=FBB040)](https://github.com/yuyuyuyuyu-dev/homebrew-tap)
[![Release date](https://img.shields.io/github/release-date/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/releases)
[![Downloads](https://img.shields.io/github/downloads/yuyuyuyuyu-dev/input-source-handler/total)](https://github.com/yuyuyuyuyu-dev/input-source-handler/releases)
[![License](https://img.shields.io/github/license/yuyuyuyuyu-dev/input-source-handler)](LICENSE)

[![macOS](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyuyuyuyuyu-dev%2Finput-source-handler%2Fmain%2FCore%2FPackage.swift&search=%5C.macOS%5C%28%22%28%5B%5E%22%5D%2B%29%22%5C%29&replace=%241%2B&label=macOS&logo=apple&color=000000)](https://www.apple.com/macos/)
[![Swift](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyuyuyuyuyu-dev%2Finput-source-handler%2Fmain%2FCore%2FPackage.swift&search=swift-tools-version%3A%20%2A%28%5B0-9.%5D%2B%29&replace=%241%2B&label=Swift&logo=swift&color=F05138)](https://www.swift.org/)
[![Top language](https://img.shields.io/github/languages/top/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/search?l=swift)
[![Code size](https://img.shields.io/github/languages/code-size/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler)
[![Repository size](https://img.shields.io/github/repo-size/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler)

[![Last commit](https://img.shields.io/github/last-commit/yuyuyuyuyu-dev/input-source-handler/main)](https://github.com/yuyuyuyuyu-dev/input-source-handler/commits/main)
[![Commit activity](https://img.shields.io/github/commit-activity/y/yuyuyuyuyu-dev/input-source-handler/main)](https://github.com/yuyuyuyuyu-dev/input-source-handler/graphs/commit-activity)
[![Commits since latest release](https://img.shields.io/github/commits-since/yuyuyuyuyu-dev/input-source-handler/latest/main)](https://github.com/yuyuyuyuyu-dev/input-source-handler/commits/main)
[![Contributors](https://img.shields.io/github/contributors/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/graphs/contributors)
[![Open issues](https://img.shields.io/github/issues/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/issues)
[![Closed issues](https://img.shields.io/github/issues-closed/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/issues?q=is%3Aissue+is%3Aclosed)
[![Open pull requests](https://img.shields.io/github/issues-pr/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/pulls)
[![Closed pull requests](https://img.shields.io/github/issues-pr-closed/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/pulls?q=is%3Apr+is%3Aclosed)

[![SwiftFormat](https://img.shields.io/badge/code_style-SwiftFormat-F05138?logo=swift&logoColor=white)](https://github.com/nicklockwood/SwiftFormat)
[![SwiftLint](https://img.shields.io/badge/linter-SwiftLint-F05138?logo=swift&logoColor=white)](https://github.com/realm/SwiftLint)
[![Biome](https://img.shields.io/badge/checked_with-Biome-60A5FA?logo=biome&logoColor=white)](https://biomejs.dev/)
[![Renovate](https://img.shields.io/badge/renovate-enabled-1A1F6C?logo=renovate&logoColor=white)](https://docs.renovatebot.com/)
[![Conventional Commits](https://img.shields.io/badge/commits-Conventional-FE5196?logo=conventionalcommits&logoColor=white)](https://www.conventionalcommits.org/)

[![Stars](https://img.shields.io/github/stars/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler)
[![Forks](https://img.shields.io/github/forks/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/forks)
[![Watchers](https://img.shields.io/github/watchers/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler)

- Maps `Control + Shift + J` to the `かな` (Kana) key.
- Maps `Control + Shift + ;` to the `英数` (Eisu) key.

## Installation

```bash
# Enable my Homebrew Tap (First time only)
brew tap yuyuyuyuyu-dev/tap

# Install the app
brew install --cask input-source-handler
```

## Permissions

This application requires **Accessibility** permissions to intercept keyboard events.

Please grant access to the app in:

`System Settings` > `Privacy & Security` > `Accessibility`

## License

MIT License
