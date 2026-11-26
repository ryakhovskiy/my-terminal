# Zed-style terminal colors, Nerd Font icons, and no ligatures on Windows (WSL + zsh)

Goal: set up zsh with Oh My Zsh (agnoster theme) in WSL, then make Windows Terminal and the VS Code terminal look like Zed's terminal.

## Why

zsh only emits ANSI color *numbers* ("blue", "bright green"). The terminal app decides which actual RGB color each number becomes:

- **Zed** uses the `terminal.ansi.*` colors of your Zed theme.
- **Windows Terminal** uses its own scheme (default: "Campbell"), which is darker.
- **VS Code's terminal** has its own colors and its own font setting.

The `�` symbol (where the git branch icon should be) means the terminal font has no Nerd Font / Powerline glyphs.

So each terminal needs three things: the **color scheme**, a **Nerd Font**, and **ligatures off**.

> Part 0 runs inside **WSL**. Everything else runs in **PowerShell** (not inside WSL) unless marked otherwise.

---

## Part 0: zsh + Oh My Zsh with the agnoster theme (inside WSL)

> Run these commands **inside WSL** (Ubuntu shell).

### Step 1: Install zsh, Oh My Zsh, and the agnoster theme

Install the prerequisites:

```bash
sudo apt update && sudo apt install -y zsh git curl
```

Install Oh My Zsh (it asks whether to make zsh your default shell; answer `Y`):

```bash
sh -c "$(curl -fsSL https://raw.githubusercontent.com/ohmyzsh/ohmyzsh/master/tools/install.sh)"
```

Set the agnoster theme:

```bash
sed -i 's/^ZSH_THEME=.*/ZSH_THEME="agnoster"/' ~/.zshrc
```

Make sure zsh is your default login shell (skip if the installer already did it):

```bash
chsh -s "$(which zsh)"
```

Reload the configuration:

```bash
exec zsh
```

Verify:

```bash
echo $SHELL        # should end with /zsh
grep ZSH_THEME ~/.zshrc   # should show ZSH_THEME="agnoster"
```

Notes:

- agnoster draws its segments with Powerline glyphs (the arrow separators and the git branch icon). Until you install a Nerd Font in the steps below, they show as `�` or broken boxes. That is expected at this point.
- To hide the `user@host` segment, add `DEFAULT_USER="your_linux_username"` to `~/.zshrc`. Remove it if you want to keep the segment, as in your screenshots.
- WSL itself needs no color setup. Colors come from the terminal app, which the following parts configure.

---

## Part 1: Windows Terminal

### Step 2: Find the font and theme Zed uses

```powershell
Select-String -Path "$env:APPDATA\Zed\settings.json" -Pattern "font_family|theme"
```

Note the `terminal.font_family` (or `buffer_font_family`) and the `theme` name. If there is no `terminal.font_family`, Zed uses the buffer font.

### Step 3: Install the Nerd Font

**Option A: winget**

```powershell
winget install DEVCOM.JetBrainsMonoNerdFont
```

For another font: `winget search "nerd font"`.

**If winget fails** with `0x8a15000f : Data required by the source is missing`, reset its sources (run PowerShell **as Administrator**):

```powershell
winget source reset --force
winget source update
winget install DEVCOM.JetBrainsMonoNerdFont
```

**Option B: manual install (no winget needed)**

Download and unpack:

```powershell
$url = "https://github.com/ryanoasis/nerd-fonts/releases/latest/download/JetBrainsMono.zip"
Invoke-WebRequest $url -OutFile "$env:TEMP\JetBrainsMono.zip"
Expand-Archive "$env:TEMP\JetBrainsMono.zip" -DestinationPath "$env:TEMP\JBMono" -Force
```

Install for your user (no admin needed). This installs both the normal and the no-ligature ("NL") variants:

```powershell
$fontDir = "$env:LOCALAPPDATA\Microsoft\Windows\Fonts"
New-Item -ItemType Directory -Force $fontDir | Out-Null
$reg = "HKCU:\Software\Microsoft\Windows NT\CurrentVersion\Fonts"

Get-ChildItem "$env:TEMP\JBMono\*.ttf" |
  Where-Object Name -match '^JetBrainsMono(NL)?NerdFont-' |
  ForEach-Object {
    Copy-Item $_.FullName $fontDir -Force
    New-ItemProperty -Path $reg -Name ($_.BaseName + " (TrueType)") `
      -Value (Join-Path $fontDir $_.Name) -PropertyType String -Force | Out-Null
  }
```

**Close all Windows Terminal and VS Code windows and reopen them** so they pick up the new fonts.

### Step 4: Get your Zed theme file

**Built-in One theme (One Dark / One Light):**

```powershell
Invoke-WebRequest "https://raw.githubusercontent.com/zed-industries/zed/main/assets/themes/one/one.json" -OutFile "$HOME\zed-theme.json"
```

**Theme from an extension:**

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Zed\extensions\installed" -Recurse -Filter *.json | Where-Object FullName -like "*themes*"
```

Pick the file that contains your theme name.

### Step 5: Convert the Zed theme into a Windows Terminal scheme

Set `$themeFile` and `$themeName` (the name must match the `theme` in Zed's settings exactly), then run:

```powershell
$themeFile = "$HOME\zed-theme.json"
$themeName = "One Dark"

$j = Get-Content $themeFile -Raw | ConvertFrom-Json
$s = ($j.themes | Where-Object name -eq $themeName).style
function c($k) { $s.$k.Substring(0,7).ToUpper() }   # drops the alpha channel

$scheme = [ordered]@{
  name                = "Zed"
  background          = (c 'terminal.background')
  foreground          = (c 'terminal.foreground')
  cursorColor         = (c 'terminal.foreground')
  selectionBackground = (c 'terminal.ansi.bright_black')
  black        = (c 'terminal.ansi.black')
  red          = (c 'terminal.ansi.red')
  green        = (c 'terminal.ansi.green')
  yellow       = (c 'terminal.ansi.yellow')
  blue         = (c 'terminal.ansi.blue')
  purple       = (c 'terminal.ansi.magenta')
  cyan         = (c 'terminal.ansi.cyan')
  white        = (c 'terminal.ansi.white')
  brightBlack  = (c 'terminal.ansi.bright_black')
  brightRed    = (c 'terminal.ansi.bright_red')
  brightGreen  = (c 'terminal.ansi.bright_green')
  brightYellow = (c 'terminal.ansi.bright_yellow')
  brightBlue   = (c 'terminal.ansi.bright_blue')
  brightPurple = (c 'terminal.ansi.bright_magenta')
  brightCyan   = (c 'terminal.ansi.bright_cyan')
  brightWhite  = (c 'terminal.ansi.bright_white')
}
$scheme | ConvertTo-Json | Set-Clipboard
```

The scheme JSON is now in your clipboard. If `ConvertFrom-Json` fails because of comments in the file, run the script in PowerShell 7 (`winget install Microsoft.PowerShell`).

### Step 6: Add the scheme, font, and ligature setting to Windows Terminal

1. In Windows Terminal press `Ctrl+Shift+,` to open `settings.json`.
2. Find `"schemes": [ ... ]` and paste the clipboard content as a new entry. Separate it from other entries with a comma.
3. In `"profiles"` → `"defaults"`, add:

```json
"defaults": {
    "colorScheme": "Zed",
    "font": {
        "face": "JetBrainsMono Nerd Font",
        "size": 11,
        "features": { "calt": 0, "liga": 0 }
    }
}
```

Use your font's exact name. If the `�` remains, try `"JetBrainsMono NF"` or `"JetBrainsMono Nerd Font Mono"`. The installed names are listed in **Settings → Defaults → Appearance → Font face**.

`features` turns off ligatures (`!=`, `==`, `===` turning into special symbols).

Save the file. The change applies instantly.

**Alternative for ligatures:** use the no-ligature font variant by setting `"face": "JetBrainsMonoNL Nerd Font"` (and drop `features`). This is the most reliable option.

### Step 7: Start WSL directly (skip the PowerShell step)

```powershell
wsl -l -v
```

Then in Windows Terminal: **Settings → Startup → Default profile** → pick your distro (e.g. Ubuntu). Optionally set the profile's starting directory to `~`. New tabs now open zsh directly.

---

## Part 2: VS Code terminal

VS Code's integrated terminal ignores Windows Terminal settings, so configure it separately. Do this inside VS Code.

### Step 8: Open the user settings JSON

Press `Ctrl+Shift+P`, run **Preferences: Open User Settings (JSON)**.

Even when connected through the WSL extension, the terminal uses your **User** settings (unless you set Remote [WSL] overrides).

### Step 9: Font and ligatures

Add inside the top-level `{ ... }`:

```json
"terminal.integrated.fontFamily": "JetBrainsMono Nerd Font",
"terminal.integrated.fontSize": 14,
"terminal.integrated.fontLigatures.enabled": false
```

If you also see ligatures in the editor, add:

```json
"editor.fontLigatures": false
```

To use the no-ligature variant instead, set `terminal.integrated.fontFamily` to `"JetBrainsMonoNL Nerd Font"`.

If the `�` shows, try `"JetBrainsMono NF"` or `"JetBrainsMono Nerd Font Mono"`.

### Step 10: Colors

Use the same values as the "Zed" scheme in your Windows Terminal `settings.json`. VS Code names differ slightly (`magenta` instead of `purple`). The values below are One Dark; **replace them with yours**:

```json
"workbench.colorCustomizations": {
    "terminal.background": "#282C34",
    "terminal.foreground": "#ABB2BF",
    "terminalCursor.foreground": "#528BFF",
    "terminal.selectionBackground": "#3E4451",

    "terminal.ansiBlack": "#282C34",
    "terminal.ansiRed": "#E06C75",
    "terminal.ansiGreen": "#98C379",
    "terminal.ansiYellow": "#E5C07B",
    "terminal.ansiBlue": "#61AFEF",
    "terminal.ansiMagenta": "#C678DD",
    "terminal.ansiCyan": "#56B6C2",
    "terminal.ansiWhite": "#ABB2BF",

    "terminal.ansiBrightBlack": "#5C6370",
    "terminal.ansiBrightRed": "#E06C75",
    "terminal.ansiBrightGreen": "#98C379",
    "terminal.ansiBrightYellow": "#E5C07B",
    "terminal.ansiBrightBlue": "#61AFEF",
    "terminal.ansiBrightMagenta": "#C678DD",
    "terminal.ansiBrightCyan": "#56B6C2",
    "terminal.ansiBrightWhite": "#FFFFFF"
}
```

If you already have a `workbench.colorCustomizations` block, add these lines inside it. Two blocks with the same key conflict.

### Step 11: Disable automatic contrast adjustment

VS Code alters colors it considers low-contrast. Turn that off:

```json
"terminal.integrated.minimumContrastRatio": 1
```

### Step 12: Restart VS Code fully

Close all VS Code windows and reopen, so the new font is loaded.

---

## Part 3 (optional): Zed

To disable ligatures in Zed too, add to Zed's `settings.json`:

```json
"buffer_font_features": { "calt": false },
"terminal": { "font_features": { "calt": false } }
```

---

## Part 4: Test (inside WSL, in a fresh terminal tab)

```bash
echo -e "\ue0a0  \uf121  \uf07b"
for i in {0..15}; do print -Pn "%K{$i}  %k"; done; echo
echo '!= == === -> =>'
ls -la
```

Expected result:

- Three icons: git branch, code, folder (no `�` or empty boxes).
- 16 color blocks matching your Zed terminal.
- `!= == === -> =>` shown as plain characters, not merged symbols.

Always test in a **new** tab. Existing tabs may keep the old font.

---

## Troubleshooting

| Problem | What to check |
|---|---|
| `�` still shown | Font name must match the installed name exactly. Try the `NF` / `Mono` name variants. Restart the app fully. |
| VS Code colors unchanged | Look for a theme-specific block such as `"[Theme Name]": { ... }` inside `workbench.colorCustomizations`. It overrides the general block. Also check Remote [WSL] settings (`Preferences: Open Remote Settings`). |
| VS Code icons broken | Set `"terminal.integrated.gpuAcceleration": "off"` as a test. |
| Wrong colors only for files in `ls` | This comes from `LS_COLORS` inside WSL, shared by all terminals. Check `echo $LS_COLORS`. |
| Slightly different shades than Zed | Zed has its own minimum-contrast adjustment, so small differences are normal. |
| Ligatures still on | Use the NL font variant (`JetBrainsMonoNL Nerd Font`). No setting can be ignored there. |
