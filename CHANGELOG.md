# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.2.0] - 2026-12-04

Synced with IntelliJ IDEA 2026.3 (build 263.8311.190): theme JSON and editor schemes
`Islands Dark`, `Islands Light` (scheme `Light`), `Dark`, `Darcula` and `High contrast`.

### Added
- IntelliJ IDEA Islands Darcula theme
- IntelliJ IDEA Islands High Contrast theme
- `editor.inactiveSelectionBackground`, `diffEditor.insertedLineBackground`, `diffEditor.removedLineBackground`,
  `scrollbarSlider.*` taken from IntelliJ

### Changed
- Islands Dark, Islands Light: editor, gutter, search, selection, diff, terminal ANSI, git decoration, tab, list,
  button, input, menu, popup and chrome colors now equal the values resolved from IntelliJ theme JSON and editor schemes;
  the activity bar, status bar and title bar use the island frame color
- Classic Dark now follows the IntelliJ `Dark` theme (editor scheme `Dark`) instead of an Islands hybrid
- Syntax token colors and font styles checked against the editor schemes

## [1.1.1] - 2026-01-07

### Fixed
- Renamed theme files from `islandrs` to `islands` typo
- Added visible borders to Islands Dark theme
- Fixed `panelTitle.activeBorder` in Classic Dark
- Added `editorWidget.border` and quick-input border settings
- Updated tree indent guide stroke colors

## [1.1.0] - 2026-01-06

### Added
- IntelliJ IDEA Classic Dark theme
- Classic Dark theme screenshots and README section

## [1.0.0] - 2025-12-24

### Added
- IntelliJ IDEA Islands Dark theme
- IntelliJ IDEA Islands Light theme
- Semantic highlighting support
- Syntax highlighting for Java, Kotlin, TypeScript, JavaScript, Python, Go, Rust, C/C++, C#, and more
- Consistent UI styling for all VS Code elements
- Extension icon
