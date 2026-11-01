# MDReader 0.5.1

Preview release for macOS 14 and later, supporting Apple Silicon and Intel. Build 8.

- Fixes table rows with long wrapped cells rendering on top of subsequent rows.
- Sizes table columns from their content while preserving horizontal scrolling for wide tables.
- Keeps cell alignment, alternating row backgrounds, borders, and selected preview fonts intact.

Validation includes the complete regression suite, macOS and iOS Simulator builds, a universal macOS release build, DMG integrity checks, and published asset checksum verification.

## Installation

Download `MDReader-0.5.1-macOS-universal.dmg`, mount it, and drag MDReader to Applications.

This preview is ad-hoc signed, **not Developer ID signed or notarized**. macOS Gatekeeper may block its first launch. The matching `.sha256` file provides the download checksum.

The DMG is for macOS only; iOS source and assets are available in the repository.
