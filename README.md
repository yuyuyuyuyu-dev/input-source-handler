# Input Source Handler

A simple macOS utility to switch input sources using custom keyboard shortcuts.

[![CI](https://github.com/yuyuyuyuyu-dev/input-source-handler/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/yuyuyuyuyu-dev/input-source-handler/actions/workflows/ci.yml?query=branch%3Amain)
[![macOS](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyuyuyuyuyu-dev%2Finput-source-handler%2Fmain%2FCore%2FPackage.swift&search=%5C.macOS%5C%28%22%28%5B%5E%22%5D%2B%29%22%5C%29&replace=%241%2B&label=macOS&logo=apple&color=000000)](https://www.apple.com/macos/)
[![Homebrew cask](https://img.shields.io/badge/dynamic/regex?url=https%3A%2F%2Fraw.githubusercontent.com%2Fyuyuyuyuyu-dev%2Fhomebrew-tap%2Fmain%2FCasks%2Finput-source-handler.rb&search=version%20%22%28%5B%5E%22%5D%2B%29%22&replace=v%241&label=homebrew%20cask&logo=homebrew&color=FBB040)](https://github.com/yuyuyuyuyu-dev/homebrew-tap)
[![Release date](https://img.shields.io/github/release-date/yuyuyuyuyu-dev/input-source-handler)](https://github.com/yuyuyuyuyu-dev/input-source-handler/releases)
[![License](https://img.shields.io/github/license/yuyuyuyuyu-dev/input-source-handler)](LICENSE)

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
