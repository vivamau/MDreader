# MDReader 0.5.2

Preview release for macOS 14 and later, supporting Apple Silicon and Intel. Build 9.

- Fixes links to local files in the Markdown preview. Relative paths resolve from the folder containing the open document.
- Opens linked Markdown files in an MDReader tab and other files in their default macOS apps. If MDReader needs access to a file, it opens a chooser in that file’s folder.

## Installation

Download `MDReader-0.5.2-macOS-universal.dmg`, mount it, and drag MDReader to Applications.

This preview is ad-hoc signed, **not Developer ID signed or notarized**. macOS Gatekeeper may block its first launch. The matching `.sha256` file provides the download checksum.

The DMG is for macOS only; iOS source and assets are available in the repository.
