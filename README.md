# LanguageTool Zed Extension

LanguageTool integration for Zed. The Zed extension launches a Rust language server, which sends document text to a local or cloud LanguageTool HTTP API and publishes diagnostics and quick fixes through LSP.

## Local Development

Run extension checks:

```sh
cargo make check
```

Run a LanguageTool server on `localhost:8081`, then build the language server from the sibling `languagetool-lsp` repository and add it to the PATH.

```sh
cargo build --manifest-path ../languagetool-lsp/Cargo.toml -p languagetool-lsp
```

Install this repository as a Zed dev extension. The extension prefers a `languagetool-lsp` on `PATH`, then a downloaded release binary.

Example Zed settings:

```json
{
  "lsp": {
    "languagetool": {
      "initialization_options": {
        "backend": { "type": "custom", "url": "http://localhost:8081" }
      },
      "settings": {
        "language": "en-US",
        "checkOnSave": true,
        "checkWhileTyping": false
      }
    }
  }
}
```

`initialization_options` only configures the backend and `projectConfigPath`. It is read once when the server starts, so changing it requires restarting the language server. Everything else goes in `settings`, which the server pulls through `workspace/configuration` and applies live.

## Settings

Available under `lsp.languagetool.settings`:

```json
{
  "language": "en-US",
  "motherTongue": "de-DE",
  "preferredVariants": ["en-US"],
  "enabledRules": [],
  "disabledRules": ["WHITESPACE_RULE"],
  "enabledCategories": [],
  "disabledCategories": ["TYPOGRAPHY"],
  "level": "default",
  "checkOnOpen": true,
  "checkOnSave": true,
  "checkWhileTyping": false,
  "debounceMs": 500,
  "defaultDiagnosticSeverity": "warning",
  "diagnosticSeverityOverrides": { "TYPOS": "error" },
  "maxReplacements": 5,
  "ignoredWords": ["zed"]
}
```

- `level` is `default` or `picky`.
- `defaultDiagnosticSeverity` and the values of `diagnosticSeverityOverrides` (keyed by category ID) are one of `error`, `warning`, `information`, `hint`.

## LanguageTool Backends

The backend is configured in `lsp.languagetool.initialization_options`.

Custom backend, for a self-hosted LanguageTool server:

```json
{
  "backend": { "type": "custom", "url": "http://localhost:8081", "timeoutMs": 10000 }
}
```

Cloud backend:

```json
{
  "backend": {
    "type": "cloud",
    "username": "you@example.com",
    "apiKey": "..."
  }
}
```

## Project Config

Workspace quick fixes can create or update `.zed/languagetool.json` by default.

```json
{
  "ignored_words": ["zed"],
  "disabled_rules": ["WHITESPACE_RULE"],
  "disabled_categories": ["TYPOGRAPHY"]
}
```

The LSP merges this file with the Zed `settings`. Values from both sources are kept for ignored words and disabled rules/categories.

The path can be changed with `projectConfigPath` in `initialization_options` for non-Zed workflows:

```json
{
  "projectConfigPath": ".idea/languagetool.json"
}
```

Available command-backed quick fixes:

- Ignore a single matched word in the workspace.
- Disable a LanguageTool rule in the workspace.
- Disable a LanguageTool category in the workspace.

After one of these commands updates `.zed/languagetool.json`, the server rechecks open documents.

## Current Scope

- Plain text, Markdown, MDX, HTML, and a conservative set of common code languages are registered in Zed.
- Markdown and HTML are sent with LanguageTool `data.annotation`, marking code fences, inline code, links, tags, scripts, and styles as markup.
- Code languages currently send comments as text annotations and code as markup, with Python triple-quoted strings treated as documentation.
- Quick fixes are generated from LanguageTool replacements.
- Ignore/disable actions persist to the configured project config path.
- On-change checking is debounced when `checkWhileTyping` is enabled.
