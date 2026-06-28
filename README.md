# Windows Terminal GitHub Themes

Color schemes for [Windows Terminal](https://github.com/microsoft/terminal) matching the official [GitHub VS Code themes](https://github.com/primer/github-vscode-theme).

## Schemes

| File | Theme |
|------|-------|
| `github-dark-default.json` | GitHub Dark Default |
| `github-dark-dimmed.json` | GitHub Dark Dimmed |
| `github-light-default.json` | GitHub Light Default |

## Usage

Copy the contents of any scheme file into the `"schemes"` array in your Windows Terminal `settings.json`:

1. Open Windows Terminal
2. Press `Ctrl+,` or select **Settings** from the dropdown menu
3. Find the `"schemes"` array in `settings.json`
4. Paste the scheme object into the array
5. Set `"colorScheme"` on your desired profile, e.g.:

```json
"profiles": {
    "defaults": {
        "colorScheme": "GitHub Dark Default"
    }
}
```

## Color Source

Colors are sourced directly from [@primer/primitives](https://github.com/primer/primitives), the same design tokens used by the official GitHub VS Code theme. The mapping is:

| Windows Terminal | Primer Primitives |
|---|---|
| `background` | `canvas.default` |
| `foreground` | `fg.default` |
| ANSI colors | `ansi.*` |
| `cursorColor` | `accent.fg` |
| `selectionBackground` | solid approximation of `accent.muted` |

## License

MIT
