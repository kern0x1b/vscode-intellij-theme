# IntelliJ IDEA Islands Theme for VS Code

[![VS Code Marketplace](https://img.shields.io/visual-studio-marketplace/v/OleksandrHavrysh.vscode-intellij-theme?label=VS%20Code%20Marketplace)](https://marketplace.visualstudio.com/items?itemName=OleksandrHavrysh.vscode-intellij-theme)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE.md)

Dark and Light themes for Visual Studio Code inspired by IntelliJ IDEA Islands color scheme.

## Screenshots

All screenshots were taken with the Red Hat Java extension (`redhat.java`) fully loaded, so they show
semantic highlighting (for example the italic `MAX_ITEMS` constant and the purple `repository` field) and the
`0 references` code lens.

### Islands Dark

A modern dark theme with carefully selected colors for comfortable coding sessions.

![Islands Dark Java](images/islands-dark_java.png)

![Islands Dark XML](images/islands-dark_xml.png)

### Islands Light

A clean light theme with optimal contrast and readability.

![Islands Light Java](images/islands-light_java.png)

![Islands Light XML](images/islands-light_xml.png)

### Islands Darcula

The Islands UI with the Darcula editor color scheme.

![Islands Darcula Java](images/islands-darcula_java.png)

### High Contrast

The IntelliJ IDEA High Contrast theme with the high contrast editor scheme.

![High Contrast Java](images/high-contrast_java.png)

## Features

- Authentic IntelliJ IDEA Islands color palette
- Optimized syntax highlighting for:
  - Java, Kotlin, Groovy, Scala
  - TypeScript, JavaScript, JSX/TSX
  - Python, Go, Rust, C/C++, C#
  - HTML, CSS, JSON, YAML, XML
  - Markdown, SQL, Shell, and more
- Consistent UI styling across all VS Code elements
- Support for semantic highlighting

## Installation

### From VS Code Marketplace

1. Open Extensions view (`Ctrl+Shift+X` / `Cmd+Shift+X`)
2. Search for `IntelliJ IDEA Islands Theme`
3. Click **Install**
4. Open Command Palette (`Ctrl+Shift+P` / `Cmd+Shift+P`)
5. Select `Preferences: Color Theme`
6. Choose **Islands Dark**, **Islands Light**, **Islands Darcula** or **High Contrast** (the names IntelliJ IDEA 2026.3 uses)

### Manual Installation

1. Clone or download this repository
2. Copy to VS Code extensions folder:
   - **Windows:** `%USERPROFILE%\.vscode\extensions`
   - **macOS:** `~/.vscode/extensions`
   - **Linux:** `~/.vscode/extensions`
3. Restart VS Code
4. Select the theme from Color Theme picker

## Recommended Settings

For the best experience, add these settings to your `settings.json`:

```json
{
  "editor.fontFamily": "JetBrains Mono, Fira Code, monospace",
  "editor.fontLigatures": true,
  "editor.fontSize": 14,
  "editor.lineHeight": 1.6,
  "editor.semanticHighlighting.enabled": true
}
```

### Red Hat Java

The screenshots above were taken with these settings and the Red Hat Java extension (`redhat.java`):

```json
{
  "editor.semanticHighlighting.enabled": true,
  "java.referencesCodeLens.enabled": true
}
```

`java.referencesCodeLens.enabled` shows the `N references` line above declarations, like the usages hints in
IntelliJ IDEA.

## Contributing

Contributions, issues, and feature requests are welcome! See
[CONTRIBUTING.md](CONTRIBUTING.md), or just
[open an issue](https://github.com/kern0x1b/vscode-intellij-theme/issues).

See [CHANGELOG.md](CHANGELOG.md) for release history.

## Author

**kern0x1b**

- GitHub: [@kern0x1b](https://github.com/kern0x1b)

## License

[MIT](LICENSE.md)

---

**Not affiliated with JetBrains or IntelliJ IDEA.**
All trademarks are property of their respective owners.
