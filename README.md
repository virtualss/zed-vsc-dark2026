# zed-vsc-dark2026

A Zed theme converted from VS Code's built-in **Dark 2026** theme.

## Motivation

**To reproduce my local VS Code theme as faithfully as possible.**

VS Code's Dark 2026 looks quite different from Zed's defaults — the background, the accent color, and the entire syntax palette all differ. The goal of this repository is not "another nice dark theme", but to make what you see in Zed match VS Code as closely as possible.

Getting there requires understanding how the two editors highlight code differently:

| | VS Code | Zed |
|---|---|---|
| Syntactic layer | TextMate grammars | tree-sitter queries |
| Semantic layer | LSP semantic tokens | LSP semantic tokens |
| Semantic fallback | Fixed fallback scopes from `TokenClassificationRegistry` | `semantic_token_rules` mapping to theme style names |
| Brackets | Colored by nesting depth (bracket pair colorization) | Requires `colorize_brackets`; colors come from the theme's `accents` |

A theme can only supply the "style name → color" layer; the "token type → style name" mapping is decided by Zed's rules. So the port has two parts: the **theme file** owns the colors, the **Zed configuration** owns the mapping.

## Installation

Copy `dark-2026.json` into Zed's themes directory:

- Windows: `%USERPROFILE%\AppData\Roaming\Zed\themes\`
- macOS / Linux: `~/.config/zed/themes/`

Then press `ctrl-k ctrl-t` in Zed to open the theme selector and pick **Dark 2026**.

## Zed Configuration

The theme alone reproduces most colors, but to fully match VS Code you also need this in your `settings.json`:

```json
{
  "semantic_tokens": "combined",
  "colorize_brackets": true,
  "global_lsp_settings": {
    "semantic_token_rules": [
      { "token_type": "keyword", "token_modifiers": ["controlFlow"], "style": ["keyword.control"] },
      { "token_type": "derive", "style": ["type"] }
    ]
  }
}
```

Run `editor: restart language server` afterwards — changing `semantic_tokens` only takes effect after a language server restart.

### What each setting does

| Setting | Purpose | Without it |
|---|---|---|
| `semantic_tokens: "combined"` | Enables LSP semantic highlighting (Zed defaults to `off`) | Only tree-sitter runs; module paths, parameters, decorators and other semantic information are lost |
| `colorize_brackets: true` | Colors brackets by nesting depth using the theme's `accents` | All brackets share one color |
| `keyword [controlFlow]` → `keyword.control` | Sends control-flow keywords (`if`/`else`/`match`/`for`/`while`/`loop`/`return`/`break`/`continue`) to the purple style | They turn red, same as `let`/`fn` |
| `derive` → `type` | Sends `Debug` in `#[derive(Debug)]` to the type style | `derive` and `Debug` end up the same color |

`semantic_token_rules` is global only — it cannot be scoped to a single language. In practice this is fine: `derive` is a rust-analyzer-specific token type, so it only affects Rust anyway, and `keyword [controlFlow]` moves other languages *toward* VS Code's behavior (VS Code falls back every semantic `keyword` to `keyword.control`).

`semantic_tokens` and `colorize_brackets` are language settings and can be scoped per language:

```json
{
  "languages": {
    "Rust": {
      "semantic_tokens": "combined",
      "colorize_brackets": true
    }
  }
}
```

## Theme Coverage

- **160 style keys** — UI colors, exactly matching the key set of the reference theme [kevcamel/vscode_dark_modern.zed](https://github.com/kevcamel/vscode_dark_modern.zed)
- **58 syntax keys** — syntax highlighting styles
  - Zed's documented captures: **43/43** covered
  - Style names referenced by Zed's default semantic rules: **6/6** covered
  - All **43** of Zed's default semantic rules resolve successfully

### Core palette

```
background              #121314      editor.foreground   #BBBEBF
surface.background      #191A1B      text                #bfbfbf
elevated_surface        #202122      text.accent         #48A0C7
border                  #2A2B2C      border.focused      #3994BCB3
```

Syntax highlighting uses the GitHub Dark-style palette that Dark 2026 ships with:

```
comment      #8b949e    keyword         #ff7b72
string       #a5d6ff    function        #d2a8ff
variable     #c9d1d9    type            #4EC9B0
number       #b5cea8    tag             #7ee787
constant     #79c0ff    keyword.control #C586C0
```

`accents` holds VS Code's three bracket pair colors (`#FFD700` / `#DA70D6` / `#179FFF`), cycling the same way VS Code's bracket pair colorization does.

## Known Differences

A theme can only assign one color per style name, and some style names mean different things in each editor. These conflicts require a choice:

| Style name | Current value | Under semantic highlighting | Without semantic tokens |
|---|---|---|---|
| `property` | `#c9d1d9` | ✅ chosen | `#9cdcfe` (HTML/CSS property names) |
| `attribute` | `#ffa657` | ✅ chosen | `#9cdcfe` (HTML attribute names) |
| `constant.builtin` | `#569cd6` | `#79c0ff` | ✅ chosen (`true`/`false`/`null` are far more common) |

If you mostly write frontend code, the first two can be switched back to light blue.

Also, the parentheses in `#[derive(Debug)]` are purple in VS Code (a semantic token overrides bracket pair colorization there), but rust-analyzer emits no semantic token for them, so Zed has no way to target them individually — that difference has to be accepted.

## Color Source

VS Code 43.8.13 built-in theme:

```
extensions/theme-defaults/themes/2026-dark.json
Inheritance chain: 2026-dark → dark_modern → dark_plus → dark_vs
```

Note that VS Code's `include` **concatenates** tokenColors (parent first, child last, child wins) rather than replacing them — 118 rules after merging. Dark 2026 ships 53 rules that override the parent layers, but more specific scopes such as `keyword.control` still keep the parent value.

When semantic highlighting is on, VS Code takes token colors from the fixed fallback scopes in `TokenClassificationRegistry`, not from the scopes the grammar assigns — the two can differ in segment count and therefore resolve to different colors. That is exactly why the two `semantic_token_rules` above are needed.
