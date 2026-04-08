# Restrained Salmon Theme — Change & Deploy Workflow

## Theme Variants

There are **3 variants** that must always be updated together:

| File | Theme Name |
|---|---|
| `themes/restrained-salmon-color-theme.json` | Restrained Salmon |
| `themes/restrained-coffee-color-theme.json` | Restrained Coffee |
| `themes/restrained-mocha-color-theme.json` | Restrained Mocha |

> **Rule:** Any change to token colors or semantic token colors must be applied to all 3 files.
> The variants only differ in their `"colors"` block (background/UI colors). The `"tokenColors"` and `"semanticTokenColors"` blocks are identical across all variants.

---

## Theme File Structure

Each theme JSON has 3 main sections:

```
{
  "colors": { ... }              ← UI colors (background, sidebar, tabs, etc.)
                                    DIFFERS per variant

  "tokenColors": [ ... ]         ← TextMate grammar-based syntax colors
                                    SAME across all variants

  "semanticTokenColors": { ... } ← Semantic token colors (used by C#/Roslyn, TypeScript, etc.)
                                    SAME across all variants
}
```

### Key Token Color Groups

| Group | Controls |
|---|---|
| `keyword`, `storage.type/modifier` | `public`, `private`, `class`, `struct`, `void`, etc. |
| `keyword.control.flow/return/throw` | `return`, `throw`, `if`, `for`, `await` |
| `entity.name.function` | Method/function definitions and calls |
| `entity.name.type.class/interface/enum` | Class, interface, enum names |
| `entity.name.type.namespace` | Namespace names |
| `variable.parameter` | Function parameters |
| `variable.other.property/member` | Instance fields |
| `entity.name.type.attribute` | C# attributes like `[SerializeField]` |

### Key Semantic Token Groups (C# / Roslyn)

| Key | Controls |
|---|---|
| `class`, `struct`, `type` | Type names in C#/TS |
| `interface` | Interface names |
| `enum`, `enumMember` | Enum types and values |
| `method`, `method.static` | Method names (static = italic) |
| `property`, `field` | Instance members |
| `property.static`, `field.static` | Static members |
| `parameter` | Function parameters |
| `keyword`, `modifier` | All keywords and access modifiers |
| `typeParameter` | Generic type params like `<T>` |

---

## Step 1 — Make Changes

Edit **all 3 theme files**. The `tokenColors` and `semanticTokenColors` blocks should stay in sync.

If bumping the version, edit `package.json`:
```json
"version": "1.0.2"
```

---

## Step 2 — Build the VSIX

Run in the project root (`C:\Users\Keithythefrog\Desktop\CustomVSCodetheme`):

```powershell
bun x @vscode/vsce package --no-dependencies -o restrained-salmon-theme.vsix
```

When prompted about missing LICENSE, type `y` and press Enter.

The output file is `restrained-salmon-theme.vsix` in the project root.

---

## Step 3 — Install into Antigravity

```powershell
& "C:\Users\Keithythefrog\AppData\Local\Programs\Antigravity\bin\antigravity.cmd" --install-extension restrained-salmon-theme.vsix --force
```

Then reload Antigravity: **`Ctrl+Shift+P` → Developer: Reload Window**

To select the theme: **`Ctrl+Shift+P` → Color Theme → Restrained Salmon / Coffee / Mocha**

---

## Step 4 — Install into Cursor (optional)

```powershell
& "$env:LOCALAPPDATA\Programs\cursor\resources\app\bin\cursor.cmd" --install-extension restrained-salmon-theme.vsix --force
```

Then reload Cursor: **`Ctrl+Shift+P` → Developer: Reload Window**

---

## Step 5 — Cleanup Old Versions

Old installed versions accumulate in the extensions folders. After installing a new version, remove the old one:

**Antigravity:**
```powershell
# List all restrained theme versions
Get-ChildItem "$env:USERPROFILE\.antigravity\extensions\" | Where-Object { $_.Name -like "*restrained*" }

# Remove old version(s) — replace 1.0.0 with the old version number
Remove-Item "$env:USERPROFILE\.antigravity\extensions\yourname.restrained-salmon-theme-1.0.0" -Recurse -Force
```

**Cursor:**
```powershell
Get-ChildItem "$env:USERPROFILE\.cursor\extensions\" | Where-Object { $_.Name -like "*restrained*" }
Remove-Item "$env:USERPROFILE\.cursor\extensions\yourname.restrained-salmon-theme-1.0.0" -Recurse -Force
```

---

## Quick Reference — Full Deploy Script

```powershell
# From: C:\Users\Keithythefrog\Desktop\CustomVSCodetheme

# 1. Package
bun x @vscode/vsce package --no-dependencies -o restrained-salmon-theme.vsix

# 2. Install into Antigravity
& "C:\Users\Keithythefrog\AppData\Local\Programs\Antigravity\bin\antigravity.cmd" --install-extension restrained-salmon-theme.vsix --force

# 3. (Optional) Install into Cursor
& "$env:LOCALAPPDATA\Programs\cursor\resources\app\bin\cursor.cmd" --install-extension restrained-salmon-theme.vsix --force

# 4. Clean up ONE old Antigravity version (update version number below)
# Remove-Item "$env:USERPROFILE\.antigravity\extensions\yourname.restrained-salmon-theme-OLD_VERSION" -Recurse -Force
```

---

## Notes

- The `bun x @vscode/vsce` command downloads `vsce` temporarily via bun — no global install needed.
- The `--no-dependencies` flag skips npm install inside the package (not needed for a pure theme).
- The `yourname` prefix in the extensions folder comes from the `"publisher"` field in `package.json`. If you change the publisher name, the folder name changes too.
- Semantic tokens (`semanticTokenColors`) take priority over TextMate tokens (`tokenColors`) when a language server (e.g. Roslyn for C#) is active. Always update both for full coverage.

---

## Zed (Local Themes)

Zed local themes live at:

- `%USERPROFILE%\AppData\Roaming\Zed\themes\`

Copy the generated file:

```powershell
Copy-Item ".\themes\zed-restrained.json" "$env:USERPROFILE\AppData\Roaming\Zed\themes\zed-restrained.json" -Force
```

Then restart Zed and run `theme selector: toggle` to select:

- Restrained Salmon
- Restrained Coffee
- Restrained Mocha

## Zed (Dev Extension)

This repo now includes a Zed extension manifest at `extension.toml` and uses:

- `themes/zed-restrained.json`

To install as a dev extension:

1. Open Zed Command Palette.
2. Run `zed: install dev extension`.
3. Select this repository root.
4. Pick a Restrained theme from the theme selector.
